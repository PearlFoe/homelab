# Software

## Operating system

- **Cluster nodes** (d1-d4): [Ubuntu Server](https://ubuntu.com/server) 24.04.4 LTS
- **NAS** (Ugreen DXP4800 Pro): [TrueNAS](https://www.truenas.com/) (installed instead of stock firmware)

## Configuration management

All node configuration is managed via **[Ansible](https://docs.ansible.com/)**, ensuring repeatability, idempotency, and the ability to quickly reproduce the setup when needed.

The k3s cluster was deployed using the [k3s-ansible](https://github.com/timothystewart6/k3s-ansible) playbook (by Techno Tim).

[Helmfile](https://helmfile.readthedocs.io/) declares the application and infrastructure releases in the `git-ops` repository, including chart versions, configuration and deployment dependencies.

## Orchestration: k3s

All four nodes run [k3s](https://k3s.io/) `v1.36.6+k3s1` as of 7 December 2026.

### Cluster topology

```mermaid
graph TB
    subgraph k3s ["k3s Cluster"]
        D1["d1 - master + etcd"]
        D2["d2 - master + etcd"]
        D3["d3 - master + etcd"]
        D4["d4 - worker"]
        D1 <-->|etcd| D2
        D2 <-->|etcd| D3
        D1 <-->|etcd| D3
    end
```

- **3 master nodes** (d1, d2, d3) with built-in [etcd](https://etcd.io/) for HA
- **1 worker node** (d4)
- Workloads can run on **any node**, including master nodes (taints removed)

## Services and applications

| Service | Purpose |
|---------|---------|
| [CloudNativePG](https://github.com/cloudnative-pg/cloudnative-pg) | [PostgreSQL](https://www.postgresql.org/) with one primary and two asynchronous replicas. Placement can change after rescheduling or failover. |
| [Forgejo](https://forgejo.org/) | Self-hosted Git forge for storing repositories |
| [Taiga](https://taiga.io/) | Project and task management |
| [qBittorrent](https://www.qbittorrent.org/) | Torrent client |
| [Grafana](https://grafana.com/) | Dashboards and metrics visualization |
| [Homepage](https://gethomepage.dev/) | Start page linking to the services |
| [Technitium DNS](https://technitium.com/dns/), [MetalLB](https://metallb.io/), [Traefik](https://doc.traefik.io/traefik/) | Internal DNS, LAN service addresses and the shared gateway |
| [Immich](https://immich.app/), [Valkey](https://valkey.io/) | Photo and video library with mobile uploads and a job queue |
| [Jellyfin](https://jellyfin.org/), [Navidrome](https://www.navidrome.org/) | Video and music streaming. Jellyfin uses Intel Quick Sync for transcoding. |
| [Seerr](https://github.com/seerr-team/seerr), [Radarr](https://radarr.video/), [Sonarr](https://sonarr.tv/), [Lidarr](https://lidarr.audio/) | Media requests and management of movies, series and music |
| [Prowlarr](https://prowlarr.com/), [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) | Indexer management and support for indexer requests |
| [slskd](https://github.com/slskd/slskd) | Soulseek client for music downloads |
| [Kiwix](https://kiwix.org/) | Offline reference library |
| [Prometheus](https://prometheus.io/), [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) | Metrics collection and alert routing |
| [RabbitMQ](https://www.rabbitmq.com/) | Shared three-node message broker |

## Persistent storage

- **[Longhorn](https://longhorn.io/)** provides block volumes for application configuration and frequently written data. The default replica count for new volumes is three.
- **TrueNAS NFS** holds large and shared files, including media libraries and torrent downloads. Multiple applications can mount the same share.
- **[local-path](https://github.com/rancher/local-path-provisioner)** provides node-local volumes for the PostgreSQL instances. CloudNativePG replicates the database between instances.
