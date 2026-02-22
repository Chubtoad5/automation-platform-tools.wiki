If you prefer to install Harbor without the script, follow these steps. All commands assume root or sudo access.

## Step 1: Install Docker

Install Docker CE and its dependencies. Refer to the [official Docker documentation](https://docs.docker.com/engine/install/) for your distribution. For Ubuntu:

```bash
# Add Docker GPG key and repository
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" \
  | tee /etc/apt/sources.list.d/docker.list > /dev/null

apt-get update
apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

systemctl enable --now docker
usermod -aG docker $USER
```

## Step 2: Generate TLS Certificates

Replace `<FQDN>` with your registry hostname (e.g., `registry.example.com`) and `<IP>` with the host's IP address.

```bash
FQDN="registry.example.com"
DAYS=3650
CERT_DIR="./certs"
mkdir -p $CERT_DIR

# Generate CA
openssl genrsa -out $CERT_DIR/ca.key 4096
openssl req -x509 -new -nodes -sha512 -days $DAYS \
  -subj "/C=US/ST=MA/L=Boston/O=MyOrg/CN=$FQDN" \
  -key $CERT_DIR/ca.key -out $CERT_DIR/ca.crt

# Generate server key and CSR
openssl genrsa -out $CERT_DIR/$FQDN.key 4096
openssl req -sha512 -new \
  -subj "/C=US/ST=MA/L=Boston/O=MyOrg/CN=$FQDN" \
  -key $CERT_DIR/$FQDN.key -out $CERT_DIR/$FQDN.csr

# Create SAN extension file
cat > $CERT_DIR/v3.ext <<EOF
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
IP.1=<IP>
DNS.1=$FQDN
DNS.2=$(hostname)
EOF

# Sign the certificate
openssl x509 -req -sha512 -days $DAYS \
  -extfile $CERT_DIR/v3.ext \
  -CA $CERT_DIR/ca.crt -CAkey $CERT_DIR/ca.key -CAcreateserial \
  -in $CERT_DIR/$FQDN.csr -out $CERT_DIR/$FQDN.crt

# Convert to .cert for Docker
openssl x509 -inform PEM -in $CERT_DIR/$FQDN.crt -out $CERT_DIR/$FQDN.cert
```

## Step 3: Install Certificates for Docker

```bash
FQDN="registry.example.com"
PORT=443

mkdir -p /etc/docker/certs.d/$FQDN:$PORT
cp $CERT_DIR/$FQDN.cert /etc/docker/certs.d/$FQDN:$PORT/
cp $CERT_DIR/$FQDN.key  /etc/docker/certs.d/$FQDN:$PORT/
cp $CERT_DIR/ca.crt      /etc/docker/certs.d/$FQDN:$PORT/

# Make CA available for client download
mkdir -p /data/ca_download
cp $CERT_DIR/$FQDN.crt /data/ca_download/ca.crt

systemctl restart docker
```

## Step 4: Download and Extract Harbor

```bash
HARBOR_VERSION="2.14.1"
curl -fsSLO https://github.com/goharbor/harbor/releases/download/v${HARBOR_VERSION}/harbor-offline-installer-v${HARBOR_VERSION}.tgz
tar xzvf harbor-offline-installer-v${HARBOR_VERSION}.tgz -C /opt/
```

## Step 5: Configure harbor.yml

Edit `/opt/harbor/harbor.yml` with your settings. The critical fields are:

```yaml
hostname: registry.example.com

https:
  port: 443
  certificate: /path/to/certs/registry.example.com.crt
  private_key: /path/to/certs/registry.example.com.key

harbor_admin_password: "YourSecurePassword"

data_volume: /data
```

## Step 6: Run the Harbor Installer

```bash
/opt/harbor/install.sh
```

### Step 7: Create a Systemd Service (Optional)

```bash
cat > /etc/systemd/system/harbor-docker.service <<EOF
[Unit]
Description=Harbor
After=docker.service systemd-networkd.service systemd-resolved.service
Requires=docker.service

[Service]
Type=forking
Restart=on-failure
RestartSec=5
ExecStart=/usr/bin/docker compose -f /opt/harbor/docker-compose.yml up -d
ExecStop=/usr/bin/docker compose -f /opt/harbor/docker-compose.yml down
RemainAfterExit=true

[Install]
WantedBy=multi-user.target
EOF

chmod 644 /etc/systemd/system/harbor-docker.service
systemctl daemon-reload
systemctl enable --now harbor-docker.service
```

## Step 8: Verify

Open `https://<FQDN>` in a browser and log in with the admin credentials.

---

# Appendix B: Air-Gapped Installation

Use this workflow when the target host has no internet access.

## Preparation (on a connected host)

The connected host must be running the **same OS and version** as the target.

1. Clone this repository on the connected host:

   ```bash
   git clone <repo-url>
   cd harbor-registry-installer
   ```

2. Run the offline preparation command:

   ```bash
   sudo bash install_harbor.sh offline-prep
   ```

   This will:
   - Download Docker CE packages for your OS
   - Download the Harbor offline installer tarball
   - Bundle everything into `harbor-offline-package.tar.gz`

3. Transfer `harbor-offline-package.tar.gz` to the air-gapped host via USB drive, SCP over a bastion, or other secure transport.

## Installation (on the air-gapped host)

1. Extract the archive:

   ```bash
   tar xzvf harbor-offline-package.tar.gz
   ```

2. Run the installer as usual:

   ```bash
   sudo bash install_harbor.sh install-harbor
   ```

   The script automatically detects the presence of `offline-packages.tar.gz` and `VERSION.txt` inside `harbor-install-files/` and switches to offline mode. No internet access is required.

## What the Offline Package Contains

| File | Purpose |
|---|---|
| `harbor-install-files/apt-packages/offline-packages.tar.gz` | Pre-downloaded Docker CE `.deb` or `.rpm` packages |
| `harbor-install-files/apt-packages/install_packages.sh` | Package installer helper script |
| `harbor-install-files/harbor-offline-installer-v<VERSION>.tgz` | Harbor container images and installer |
| `harbor-install-files/VERSION.txt` | Marker file indicating offline mode |
| `install_harbor.sh` | This script |

## Notes for Air-Gapped Environments

- The offline package is **OS-version specific**. A package built on Ubuntu 22.04 will not work on Ubuntu 24.04 or RHEL.
- Harbor's Trivy vulnerability scanner requires database updates from the internet. In air-gapped mode, set `skip_update: true` and `offline_scan: true` in `harbor.yml` under the `trivy:` section, or manually supply the Trivy DB.
- After installation, distribute the CA certificate (`/data/ca_download/ca.crt`) to all Docker clients on the local network that need to push or pull images.