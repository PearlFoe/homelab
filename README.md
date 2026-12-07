# Homelab

Personal home server cluster for learning and self-hosting. Built as a budget-friendly alternative to renting a VDS, and as a hands-on platform for learning Kubernetes, networking, and infrastructure automation.

> [Читать на русском](docs/ru/README.md)

![Cluster photo](docs/images/v1/homelab.jpg)
![NAS photo](docs/images/v1/nas.jpg)

## Current version

[v1.5](docs/en/v1/README.md) — four Dell Optiplex 3060 nodes running k3s, with TrueNAS storage and WireGuard access via a VPS. Ansible configures the nodes, Helmfile deploys applications, and Traefik serves their internal domains over HTTPS. Applications store data on Longhorn volumes and NFS shares.

## Version history

| Version | Period | Description |
|---------|--------|-------------|
| [v1.5](docs/en/v1/README.md) | December 2026 – present | Helmfile-managed applications, Longhorn and NFS storage, internal DNS and a shared HTTPS gateway |
| [v1.4](docs/en/v1/README.md) | June 2026 – December 2026 | Node upgrade: 24 GB RAM and 1 TB SSD per node, external Kingston SSD removed |
| [v1.3](docs/en/v1/README.md) | June 2026 | Keenetic WiFi network for accessing public cluster services |
| [v1.2](docs/en/v1/README.md) | May 2026 – June 2026 | Remote access via WireGuard VPN through a rented VPS, local access via cable to MikroTik |
| [v1.1](docs/en/v1/README.md) | May 2026 | Added Ugreen DXP4800 Pro NAS with TrueNAS, 2x 10 TB WD Red Plus in ZFS mirror |
| [v1](docs/en/v1/README.md) | November 2025 – May 2026 | 4x Dell Optiplex 3060, k3s cluster (3 masters + 1 worker), MikroTik hEX S, WiFi bridge for internet |
