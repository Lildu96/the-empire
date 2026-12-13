## Dexus

**Role:** Primary infrastructure and application server

### Native Services

| Service | Ports | Purpose |
|---|---|---|
| Caddy | TCP 80, 443; UDP 443 | Reverse proxy and TLS termination |
| BIND9 | TCP/UDP 53 | Internal DNS and split-horizon resolution |
| Docker | N/A | Application containerisation |
| Containerd | N/A | Container runtime |
| SSH | TCP 22 | Remote administration |
| Tailscale | UDP 41641 | Private networking |
| NetworkManager | N/A | Network connectivity |
| Cron | N/A | Scheduled tasks |
| Systemd Timesyncd | N/A | Time synchronisation |

### Containerised Applications

| Application | Host Ports | Purpose |
|---|---|---|
| Authentik | TCP 9000, 9444 | Identity and access management |
| Immich | TCP 2283 | Photo management and backup |
| Grafana | TCP 3000 | Monitoring dashboards |
| Prometheus | TCP 9090 | Metrics collection |
| Node Exporter | TCP 9100 | Host metrics |
| cAdvisor | TCP 8080 | Container metrics |
| CouchDB | TCP 5984 | Obsidian LiveSync database |
| Vikunja | TCP 3456 (localhost) | Project and task management |
| Discord Relay | Internal only | Vikunja reminder notifications |
| BuJet Backend | TCP 8001 (localhost) | Personal finance API |
| BuJet Frontend | TCP 8002 (localhost) | Personal finance application |
| Codex | TCP 3001 (localhost) | Exam practice application |
| Age Match Radar | TCP 3002 (localhost) | Gaming dashboard |

### Supporting Containers

| Container | Purpose |
|---|---|
| Immich PostgreSQL | Photo application database |
| Immich Machine Learning | Photo analysis and recognition |
| Immich Valkey | Caching and job queues |
| Authentik Worker | Background identity management tasks |
| Authentik PostgreSQL | Identity management database |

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

### Application Services

| Service | Ports | Purpose |
|---|---|---|
| Caddy | TCP 80 | Reverse proxy |
| File Browser | TCP 8080 | Web-based file management |
| Samba | TCP 139, 445 | Personal and shared network drives |
| NFSv4 | TCP 2049 | Remote application storage |
| Syncthing | TCP 8384, TCP/UDP 22000, UDP 21027 | File synchronisation and discovery |
| Prometheus Node Exporter | TCP 9100 | System monitoring |
| SMART Monitoring | N/A | Disk health monitoring |
| SSH | TCP 22 | Remote administration |
| Tailscale | UDP 41641 | Private networking |

### Configuration Locations

| Service | Location |
|---|---|
| Caddy | `/etc/caddy/Caddyfile` |
| File Browser | `/etc/systemd/system/filebrowser.service` |
| File Browser database | `/var/lib/filebrowser/filebrowser.db` |
| Samba | `/etc/samba/smb.conf` |
| NFS exports | `/etc/exports` |
| NFS configuration | `/etc/nfs.conf` |
| NFS protocol override | `/etc/nfs.conf.d/10-v4-only.conf` |
| Node Exporter | `/etc/default/prometheus-node-exporter` |
| Persistent mounts | `/etc/fstab` |
| Obsidian backup check | `/usr/local/sbin/check-obsidian-backup` |

### Persistent Storage

- Primary storage: 4 TB HDD
- Filesystem: ext4
- Mount point: `/mnt/storage`
- File Browser root: `/mnt/storage`

### Service Startup

- Application services are managed through systemd.
- Syncthing runs as a user-level systemd service.
- User lingering is enabled for unattended Syncthing startup.
- NetworkManager manages network connectivity.
- WPA supplicant supports wireless connectivity.

### Scheduled Tasks

| Task | Frequency |
|---|---|
| Obsidian backup freshness check | Daily at 06:00 |
| SMART metrics collection | Every 15 minutes |
| APT metrics collection | Every 15 minutes |
| Automatic package updates | Daily |
| Log rotation | Daily |

Sensitive addresses, credentials and user-specific access
rules are maintained separately from this repository.
