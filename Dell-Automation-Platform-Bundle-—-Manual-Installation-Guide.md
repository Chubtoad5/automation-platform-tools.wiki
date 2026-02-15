> **Equivalent automated command:**
> `sudo ./ap-tools install ap-bundle -registry <registry:port> <username> <password>`
>
> This guide provides step-by-step manual instructions to prepare the host, install Docker,
> trust the private registry certificate, download and extract the Dell Automation Platform
> bundle, and run the final installation command.
>
> **Prerequisite:** A fully functional RKE2 single-node cluster with Helm, HAProxy Ingress,
> MetalLB, and Longhorn already installed (see the companion RKE2 Manual Installation Guide).

---

## Default Variable Reference

These defaults come from the `ap-tools` script. Replace the placeholder values (marked `changeme`)
with your actual environment values before proceeding.

### Registry & Credentials

| Variable | Default Value | Description |
|---|---|---|
| `REGISTRY_INFO` | *(user-provided)* `<registry:port>` | Registry FQDN/IP and port (e.g., `registry.myhost.edge.lab:8443`) |
| `REG_USER` | *(user-provided)* | Registry username |
| `REG_PASS` | *(user-provided)* | Registry password |

### Global / Environment

| Variable | Default Value | Description |
|---|---|---|
| `MGMT_IP` | `$(hostname -I \| awk '{print $1}')` | Primary host IP address |
| `BASE_DOMAIN` | `edge.lab` | Base domain |
| `HOST_FQDN` | `$(hostname).edge.lab` | Fully qualified hostname |

### Dell Automation Platform

| Variable | Default Value | Description |
|---|---|---|
| `AP_BUNDLE_URL` | `https://dl.dell.com/FOLDER14176884M/1/DellAutomationPlatform_v1.2.0.0.zip` | Download URL for the AP bundle |
| `SKIP_IMAGES_LOADER` | `false` | Skip pushing images to local registry in install-upgrade.sh |
| `REGISTRY_PROJECT_NAME` | `dell-automation` | Project/path on the registry for AP images |
| `ORCHESTRATOR_NAMESPACE` | `dell-orchestrator` | Kubernetes namespace for the orchestrator |
| `PORTAL_NAMESPACE` | `dell-portal` | Kubernetes namespace for the portal |
| `ORCHESTRATOR_FQDN` | `orchestrator.$(hostname).edge.lab` | FQDN for the orchestrator service |
| `PORTAL_FQDN` | `portal.$(hostname).edge.lab` | FQDN for the portal service |
| `PORTAL_COOKIE_DOMAIN` | `edge.lab` | Cookie domain for portal sessions |
| `PORTAL_INGRESS_CLASS_NAME` | `haproxy` | Ingress class used by the Kubernetes cluster |
| `ORG_NAME` | `changeme` | Organization name |
| `ORG_DESC` | `changeme` | Organization description |
| `FIRST_NAME` | `changeme` | Admin user first name |
| `LAST_NAME` | `changeme` | Admin user last name |
| `USERNAME` | `administrator` | Admin username |
| `EMAIL` | `changeme@example.com` | Admin user email |

### Docker Configuration

| Variable | Default Value | Description |
|---|---|---|
| `DOCKER_BRIDGE_CIDR` | `172.30.0.1/16` | Docker bridge network CIDR |

---

## Step 1 — DNS Pre-Flight Checks

Before proceeding, verify that all required FQDNs resolve correctly from the host. All of these
must have valid A records pointing to the appropriate IP addresses.

Using the defaults, the required DNS entries are:

```bash
# Set your variables (adjust to match your environment)
HOST_FQDN="$(hostname).edge.lab"
ORCHESTRATOR_FQDN="orchestrator.${HOST_FQDN}"
PORTAL_FQDN="portal.${HOST_FQDN}"
REG_FQDN="<your-registry-fqdn>"   # e.g., registry.myhost.edge.lab

# Verify each FQDN resolves
for fqdn in \
  "$PORTAL_FQDN" \
  "$ORCHESTRATOR_FQDN" \
  "mtls-${ORCHESTRATOR_FQDN}" \
  "mtls-recovery-${ORCHESTRATOR_FQDN}" \
  "$REG_FQDN"; do
  echo -n "Checking $fqdn... "
  result=$(host -t A "$fqdn" 2>/dev/null | awk '/has address/ {print $NF}' | head -n 1)
  if [ -z "$result" ]; then
    echo "FAILED - does not resolve"
  else
    echo "OK - resolves to $result"
  fi
done
```

