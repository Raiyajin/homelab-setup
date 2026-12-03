# Homelab Setup

Infrastructure-as-code and GitOps configuration for a single-node homelab: a self-built NAS running Proxmox, with OPNsense handling routing and firewalling, OpenBao for secrets and PKI, and a Talos Kubernetes cluster managed by Argo CD.

## 🧱 Architecture

| Layer | Tooling | Location |
|-------|---------|----------|
| Hypervisor | Proxmox VE | bare metal |
| Firewall / Router image | Packer (OPNsense golden template) | [`iac/packer`](iac/packer) |
| Firewall bootstrap & config (VLANs, ...) | OpenTofu | [`iac/opentofu/opnsense-init`](iac/opentofu/opnsense-init), [`iac/opentofu/opnsense-config`](iac/opentofu/opnsense-config) |
| Platform services (OpenBao LXC) | OpenTofu | [`iac/opentofu/platform`](iac/opentofu/platform) |
| Kubernetes cluster (Talos VMs, GPU worker) | OpenTofu | [`iac/opentofu/kubernetes`](iac/opentofu/kubernetes) |
| Cluster apps | Argo CD app-of-apps + Helm wrapper charts | [`app-of-apps`](app-of-apps), [`charts`](charts) |
| Dependency updates | Renovate | [`renovate.json`](renovate.json) |

### ☸️ Kubernetes Stack
* Networking: Cilium (Gateway API, L2 announcements, LoadBalancer)
* GitOps: Argo CD (app-of-apps), Argo Workflows (CI triggered by GitHub webhooks)
* Secrets: External Secrets backed by OpenBao
* Certificates: cert-manager (Let's Encrypt via OVH DNS + OpenBao internal CA)
* DNS & Exposure: ExternalDNS, Cloudflare Tunnel
* Storage: Longhorn (block), SeaweedFS (S3)
* Identity: Authentik (SSO/OIDC for Argo CD, Argo Workflows, Grafana, Longhorn, ...)
* Observability: kube-prometheus-stack based stack, metrics-server
* GPU: NVIDIA device plugin (RTX 4070 SUPER passed through to a worker)
* Maintenance: Renovate (in-cluster)

## 🚀 Home Lab Node 01 - Self-built NAS

### 🖥️ Hardware Specs
* Case: Fractal Design Node 804 MicroATX Mid Tower Case
* Mobo/CPU: CWWK AMD-7940HS/8845HS
* GPU: GIGABYTE GeForce RTX 4070 SUPER EAGLE OC 12G
* CPU Cooler: Thermalright Assassin X 120R SE PLUS
* RAM: Crucial DDR5 64GB Kit (2x32GB) 5600MHz SODIMM
* SSD (boot): Samsung 970 EVO Plus 1TB NVMe
* PSU: Cooler Master XG 750 Platinum Plus
* HDD: Seagate Exos 26TB 7200rpm SATA 6Gb/s 3.5"

### 🏗️ Core System: CWWK Ryzen 8845HS
* Processor: AMD Ryzen 7 8845HS (8 Cores, 16 Threads) @ 5.1GHz Boost
* Graphics:
    * Integrated Radeon 780M
    * GIGABYTE GeForce RTX 4070 SUPER EAGLE OC 12G
* Networking: 4x Intel i226-V 2.5GbE Controllers (RJ45)

### 🔌 Network Infrastructure
* Router: Freebox Pop
* Primary Switch: TP-Link Unmanaged 8-Port 2.5G (TL-SG108-M2)

### 🌐 Logical Network Mapping
| Physical Port | Interface (OS) | Color | Assignment         | Destination       |
|---------------|----------------|-------|--------------------|-------------------|
| Port 1        | enp4s0         | White | WAN / Proxmox MGMT | ISP Router (2.5G) |
| Port 2        | enp5s0         | Blue  | LAN (High Speed)   | 1G Switch         |
| Port 3        | enp6s0         | Red   | Wifi Access Point  | Access Point      |
| Port 4        | enp7s0         | Black | Direct Link / PC   | Workstation PC    |
| N/A           | Virtual        | N/A   | Insecure           | Internal Only     |

## 📚 Documentation

### Proxmox
* [Static name for network interfaces](docs/proxmox-static-interface-name.md)
* [Add an LVM-thin pool](docs/proxmox-lvm-pool.md)
* [Download ISO images](docs/proxmox-import-os-image.md)
* [Configure GPU passthrough](docs/proxmox-configure-gpu-passthrough.md)
* [Set up the Packer plugin](docs/proxmox-packer-plugin-setup.md)
* [Create an OPNsense golden image template](docs/proxmox-packer-execution.md)
* [Set up the OpenTofu provider](docs/proxmox-opentofu-provider-setup.md)
* [Generate the Talos ISO image](docs/proxmox-talos-download.md)

### OPNsense
* [Add a VLAN](docs/opnsense-add-vlan.md)
* [Internal certificate authority](docs/opnsense-certificate-authority.md)
* [Expose GitHub webhooks](docs/opnsense-github-webhooks.md)

### OpenBao
* [Secret management setup](docs/openbao-setup.md)
* [Intermediate CA (PKI)](docs/openbao-pki.md)

### Kubernetes
* [Single Sign-On with Authentik](docs/kubernetes-authentik-sso.md)
* [Exposing services with Cloudflare Tunnel](docs/kubernetes-cloudflare-tunnel.md)
* [Keeping dependencies up to date with Renovate](docs/kubernetes-renovate.md)
