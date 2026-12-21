## Dexus

**Role:** Primary infrastructure and application server

### Native Services

| Service | Hostname | Ports | Purpose |
|---|---|---|---|
| Caddy | Multiple | TCP 80, 443; UDP 443 | Reverse proxy and TLS termination |
| BIND9 | dexus | TCP/UDP 53 | Internal DNS and split-horizon resolution |
| Docker | N/A | N/A | Application containerisation |
| Containerd | N/A | N/A | Container runtime |
| SSH | dexus | TCP 22 | Remote administration |
| Tailscale | dexus | UDP 41641 | Private networking |
| NetworkManager | N/A | N/A | Network connectivity |
| Cron | N/A | N/A | Scheduled tasks |
| Systemd Timesyncd | N/A | N/A | Time synchronisation |

### Containerised Applications

| Application | Hostname | Host Ports | Purpose | Persistent Storage |
|---|---|---|---|---|---|
| Authentik | auth.dexus | TCP 9000, 9444 | Identity and access management | `/opt/docker/authentik/data` |
| Immich | photos.dexus | TCP 2283 | Photo management and backup | `/mnt/nasberrypi/photos/immich` |
| Grafana | grafana.dexus | TCP 3000 | Monitoring dashboards | `/opt/docker/monitoring/grafana` |
| Prometheus | dexus | TCP 9090 | Metrics collection | Volume: `monitoring_prometheus_data` |
| Node Exporter | dexus | TCP 9100 | Host metrics | `/var/lib/node_exporter/textfile_collector` |
| cAdvisor | dexus | TCP 8080 | Container metrics | None |
| CouchDB | dexus | TCP 5984 | Obsidian LiveSync database | `/opt/docker/obsidian/data` |
| Vikunja | kanban.dexus | TCP 3456 (localhost) | Project and task management | `/opt/docker/vikunja/db`, `/opt/docker/vikunja/files` |
| Discord Relay | N/A | N/A | Vikunja reminder notifications | None |
| BuJet Backend | bujet.dexus | TCP 8001 (localhost) | Personal finance API | `/opt/docker/bujet/backend/data` |
| BuJet Frontend | bujet.dexus | TCP 8002 (localhost) | Personal finance application | None |
| Codex | codex.dexus | TCP 3001 (localhost) | Exam practice application | Volume: `exam-practice-lab-docker_exam-practice-data` |
| Age Match Radar | aoe.dexus | TCP 3002 (localhost) | Gaming dashboard | Volume: `age-match-radar_match_cache` |

### Supporting Containers

| Container | Host Ports | Purpose | Persistent Storage |
|---|---|---|---|
| Immich PostgreSQL | Internal | Photo application database | `/opt/immich/postgres` |
| Immich Machine Learning | Internal | Photo analysis and recognition | Volume: `immich_model-cache` |
| Immich Valkey | Internal | Caching and job queues | None |
| Authentik Worker | Internal | Background identity management tasks | `/opt/docker/authentik/data` |
| Authentik PostgreSQL | Internal | Identity management database | Volume: `authentik_database` |

### Configuration Locations

| Service | Location |
|---|---|
| Caddy | `/etc/caddy/Caddyfile` |
| Caddy sites | `/etc/caddy/sites/` |
| BIND9 | `/etc/bind/` |
| DNS zones | `/etc/bind/zones/` |
| Docker Compose projects | `/opt/docker/` |
| Immich Compose project | `/opt/immich/` |
| Persistent mounts | `/etc/fstab` |

### Persistent Storage

- Primary storage: 1 TB NVMe SSD
- Secondary storage: 2 TB HDD
- Remote storage: Nasberrypi via NFSv4.2
- NFS mount point: `/mnt/nasberrypi/photos`

### Service Startup

- Native services are managed through systemd.
- Containerised applications are managed through Docker Compose.
- NetworkManager manages network connectivity.
- The Obsidian backup service verifies Nasberrypi connectivity
  before stopping CouchDB.

### Scheduled Tasks

| Task | Frequency |
|---|---|
| Docker service metrics | Every 30 seconds |
| BuJet recurring transactions | Daily at 00:00 |
| Obsidian backup | Daily at 03:00 |
| Obsidian backup cleanup | Sunday at 04:00 |
| Log rotation | Daily |
| Filesystem TRIM | Weekly |


## Nasberrypi

**Role:** Network-attached storage and file synchronisation server

### Native Services

| Service | Hostname | Ports | Purpose | Conig Location |
|---|---|---|---|---|
| Caddy | Multiple | TCP 80 | Reverse proxy | `/etc/caddy/Caddyfile` |
| Samba | nasberrypi | TCP 139, 445 | Personal and shared network drives | `/etc/samba/smb.conf` |
| NFSv4 | nasberrypi | TCP 2049 | Remote application storage |
| Syncthing | syncthing.dexus | TCP 8384, TCP/UDP 22000, UDP 21027 | File synchronisation and discovery | `~/.local/state/syncthing/` |
| Prometheus Node Exporter | nasberrypi | TCP 9100 | System monitoring | `/etc/default/prometheus-node-exporter` |
| SMART Monitoring | N/A | N/A | Disk health monitoring |
| SSH | nasberrypi | TCP 22 | Remote administration |
| Tailscale | nasberrypi | UDP 41641 | Private networking |
| NetworkManager | N/A | N/A | Network connectivity |
| WPA Supplicant | N/A | N/A | Wireless connectivity |

### Containerised Applications

No running containerised applications.

### Configuration Locations

| Service | Location |
|---|---|
| Caddy sites | `/etc/caddy/sites/` |
| NFS exports | `/etc/exports` |
| NFS configuration | `/etc/nfs.conf` |
| NFS protocol override | `/etc/nfs.conf.d/10-v4-only.conf` |
| Persistent mounts | `/etc/fstab` |
| Obsidian backup check | `/usr/local/sbin/check-obsidian-backup` |

### Persistent Storage

- Primary storage: 4 TB HDD
- Filesystem: ext4
- Mount point: `/mnt/storage`

### Service Startup

- Native services are managed through systemd.
- Syncthing runs as a user-level systemd service.
- User lingering is enabled for unattended Syncthing startup.
- NetworkManager manages network connectivity.
- WPA Supplicant supports wireless connectivity.

### Scheduled Tasks

| Task | Frequency |
|---|---|
| Obsidian backup freshness check | Daily at 06:00 |
| SMART metrics collection | Every 15 minutes |
| APT metrics collection | Every 15 minutes |
| Automatic package updates | Daily |
| Log rotation | Daily |


---

Sensitive addresses, credentials and user-specific access
rules are maintained separately from this repository.
