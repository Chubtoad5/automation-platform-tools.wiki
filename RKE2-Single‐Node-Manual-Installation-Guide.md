> **Equivalent automated command:** `sudo ./ap-tools install rke2`
>
> This guide provides step-by-step manual instructions to replicate the full automated
> installation, including RKE2 Kubernetes, Helm, HAProxy Ingress, MetalLB, and Longhorn
> storage. All values shown are the **script defaults** — adjust to match your environment.

---

## Default Variable Reference

Before starting, review and customize these values as needed. The defaults below are what the
automated scripts use when run without overrides.

| Variable | Default Value | Description |
|---|---|---|
| `MGMT_IP` | `$(hostname -I \| awk '{print $1}')` | Primary host IP address |
| `BASE_DOMAIN` | `edge.lab` | Base domain for the environment |
| `RKE2_VERSION` | `v1.32.5+rke2r1` | RKE2 Kubernetes version |
| `CNI_TYPE` | `calico` | CNI plugin (calico, canal, cilium, none) |
| `CLUSTER_CIDR` | `10.42.0.0/16` | Pod network CIDR |
| `SERVICE_CIDR` | `10.43.0.0/16` | Service network CIDR |
| `MAX_PODS` | `250` | Maximum pods per node |
| `RKE2_DATA` | `/var/lib/rancher/rke2` | RKE2 data directory |
| `KUBELET_DATA` | `/var/lib/kubelet` | Kubelet data directory |
| `PVC_DATA` | `/opt/local-path-provisioner` | PVC storage path |
| `HELM_VERSION` | `3.12.0` | Helm version |
| `LONGHORN_VERSION` | `1.9.2` | Longhorn storage version |
| `LONGHORN_UI_PORT` | `31000` | NodePort for Longhorn UI |
| `METALLB_VERSION` | `0.15.2` | MetalLB version |
| `KUBERNETES_INGRESS_VERSION` | `1.45.0` | HAProxy Helm chart version |
| `HAPROXY_APP_VERSION` | `3.1.12` | HAProxy container image tag |
| `INSTALL_INGRESS` | `false` | RKE2 built-in NGINX ingress (disabled; HAProxy is used instead) |
| `INSTALL_SERVICELB` | `false` | RKE2 built-in Klipper LB (disabled; MetalLB is used instead) |
| `ENABLE_CIS` | `false` | CIS hardening profile |

---

## Prerequisites

- A supported Linux OS: Ubuntu, Debian, RHEL, CentOS, Rocky, AlmaLinux, Fedora, SLES, or openSUSE Leap
- Root or sudo access
- Internet connectivity
- A valid DNS-1123 compliant hostname (lowercase alphanumeric and hyphens only)
- Minimum recommended resources: 16 CPU, 32 GB RAM, 500 GB storage

---

## Step 1 — Install Dependency Packages

Install the required OS packages using your system's package manager. The specific packages
vary by OS family.

### Ubuntu / Debian

```bash
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y jq zip unzip hostname bc openssl \
  nfs-common open-iscsi cryptsetup
```

### RHEL / CentOS / Rocky / AlmaLinux / Fedora

```bash
sudo dnf clean all
sudo dnf install -y jq zip unzip hostname bc openssl \
  nfs-utils iscsi-initiator-utils cryptsetup
```

### SLES / openSUSE Leap

```bash
sudo zypper refresh
sudo zypper install -y jq zip unzip hostname bc openssl \
  nfs-client open-iscsi cryptsetup
```

> **Note:** The packages `nfs-common`/`nfs-utils`/`nfs-client`, `open-iscsi`/`iscsi-initiator-utils`,
> and `cryptsetup` are required by Longhorn. If you were using the local-path-provisioner instead
> of Longhorn, these would not be needed.

---

## Step 2 — Configure Kernel Modules

Load the required kernel modules and make them persistent across reboots.

```bash
cat <<EOF | sudo tee /etc/modules-load.d/40-k8s.conf
overlay
br_netfilter
dm_crypt
nfs
EOF

sudo modprobe -a overlay br_netfilter dm_crypt nfs
```

---

## Step 3 — Configure Sysctl Parameters

```bash
cat <<EOF | sudo tee /etc/sysctl.d/40-k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

sudo systemctl restart systemd-sysctl
```

---

## Step 4 — Disable Swap

```bash
sudo swapoff -a
sudo sed -i -e '/swap/d' /etc/fstab
```

---

## Step 5 — Disable the Host Firewall

### Ubuntu / Debian

```bash
sudo ufw disable
```

### RHEL / CentOS / Rocky / AlmaLinux / Fedora