All five FQDNs must resolve successfully before continuing:

| FQDN | Example (with defaults) |
|---|---|
| Portal | `portal.<hostname>.edge.lab` |
| Orchestrator | `orchestrator.<hostname>.edge.lab` |
| mTLS Orchestrator | `mtls-orchestrator.<hostname>.edge.lab` |
| mTLS Recovery Orchestrator | `mtls-recovery-orchestrator.<hostname>.edge.lab` |
| Registry | *(your registry FQDN)* |

> **Note:** If you are performing an IP-based install (where `ORCHESTRATOR_FQDN` is set to the
> management IP address instead of a hostname), DNS checks are skipped for the AP FQDNs. The
> registry FQDN must still resolve.

---

## Step 2 — Cluster Resource Pre-Flight Checks

Verify the Kubernetes cluster has enough allocatable resources. The minimum requirements are:

| Resource | Minimum Required |
|---|---|
| CPU | 16 cores |
| Memory | 32 GB |
| Ephemeral Storage | 500 GB |

```bash
# Check allocatable resources
kubectl get nodes -o json | jq '{
  cpu: ([.items[]?.status.allocatable.cpu | sub("m"; "")] | add),
  memory_KiB: ([.items[]?.status.allocatable.memory | sub("Ki$"; "")] | add),
  storage_bytes: ([.items[]?.status.allocatable."ephemeral-storage" | sub("Ki$"; "")] | add)
}'
```

Convert and verify against minimums:
- CPU should be ≥ 16
- Memory (KiB) ÷ 1024 ÷ 1024 should be ≥ 32 GB
- Storage (bytes) ÷ 1024 ÷ 1024 ÷ 1024 should be ≥ 500 GB

---

## Step 3 — Verify NTP Synchronization

Check that the system clock is synchronized. An unsynchronized clock can cause Kubernetes pod
connectivity issues.

```bash
timedatectl status | grep "System clock synchronized"
```

The output should show `System clock synchronized: yes`. If it does not, configure NTP before
continuing:

```bash
sudo timedatectl set-ntp true
```

---

## Step 4 — Configure Host Sysctl Settings for Automation Platform

Apply the required inotify settings for the Dell Automation Platform orchestrator:

```bash
cat <<EOF | sudo tee /etc/sysctl.d/10-ap-orchestrator.conf
fs.inotify.max_user_watches = 1048576
fs.inotify.max_user_instances = 1024
EOF

sudo systemctl restart systemd-sysctl
```

---

## Step 5 — Install the Registry TLS Certificate

Retrieve the TLS certificate from your private registry and install it into the OS trust store.
Replace `<registry>:<port>` with your actual registry address.

```bash
REGISTRY_URL="<registry>:<port>"
REGISTRY_HOSTNAME=$(echo "$REGISTRY_URL" | cut -d':' -f1)
REGISTRY_PORT=$(echo "$REGISTRY_URL" | cut -d':' -f2)
```

### Ubuntu / Debian

```bash
CERT_PATH="/usr/local/share/ca-certificates/${REGISTRY_HOSTNAME}.crt"

openssl s_client -showcerts -connect "${REGISTRY_HOSTNAME}:${REGISTRY_PORT}" \
  < /dev/null 2>/dev/null | openssl x509 -outform PEM | sudo tee "$CERT_PATH" > /dev/null

sudo update-ca-certificates
```

### RHEL / CentOS / Rocky / AlmaLinux / Fedora

```bash
CERT_PATH="/etc/pki/ca-trust/source/anchors/${REGISTRY_HOSTNAME}.crt"

openssl s_client -showcerts -connect "${REGISTRY_HOSTNAME}:${REGISTRY_PORT}" \
  < /dev/null 2>/dev/null | openssl x509 -outform PEM | sudo tee "$CERT_PATH" > /dev/null

sudo update-ca-trust extract
```

### SLES / openSUSE Leap

```bash
CERT_PATH="/etc/pki/trust/anchors/${REGISTRY_HOSTNAME}.crt"

openssl s_client -showcerts -connect "${REGISTRY_HOSTNAME}:${REGISTRY_PORT}" \
  < /dev/null 2>/dev/null | openssl x509 -outform PEM | sudo tee "$CERT_PATH" > /dev/null

sudo update-ca-certificates
```

