# Network and Service Dependencies

An overview of communication between the Empire's hosts,
applications and infrastructure services.

## Inter-Host Dependencies

| Source | Destination | Protocol / Port | Purpose | Connection |
|---|---|---|---|---|
| Dexus | Nasberrypi | NFS / TCP 2049 | Immich photo storage | LAN |
| Dexus | Nasberrypi | HTTP / TCP 9100 | Node Exporter metrics | Tailscale |
| Dexus | Nasberrypi | HTTP / TCP 8384 | Syncthing metrics | Tailscale |
| Dexus | Nasberrypi | SFTP / TCP 22 | Obsidian Restic backups and retention | Tailscale |
| Altar | Dexus | SSH / TCP 22 | Remote administration | Tailscale |
| Altar | Nasberrypi | SSH / TCP 22 | Remote administration | Tailscale |
| Altar | Nasberrypi | SMB / TCP 445 | Shared network drives | Tailscale |
| Syncthing peers | Nasberrypi | TCP 22000 | File synchronisation | Tailscale |


## LAN Dependencies

### Dexus

| Dependency | Configuration | Purpose |
|---|---|---|
| Nasberrypi NFS | `/etc/fstab` | Remote Immich storage |
| Router DHCP | NetworkManager | Physical network connectivity |
| Default gateway | NetworkManager | Internet connectivity |

The NFS mount currently references Nasberrypi's LAN address directly. Both the persistent mount configuration and an active LAN connection have been verified.

### Nasberrypi

| Dependency | Configuration | Purpose |
|---|---|---|
| NFS export | `/etc/exports` | Permits storage access from Dexus's LAN address |
| Router DHCP | NetworkManager | Physical network connectivity |
| Default gateway | NetworkManager | Internet connectivity |

### DNS Dependencies

### Dexus

| Component | Configuration |
|---|---|
| DNS server | BIND9 |
| Internal zone | `.dexus` |
| DNS architecture | Split-horizon |
| Tailscale zone file | `/etc/bind/zones/db.dexus.tailscale` |
| LAN zone file | `/etc/bind/zones/db.dexus.lan` |
| Upstream forwarders | Cloudflare |
| DNSSEC validation | Automatic |
| Listening interfaces | All IPv4 and IPv6 interfaces |
| System DNS resolver | Tailscale DNS |
| NetworkManager primary DNS | Cloudflare |
| NetworkManager secondary DNS | Cloudflare |

Tailscale split DNS directs `.dexus` queries to BIND9.

BIND9 returns Tailscale DNS records to Tailscale,
localhost and Docker clients. The LAN view is retained
for permitted LAN clients until cutover.

#### DNS Records

| Hostname | LAN Destination | Tailscale Destination |
|---|---|---|
| `dexus` | Dexus | Dexus |
| `*.dexus` | Dexus | Dexus |
| `nasberrypi.dexus` | Nasberrypi | Nasberrypi |
| `syncthing.dexus` | Nasberrypi | Nasberrypi |
| `files.dexus` | Nasberrypi | Dexus |

| DNS View | Record Types | TTL |
|---|---|---|
| LAN | A | 300 seconds |
| Tailscale | A, AAAA | 300 seconds |

Both views use wildcard records pointing to Dexus,
with explicit records overriding the default destination.

### Nasberrypi

| Component | Configuration |
|---|---|
| System DNS resolver | Tailscale DNS |
| NetworkManager primary DNS | Cloudflare |
| NetworkManager secondary DNS | Cloudflare |
| Internal hostname resolution | `.dexus` |

Both servers use manually configured external DNS
resolvers independently of the physical LAN's DNS
settings.

## Reverse Proxy Dependencies

### Dexus

| Hostname | Application | Protocol | Upstream | Connection |
|---|---|---|---|---|
| grafana.dexus | Grafana | HTTP | localhost:3000 | Localhost |
| aoe.dexus | Age Match Radar | HTTP | 127.0.0.1:3002 | Localhost |
| photos.dexus | Immich | HTTP | localhost:2283 | Localhost |
| kanban.dexus | Vikunja | HTTP | 127.0.0.1:3456 | Localhost |
| codex.dexus | Codex | HTTP | localhost:3001 | Localhost |
| itoc.dexus | ITOC Observability | HTTP | 127.0.0.1:8000 | Localhost |
| auth.dexus | Authentik | HTTPS | localhost:9000 | Localhost |
| bujet.dexus | BuJet Backend | HTTPS | 127.0.0.1:8001 | Localhost |
| bujet.dexus | BuJet Frontend | HTTPS | 127.0.0.1:8002 | Localhost |

#### Authentication Dependencies

| Application | Authentication Provider | Upstream |
|---|---|---|
| BuJet | Authentik | auth.dexus:9000 |

BuJet uses Caddy's forward_auth directive to authenticate
requests through Authentik.

Caddy imports site configurations from
`/etc/caddy/sites/*.caddy`.

### Nasberrypi

| Hostname | Application | Protocol | Upstream | Connection |
|---|---|---|---|---|
| syncthing.dexus | Syncthing | HTTP | localhost:8384 | Localhost |

## Docker Network Dependencies

### Dexus

| Application | Network | Driver |
|---|---|---|
| Authentik | `authentik_default` | Bridge |
| Immich | `immich_default` | Bridge |
| Monitoring | `monitoring_default` | Bridge |
| Obsidian | `obsidian_default` | Bridge |
| Codex | `exam-practice-lab-docker_default` | Bridge |
| Age Match Radar | `age-match-radar_default` | Bridge |
| BuJet | `bujet_default` | Bridge |
| Vikunja | `vikunja_default` | Bridge |
| ITOC Observability | `itoc-observability_default` | Bridge (inactive) |

### Internal Container Dependencies

| Application | Supporting Containers | Shared Network |
|---|---|---|
| Immich | PostgreSQL, Valkey, Machine Learning | `immich_default` |
| Authentik | PostgreSQL, Authentik Worker | `authentik_default` |
| Prometheus | Node Exporter, cAdvisor | `monitoring_default` |
| Grafana | Prometheus | `monitoring_default` |
| Vikunja | Discord Relay | `vikunja_default` |
| BuJet | Frontend, Backend | `bujet_default` |

Prometheus uses Docker's embedded DNS resolver with
a local Docker bridge address configured as its
upstream DNS server.

Internal hostname queries use the BIND9 Tailscale
view, removing the dependency on Dexus's physical
LAN address.

## Migration Considerations

- Preserve physical network connectivity and internet access.
- Preserve internal Docker and localhost communication.
- Migrate inter-host application dependencies from LAN to Tailscale.
- Preserve existing `.dexus` hostname resolution.
- Verify remote storage availability before modifying dependent applications.
- Maintain rollback procedures for network configuration changes.

## Security

Sensitive network addresses, credentials and access rules are maintained separately from this public repository.

---

*Last updated: 18 December 2026*