```bash
sudo systemctl stop firewalld
sudo systemctl disable firewalld
```

### SLES / openSUSE Leap

```bash
sudo systemctl stop firewalld
sudo systemctl disable firewalld
# If SuSEfirewall2 is present instead:
# sudo systemctl stop SuSEfirewall2
# sudo systemctl disable SuSEfirewall2
```

---

## Step 6 — Configure NetworkManager (if active)

If NetworkManager is running, create a config to prevent it from managing CNI interfaces.

```bash
if systemctl is-active --quiet NetworkManager; then
  cat <<EOF | sudo tee /etc/NetworkManager/conf.d/rke2-canal.conf
[keyfile]
unmanaged-devices=interface-name:flannel*;interface-name:cali*;interface-name:tunl*;interface-name:vxlan.calico;interface-name:vxlan-v6.calico;interface-name:wireguard.cali;interface-name:wg-v6.cali
EOF
  sudo systemctl restart NetworkManager
fi
```

---

## Step 7 — Disable Multipathd

```bash
sudo systemctl stop multipathd.service 2>/dev/null || true
sudo systemctl disable multipathd.service 2>/dev/null || true
sudo systemctl mask multipathd.service 2>/dev/null || true
sudo systemctl stop multipathd.socket 2>/dev/null || true
sudo systemctl disable multipathd.socket 2>/dev/null || true
sudo systemctl mask multipathd.socket 2>/dev/null || true
```

---

## Step 8 — Create Required Directories

```bash
sudo mkdir -p /etc/rancher/rke2
sudo mkdir -p /var/lib/rancher/rke2/agent/images
sudo mkdir -p /var/lib/rancher/rke2/server/manifests
```

---

## Step 9 — Create the RKE2 Configuration File

Determine your resolv.conf path first. If `/etc/resolv.conf` is a symlink to the systemd stub
resolver, use the upstream file instead:

```bash
if [ -L /etc/resolv.conf ]; then
  RESOLV_LINK=$(readlink -f /etc/resolv.conf)
  if [ "$RESOLV_LINK" = "/run/systemd/resolve/stub-resolv.conf" ]; then
    RESOLV_CONF="/run/systemd/resolve/resolv.conf"
  else
    RESOLV_CONF="$RESOLV_LINK"
  fi
else
  RESOLV_CONF="/etc/resolv.conf"
fi
```

Now set your management IP and create the config file:

```bash
MGMT_IP=$(hostname -I | awk '{print $1}')

cat <<EOF | sudo tee /etc/rancher/rke2/config.yaml
cni: "calico"
write-kubeconfig-mode: "0600"
service-node-port-range: "443-40000"
cluster-cidr: "10.42.0.0/16"
service-cidr: "10.43.0.0/16"
advertise-address: "$MGMT_IP"
node-ip: "$MGMT_IP"
etcd-extra-env:
  - "ETCD_AUTO_COMPACTION_RETENTION=72h"
  - "ETCD_AUTO_COMPACTION_MODE=periodic"
kube-apiserver-arg:
  - "audit-log-path=/var/log/rke2-apiserver-audit.log"
  - "audit-log-maxage=30"
  - "audit-log-maxbackup=10"
  - "audit-log-maxsize=200"
kubelet-arg:
  - "max-pods=250"
  - "resolv-conf=$RESOLV_CONF"
disable:
  - rke2-ingress-nginx
EOF
```

> **What this configures:**
> - Calico CNI
> - Pod CIDR `10.42.0.0/16` and Service CIDR `10.43.0.0/16`
> - NodePort range expanded to `443-40000`
> - etcd auto-compaction every 72 hours
> - API server audit logging
> - Max 250 pods per node
> - Disables the built-in NGINX ingress (HAProxy will be installed via Helm instead)

---

## Step 10 — Create the CoreDNS HelmChartConfig Manifest

This customizes the CoreDNS deployment that RKE2 manages automatically:

```bash
cat <<'EOF' | sudo tee /var/lib/rancher/rke2/server/manifests/rke2-coredns-helmchartconfig.yaml
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: rke2-coredns
  namespace: kube-system
spec:
  valuesContent: |-
    service:
      name: kube-dns
    servers:
    - zones:
      - zone: .
      port: 53
      plugins:
      - name: errors
      - name: health
        configBlock: |-
          lameduck 5s
      - name: ready
      - name: kubernetes
        parameters: cluster.local in-addr.arpa ip6.arpa
        configBlock: |-
          pods insecure
          fallthrough in-addr.arpa ip6.arpa
          ttl 30
      - name: prometheus
        parameters: 0.0.0.0:9153
      - name: forward
        parameters: . /etc/resolv.conf
      - name: cache
        parameters: 30
      - name: loop
      - name: reload
      - name: loadbalance
EOF
```

