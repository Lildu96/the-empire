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

### Service Optimisation

Completed on 13 December 2026:

- Disabled NFSv3 in favour of NFSv4.
- Permanently masked RPCBind and RPC Statd.
- Permanently masked Avahi.
- Disabled unused NVMe-over-Fabrics services.
- Restored WPA supplicant for wireless connectivity.
- Retained NFS identity mapping and emergency console access.

NFS server restarts, remote storage access and Immich
application access were successfully verified.

### Migration Dependencies

- NFS export permissions currently depend on Dexus's LAN address.
- Dexus's NFS mount must transition to Tailscale.
- Samba and Syncthing connectivity must be preserved.
- File Browser and monitoring access must be reviewed.
- Wireless connectivity must be configured before relocation.
- Full reboot validation remains outstanding.

Sensitive addresses, credentials and user-specific access
rules are maintained separately from this repository.
