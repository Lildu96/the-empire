```mermaid
flowchart TD
    Internet[Internet]
    TS[Tailscale]
    LAN[Physical LAN]
    Altar[Altar]

    subgraph Dexus
        DNS[BIND9]
        Caddy[Caddy]
        Docker[Docker Applications]
        Prom[Prometheus]
        Restic[Restic]
    end

    subgraph Nasberrypi
        NCaddy[Caddy]
        SMB[Samba]
        NFS[NFS]
        ST[Syncthing]
        NE[Node Exporter]
        Storage[Local Storage]
        Watch[Backup Watch]
    end

    Internet --- LAN
    LAN -.->|Network underlay| TS

    Altar --> TS
    TS -->|HTTP / HTTPS| Caddy
    TS -->|DNS| DNS
    TS -->|SMB| SMB
    TS -->|HTTP| NCaddy

    Caddy --> Docker
    Docker -->|NFS over Tailscale| NFS
    Prom -->|Local Docker bridge DNS| DNS
    Prom -->|Metrics over Tailscale| NE
    Prom -->|Metrics over Tailscale| ST

    LAN -->|HTTP| NCaddy
    NCaddy --> ST

    Restic -->|SFTP over Tailscale| Storage
    NFS --- Storage
    SMB --- Storage
    ST --- Storage
    Storage --> Watch
    Watch -->|Webhook| Discord
    DNS -->|Upstream DNS| Cloudflare
```