---

## Step 11 — Install RKE2 Binaries

Run the official RKE2 installer:

```bash
curl -sfL https://get.rke2.io | sudo INSTALL_RKE2_VERSION="v1.32.5+rke2r1" INSTALL_RKE2_METHOD="tar" sh -
```

---

## Step 12 — Enable and Start the RKE2 Server Service

```bash
sudo systemctl enable rke2-server.service
sudo systemctl start rke2-server.service
```

> **This may take several minutes** as RKE2 pulls container images and bootstraps the cluster.

---

## Step 13 — Configure kubectl Access

Wait approximately 15 seconds after the service starts, then set up kubeconfig for both root
and your regular user:

```bash
sleep 15

# For root
sudo mkdir -p /root/.kube
sudo cp /etc/rancher/rke2/rke2.yaml /root/.kube/config
sudo chmod 600 /root/.kube/config

# For your user (replace <your-username> with your actual username)
YOUR_USER=$(logname)
mkdir -p /home/$YOUR_USER/.kube
sudo cp /etc/rancher/rke2/rke2.yaml /home/$YOUR_USER/.kube/config
sudo chown $YOUR_USER:$YOUR_USER /home/$YOUR_USER/.kube/config
chmod 600 /home/$YOUR_USER/.kube/config

# Set environment variables
export KUBECONFIG=/home/$YOUR_USER/.kube/config
export PATH=$PATH:/var/lib/rancher/rke2/bin

# Create symlinks for convenience
sudo ln -sf /var/lib/rancher/rke2/bin/kubectl /usr/bin/kubectl
sudo ln -sf /var/lib/rancher/rke2/bin/ctr /usr/bin/ctr
sudo ln -sf /var/lib/rancher/rke2/bin/crictl /usr/bin/crictl
```

---

## Step 14 — Wait for Core Pods to be Ready

Before proceeding, verify all kube-system pods are running:

```bash
kubectl get pods -n kube-system
```

Wait until all pods show `Running` status with all containers ready (e.g., `1/1`). You can
monitor with:

```bash
watch kubectl get pods -n kube-system
```

---

## Step 15 — Deploy the dnsutils Pod

This deploys a DNS utility pod in the default namespace for troubleshooting:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/website/main/content/en/examples/admin/dns/dnsutils.yaml
```

Wait for the pod to become ready:

```bash
kubectl get pods -n default
```

---

## Step 16 — Install Helm

```bash
curl -fsSLo /tmp/helm-v3.12.0-linux-amd64.tar.gz https://get.helm.sh/helm-v3.12.0-linux-amd64.tar.gz
tar -xvf /tmp/helm-v3.12.0-linux-amd64.tar.gz -C /tmp
sudo mv /tmp/linux-amd64/helm /usr/bin/helm
rm -rf /tmp/linux-amd64

# Add required Helm repositories
helm repo add metallb https://metallb.github.io/metallb
helm repo add haproxytech https://haproxytech.github.io/helm-charts
helm repo add longhorn https://charts.longhorn.io
helm repo update
```

---

## Step 17 — Install HAProxy Ingress Controller

Create the HAProxy values file:

```bash
cat <<'EOF' > /tmp/haproxy-values.yaml
controller:
  image:
    pullPolicy: IfNotPresent
  service:
    type: LoadBalancer
    externalTrafficPolicy: Local
  config:
    ssl-passthrough: "true"
  hostNetwork: true
  kind: DaemonSet
  defaultTLSSecret:
     enabled: false
EOF
```

Install via Helm:

```bash
helm install haproxy-ingress haproxytech/kubernetes-ingress \
  --create-namespace \
  --namespace haproxy-controller \
  --version 1.45.0 \
  --set controller.image.tag=3.1.12 \
  -f /tmp/haproxy-values.yaml
```

Wait for all pods in the haproxy-controller namespace to become ready:

```bash
kubectl get pods -n haproxy-controller
```

---

## Step 18 — Install MetalLB

Install MetalLB via Helm:

```bash
helm install metallb metallb/metallb \
  --namespace metallb-system \
  --create-namespace \
  --version 0.15.2
```

Wait for all pods in metallb-system to become ready:

```bash
kubectl get pods -n metallb-system
```

Once all pods are running, apply the MetalLB IP pool and L2 advertisement configuration.
Replace `<MGMT_IP>` and `<MGMT_INTERFACE>` with your actual values:

```bash
MGMT_IP=$(hostname -I | awk '{print $1}')
MGMT_IF=$(ip a | grep "$MGMT_IP" | awk '{print $NF}')

