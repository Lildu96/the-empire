# Proposed Network Architecture

## Design Decisions

- Restrict inter-host communication and hosted service access to Tailscale.
- Preserve existing `.dexus` hostnames.
- Retain localhost and Docker bridge communication.
- Retain physical LAN connectivity for DHCP and internet access.
- Use physical console access for emergency recovery.

## Implementation Constraint

Enforce access restrictions only after both servers have
been relocated and Tailscale connectivity is verified.

## Required Network Changes

| Connection | Pre-migration | Proposed | Status |
|---|---|---|---|
| Dexus → Nasberrypi NFS | LAN | Tailscale | Complete |
| Prometheus → Nasberrypi metrics | LAN | Tailscale | Complete |
| Prometheus → BIND9 | LAN address | Local Docker bridge | Complete |
| NAS NFS client authorisation | Dexus LAN IP | Dexus Tailscale IP | Complete |

Existing Tailscale connections, including SMB, SFTP
backups and SSH, will be retained.

## DNS Architecture

- Retain BIND9 as the DNS server for `.dexus`.
- Use Tailscale addresses for internal service records.
- Retain MagicDNS for infrastructure hostnames.
- Ensure Docker clients receive Tailscale DNS records.
- Retain the existing LAN DNS view until migration validation is complete.
- Preserve Cloudflare upstream resolution for external domains.
- Update the `syncthing.dexus` Tailscale DNS record to
  resolve directly to Nasberrypi, where its reverse proxy
  is hosted.

  ## Proposed Topology

```mermaid
flowchart TD
    Clients[Altar and authorised clients]
    TS[Tailscale]
    LAN[Physical LAN]
    Internet[Internet]

    subgraph Dexus
        DNS[BIND9]
        Caddy[Caddy]
        SSH1[SSH]
        Docker[Docker Applications]
        Prom[Prometheus]
        Restic[Restic]
        Mount[NFS Mount]
    end

    subgraph Nasberrypi
        NCaddy[Caddy]
        SSH2[SSH / SFTP]
        SMB[Samba]
        NFS[NFS]
        ST[Syncthing]
        NE[Node Exporter]
        Storage[Local Storage]
    end

    Internet --- LAN
    LAN -.->|Network underlay| TS
    Clients --- TS

    TS -->|Web| Caddy
    TS -->|Web| NCaddy
    TS -->|DNS| DNS
    TS -->|Administration| SSH1
    TS -->|Administration| SSH2
    TS -->|SMB| SMB
    TS -->|File sync| ST
    TS -->|LiveSync| Docker

    Caddy -->|Localhost| Docker
    Docker -->|Immich bind mount| Mount
    Prom -->|Local Docker bridge| DNS
    NCaddy -->|Localhost| ST

    Mount -->|NFS over Tailscale| NFS
    Prom -->|Metrics over Tailscale| NE
    Prom -->|Metrics over Tailscale| ST
    Restic -->|SFTP over Tailscale| SSH2

    SSH2 --> Storage
    NFS --> Storage
    SMB --> Storage
    ST --> Storage
```