> **Verify:** Confirm the certificate was saved at the path above. You will need this path
> (referred to as `REG_CERT_FILE_PATH`) in the final installation command.

---

## Step 6 — Install Docker CE

Docker is required by the Dell Automation Platform installer to push container images to the
registry.

### 6a — Configure the Docker Bridge Network

```bash
sudo mkdir -p /etc/docker

cat <<EOF | sudo tee /etc/docker/daemon.json
{
  "bip": "172.30.0.1/16"
}
EOF
```

### 6b — Add the Docker Repository and Install

#### Ubuntu

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo tee /etc/apt/keyrings/docker.asc > /dev/null
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y \
  docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

#### Debian

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo tee /etc/apt/keyrings/docker.asc > /dev/null
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y \
  docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

#### RHEL / Rocky / AlmaLinux

```bash
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

#### CentOS

```bash
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

#### Fedora

```bash
sudo dnf-3 config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

#### SLES / openSUSE Leap

```bash
sudo zypper install -y docker
```

### 6c — Enable and Start Docker

```bash
sudo systemctl enable --now docker
```

### 6d — Add Your User to the Docker Group

```bash
sudo usermod -aG docker $(logname)
```

---

## Step 7 — Restart Docker and RKE2

After installing the registry certificate and Docker, restart both services to ensure they
pick up the new trust store:

```bash
sudo systemctl restart docker
sudo systemctl restart rke2-server.service
```

> **Wait** for the RKE2 service to fully restart before proceeding. Verify pods are healthy:
> ```bash
> kubectl get pods -A
> ```

---

## Step 8 — Download the Dell Automation Platform Bundle

Download the AP bundle zip from Dell's download server:

```bash
WORKING_DIR="$(pwd)/ap-install"
mkdir -p "$WORKING_DIR/bundle"

wget --no-check-certificate \
  --user-agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.3" \
  -O "$WORKING_DIR/DellAutomationPlatform_v1.2.0.0.zip" \
  "https://dl.dell.com/FOLDER14176884M/1/DellAutomationPlatform_v1.2.0.0.zip"
```

> **Note:** The download from `dl.dell.com` requires a browser-style user-agent string. If
> you experience download failures, try downloading the bundle manually via a browser and
> transferring it to the server.

---

## Step 9 — Extract the Bundle

Unzip the outer archive, then unzip any nested archives inside it:

```bash
unzip "$WORKING_DIR/DellAutomationPlatform_v1.2.0.0.zip" -d "$WORKING_DIR/bundle"

# Extract any nested zip files within the bundle
for file in "$WORKING_DIR/bundle/"*.zip; do
  if [ -f "$file" ]; then
    unzip "$file" -d "$WORKING_DIR/bundle/"
    rm -f "$file"
  fi
done

# Make the installer script executable
chmod +x "$WORKING_DIR/bundle/install-upgrade.sh"
```

Verify the installer exists:

```bash
ls -la "$WORKING_DIR/bundle/install-upgrade.sh"
```

---

## Step 10 — Identify the Registry Certificate File Path

The install-upgrade.sh command requires the full path to the registry certificate. Based on
your OS, the cert was saved in Step 5 at one of these locations:

| OS Family | Certificate Path |
|---|---|
| Ubuntu / Debian | `/usr/local/share/ca-certificates/<registry-hostname>.crt` |
| RHEL / CentOS / Rocky / AlmaLinux / Fedora | `/etc/pki/ca-trust/source/anchors/<registry-hostname>.crt` |
| SLES / openSUSE Leap | `/etc/pki/trust/anchors/<registry-hostname>.crt` |

Confirm it exists:

```bash
REGISTRY_HOSTNAME="<your-registry-hostname>"

# Check each possible location
for path in \
  "/usr/local/share/ca-certificates/${REGISTRY_HOSTNAME}.crt" \
  "/etc/pki/ca-trust/source/anchors/${REGISTRY_HOSTNAME}.crt" \
  "/etc/pki/trust/anchors/${REGISTRY_HOSTNAME}.crt"; do
  if [ -f "$path" ]; then
    echo "Found certificate at: $path"
    REG_CERT_FILE_PATH="$path"
    break
  fi
