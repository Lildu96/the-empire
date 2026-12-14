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
    Internet --- TS

    Altar --> TS
    TS -->|HTTP / HTTPS| Caddy
    TS -->|DNS| DNS
    TS -->|SMB| SMB

    Caddy --> Docker
    Docker -->|NFS over LAN| NFS
    Prom -->|DNS over LAN| DNS
    Prom -->|Metrics over LAN| NE
    Prom -->|Metrics over LAN| ST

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