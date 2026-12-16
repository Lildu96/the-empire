# NAS Storage

## Dexus

### Network Mounts

| Source | Mount Point | Protocol | Access |
|---|---|---|---|
| `<NAS_LAN_IP>:/mnt/storage/users/<user>/media/photos` | `/mnt/nasberry/photos` | NFS v4.2 | RW |

### Mount Configuration

- Configuration: `/etc/fstab`
- Options: `defaults,_netdev,nofail,x-systemd.automount`
- Transport: TCP
- Mount behaviour: Hard
- Authentication: `sec=sys`

### Startup Behaviour

- Docker and NFS are ordered after `network-online.target`.
- Docker has no explicit dependency on the NFS mount.
- The NFS mount has no explicit ordering dependency on Tailscale.
- Immich uses Docker's `always` restart policy.

Storage availability is not explicitly guaranteed before
Immich starts. Reboot and recovery behaviour has not yet
been tested.

## Nasberrypi

### Local Storage

| Device | Mount Point | Filesystem | Access |
|---|---|---|---|
| `/dev/sda1` | `/mnt/storage` | ext4 | RW |

- Configuration: `/etc/fstab`
- Device identification: UUID
- Mount options: `defaults,nofail`

### NFS Exports

Configuration: `/etc/exports`

| Export | Allowed Client | Access |
|---|---|---|
| `/mnt/storage/users/<user>/media/photos` | Dexus LAN IP | RW |

Export options:

- `sync`
- `no_subtree_check`
- `all_squash`
- `anonuid=1000`
- `anongid=1000`

All NFS client users are mapped to UID and GID 1000.

### NFS Client Restrictions

- Dexus is the only authorised NFS client.
- Access is restricted to its LAN IP.
- The Dexus Tailscale IP is not currently authorised.

### Samba Shares

Configuration: `/etc/samba/smb.conf`

| Share | Directory | Authorised Users | Access |
|---|---|---|---|
| Personal shares (3) | `/mnt/storage/users/<user>` | Respective owner | RW |
| Shared | `/mnt/storage/shared`| Authorised group members | RW |

- Server role: Standalone
- Personal file creation mask: `0600`
- Personal directory creation mask: `0700`
- Shared file creation mask: `0664`
- Shared directory creation mask: `02775`
- Shared directory group: `sharedusers`
- Access-based share enumeration enabled.
- Unreadable files hidden.

### Startup Behaviour

- `nfs-server.service` requires and starts after `mnt-storage.mount`.
- `smbd.service` has no explicit dependency on `mnt-storage.mount`.
- Both services are ordered after `network-online.target`.
- The storage disk is configured with `nofail`.

Samba can start without the storage disk being mounted,
potentially leaving shares unavailable.

## Altar

### Network Mounts

| Source | Mount Point | Protocol | Access |
|---|---|---|---|
| `//nasberrypi/<user>` | `/mnt/nasberrypi/<user>` | SMB 3.1.1 | RW |
| `//nasberrypi/shared` | `/mnt/nasberrypi/shared` | SMB 3.1.1 | RW |

### Mount Configuration

- Configuration: `/etc/fstab`
- Authentication: Credentials file
- Options: `uid=1000,gid=1000,vers=3.1.1,_netdev,nofail,x-systemd.automount`
- Mount behaviour: Soft
- Hostname resolution: Tailscale MagicDNS

### Startup Behaviour

Both SMB shares are managed by generated systemd
automount units, allowing on-demand mounting without
requiring NAS availability during boot.