done
```

Note the value of `REG_CERT_FILE_PATH` for the next step.

---

## Step 11 — Run the Dell Automation Platform Installer

With all prerequisites in place, execute the `install-upgrade.sh` script with the required
parameters. Replace all placeholder values with your actual environment settings.

### Using the Script Defaults

The command below uses the default variable values from the ap-tools script. Replace anything
marked with `<...>` or `changeme`:

```bash
sudo ./ap-install/bundle/install-upgrade.sh \
  EO_HOST=orchestrator.$(hostname).edge.lab \
  PORTAL_HOST=portal.$(hostname).edge.lab \
  PORTAL_COOKIE_DOMAIN=edge.lab \
  IMAGE_REG_URL=<registry>:<port>/dell-automation \
  IMAGE_REG_USERNAME=<reg_username> \
  IMAGE_REG_PASSWORD=<reg_password> \
  REGISTRY_CERT_FILE_PATH=<path-from-step-10> \
  SKIP_IMAGES_LOADER=false \
  NAMESPACE=dell-orchestrator \
  PORTAL_NAMESPACE=dell-portal \
  PORTAL_INGRESS_CLASS_NAME=haproxy \
  ORG_NAME=changeme \
  ORG_DESC=changeme \
  FIRST_NAME=changeme \
  LAST_NAME=changeme \
  USERNAME=administrator \
  EMAIL=changeme@example.com
```

### Parameter Reference

| Parameter | Default Value | Description |
|---|---|---|
| `EO_HOST` | `orchestrator.<hostname>.edge.lab` | Orchestrator endpoint FQDN |
| `PORTAL_HOST` | `portal.<hostname>.edge.lab` | Portal endpoint FQDN |
| `PORTAL_COOKIE_DOMAIN` | `edge.lab` | Domain used for portal session cookies |
| `IMAGE_REG_URL` | `<registry:port>/dell-automation` | Full registry path including project name |
| `IMAGE_REG_USERNAME` | *(user-provided)* | Registry username |
| `IMAGE_REG_PASSWORD` | *(user-provided)* | Registry password |
| `REGISTRY_CERT_FILE_PATH` | *(auto-detected from OS)* | Full path to the registry's CA certificate |
| `SKIP_IMAGES_LOADER` | `false` | Set to `true` to skip pushing images (if already pushed) |
| `NAMESPACE` | `dell-orchestrator` | Kubernetes namespace for the orchestrator |
| `PORTAL_NAMESPACE` | `dell-portal` | Kubernetes namespace for the portal |
| `PORTAL_INGRESS_CLASS_NAME` | `haproxy` | Must match the ingress controller installed in the cluster |
| `ORG_NAME` | `changeme` | Organization name for initial setup |
| `ORG_DESC` | `changeme` | Organization description |
| `FIRST_NAME` | `changeme` | Admin user's first name |
| `LAST_NAME` | `changeme` | Admin user's last name |
| `USERNAME` | `administrator` | Admin login username |
| `EMAIL` | `changeme@example.com` | Admin user's email address |

---

## Post-Installation Verification

After the installer completes, verify the deployment:

```bash
# Check orchestrator pods
kubectl get pods -n dell-orchestrator

# Check portal pods
kubectl get pods -n dell-portal

# Check all pods across the cluster
kubectl get pods -A
```

The portal should be accessible at `https://portal.<hostname>.edge.lab` and the orchestrator
API at `https://orchestrator.<hostname>.edge.lab`.

---

## Appendix — Complete Checklist

Use this as a quick-reference checklist before running the installer:

- [ ] RKE2 cluster is running and healthy (`kubectl get nodes` shows `Ready`)
- [ ] HAProxy, MetalLB, and Longhorn Helm charts are deployed and all pods are running
- [ ] All five DNS records resolve (portal, orchestrator, mtls-orchestrator, mtls-recovery-orchestrator, registry)
- [ ] Cluster meets minimum resources: 16 CPU, 32 GB RAM, 500 GB storage
- [ ] NTP is synchronized (`timedatectl` shows `System clock synchronized: yes`)
- [ ] Sysctl inotify settings applied (`/etc/sysctl.d/10-ap-orchestrator.conf`)
- [ ] Registry TLS certificate installed in the OS trust store
- [ ] Docker CE is installed and running
- [ ] Docker and RKE2 services restarted after certificate installation
- [ ] AP bundle downloaded and extracted with `install-upgrade.sh` present
- [ ] Registry certificate file path identified
- [ ] Organization name, description, and admin user details ready