cat <<EOF | kubectl apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: default-ip-pool
  namespace: metallb-system
spec:
  addresses:
    - ${MGMT_IP}/32
  autoAssign: true
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: l2-advertisement
  namespace: metallb-system
spec:
  ipAddressPools:
    - default-ip-pool
  interfaces:
    - ${MGMT_IF}
EOF
```

---

## Step 19 — Install Longhorn Storage

Create the Longhorn values file. Since this is a **single-node** cluster, replica counts are set
to 1:

```bash
cat <<'EOF' > /tmp/longhorn-values.yaml
longhornUI:
  replicas: 1
csi:
  kubeletRootDir: ~
  attacherReplicaCount: 1
  provisionerReplicaCount: 1
  resizerReplicaCount: 1
  snapshotterReplicaCount: 1
defaultSettings:
  defaultDataPath: ~
  defaultReplicaCount: 1
  storageReservedPercentageForDefaultDisk: 10
  storageOverProvisioningPercentage: 100
  storageMinimalAvailablePercentage: 5
persistence:
  defaultClassReplicaCount: 1
EOF
```

> **Note:** The `~` value for `kubeletRootDir` and `defaultDataPath` means these use the
> Longhorn defaults (`/var/lib/kubelet` and `/var/lib/longhorn` respectively). If you set
> custom `KUBELET_DATA` or `PVC_DATA` paths, substitute those here.

Install via Helm:

```bash
helm install longhorn longhorn/longhorn \
  --namespace longhorn-system \
  --create-namespace \
  --version 1.9.2 \
  -f /tmp/longhorn-values.yaml
```

Wait for all pods in longhorn-system to become ready (this can take a few minutes):

```bash
kubectl get pods -n longhorn-system
```

### Install the longhornctl CLI

```bash
sudo curl -L https://github.com/longhorn/cli/releases/download/v1.9.2/longhornctl-linux-amd64 \
  -o /usr/bin/longhornctl
sudo chmod +x /usr/bin/longhornctl
```

### Expose the Longhorn UI via NodePort

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: longhorn-nodeport-svc
  namespace: longhorn-system
spec:
  type: NodePort
  ports:
  - name: http
    nodePort: 31000
    port: 80
    protocol: TCP
    targetPort: http
  selector:
    app: longhorn-ui
  sessionAffinity: None
EOF
```

The Longhorn UI is now accessible at `http://<MGMT_IP>:31000`.

---

## Step 20 — Install k9s (Optional)

k9s is a terminal-based Kubernetes management UI:

```bash
curl -kL https://github.com/derailed/k9s/releases/latest/download/k9s_Linux_amd64.tar.gz \
  -o /tmp/k9s_Linux_amd64.tar.gz
tar -xzf /tmp/k9s_Linux_amd64.tar.gz -C /tmp
sudo cp /tmp/k9s /usr/bin/k9s
```

---

## Step 21 — Verify the Installation

Run the following commands to confirm everything is working:

```bash
# Check node status
kubectl get nodes

# Check all pods across all namespaces
kubectl get pods -A

# Verify the API server is reachable
MGMT_IP=$(hostname -I | awk '{print $1}')
echo "API endpoint: https://$MGMT_IP:6443"

# View the join token (for adding nodes later)
cat /var/lib/rancher/rke2/server/node-token
```

Expected output should show all pods in `Running` state across these namespaces:
- `kube-system` — RKE2 core components (etcd, API server, controller manager, CoreDNS, Calico, etc.)
- `haproxy-controller` — HAProxy ingress controller
- `metallb-system` — MetalLB speaker and controller
- `longhorn-system` — Longhorn storage engine, manager, UI, and CSI components
- `default` — dnsutils pod

---

## Post-Installation Notes

**Joining additional nodes:** To join more nodes to this cluster, retrieve the join token from
`/var/lib/rancher/rke2/server/node-token` and configure the new node's
`/etc/rancher/rke2/config.yaml` with the `server` and `token` fields pointing to this node's
IP on port `9345`.

**Environment variables to persist:** Add the following to your shell profile (e.g., `~/.bashrc`):

```bash
export KUBECONFIG=$HOME/.kube/config
export PATH=$PATH:/var/lib/rancher/rke2/bin
```

**Storage:** Longhorn is the default StorageClass. All PVCs will be provisioned by Longhorn
unless you specify a different StorageClass.

**Ingress:** HAProxy is running as a DaemonSet with `hostNetwork: true` and a `LoadBalancer`
service backed by MetalLB. The MetalLB IP pool is configured with your management IP
(`<MGMT_IP>/32`), so ingress traffic routes directly to your node.
