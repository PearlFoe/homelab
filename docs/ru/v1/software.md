# Софт

## Операционная система

- **Ноды кластера** (d1-d4): [Ubuntu Server](https://ubuntu.com/server) 24.04.4 LTS
- **NAS** (Ugreen DXP4800 Pro): [TrueNAS](https://www.truenas.com/) (установлена вместо стоковой прошивки)

## Управление конфигурацией

Конфигурация всех нод управляется через **[Ansible](https://docs.ansible.com/)** – это обеспечивает повторяемость, идемпотентность и возможность быстро воспроизвести настройки при необходимости.

k3s кластер развёрнут с помощью плейбука [k3s-ansible](https://github.com/timothystewart6/k3s-ansible) (by Techno Tim).

В репозитории `git-ops` [Helmfile](https://helmfile.readthedocs.io/) задаёт релизы приложений и инфраструктуры, версии чартов, параметры и зависимости при развёртывании.

## Оркестрация: k3s

На 7 декабря 2026 года на всех четырёх узлах установлен [k3s](https://k3s.io/) `v1.36.6+k3s1`.

### Топология кластера

```mermaid
graph TB
    subgraph k3s ["k3s Кластер"]
        D1["d1 - мастер + etcd"]
        D2["d2 - мастер + etcd"]
        D3["d3 - мастер + etcd"]
        D4["d4 - воркер"]
        D1 <-->|etcd| D2
        D2 <-->|etcd| D3
        D1 <-->|etcd| D3
    end
```

- **3 мастер-ноды** (d1, d2, d3) с встроенным [etcd](https://etcd.io/) для HA
- **1 воркер-нода** (d4)
- Рабочая нагрузка может запускаться на **любой ноде**, включая мастер-ноды (taints сняты)

## Сервисы и приложения

| Сервис | Назначение |
|--------|-----------|
| [CloudNativePG](https://github.com/cloudnative-pg/cloudnative-pg) | [PostgreSQL](https://www.postgresql.org/) с одним primary и двумя асинхронными репликами. Размещение экземпляров может меняться при перезапуске или переключении primary. |
| [Forgejo](https://forgejo.org/) | Self-hosted Git-хостинг для хранения репозиториев |
| [Taiga](https://taiga.io/) | Управление задачами и проектами |
| [qBittorrent](https://www.qbittorrent.org/) | Торрент-клиент |
| [Grafana](https://grafana.com/) | Дашборды и визуализация метрик |
| [Homepage](https://gethomepage.dev/) | Стартовая страница со ссылками на сервисы |
| [Technitium DNS](https://technitium.com/dns/), [MetalLB](https://metallb.io/), [Traefik](https://doc.traefik.io/traefik/) | Внутренний DNS, IP-адреса сервисов в LAN и общий шлюз |
| [Immich](https://immich.app/), [Valkey](https://valkey.io/) | Библиотека фото и видео с мобильной загрузкой и очередью задач |
| [Jellyfin](https://jellyfin.org/), [Navidrome](https://www.navidrome.org/) | Стриминг видео и музыки. Для транскодинга Jellyfin настроен Intel Quick Sync. |
| [Seerr](https://github.com/seerr-team/seerr), [Radarr](https://radarr.video/), [Sonarr](https://sonarr.tv/), [Lidarr](https://lidarr.audio/) | Запросы пользователей и управление коллекциями фильмов, сериалов и музыки |
| [Prowlarr](https://prowlarr.com/), [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) | Управление индексаторами и обработка запросов к ним |
| [slskd](https://github.com/slskd/slskd) | Клиент Soulseek для загрузки музыки |
| [Kiwix](https://kiwix.org/) | Офлайн-библиотека справочных материалов |
| [Prometheus](https://prometheus.io/), [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) | Сбор метрик и маршрутизация оповещений |
| [RabbitMQ](https://www.rabbitmq.com/) | Общий брокер сообщений из трёх узлов |

## Хранение данных

- **[Longhorn](https://longhorn.io/)** предоставляет блочные тома для конфигурации приложений и данных с частой записью. Для новых томов по умолчанию создаются три копии.
- **NFS на TrueNAS** хранит крупные и общие файлы, включая медиатеки и загрузки торрентов. Несколько приложений могут подключать один сетевой ресурс.
- **[local-path](https://github.com/rancher/local-path-provisioner)** предоставляет локальные тома узлов для экземпляров PostgreSQL. CloudNativePG управляет репликацией базы между экземплярами.
