```mermaid
flowchart TD
    Internet[Internet]
    LAN[Physical LAN]
    TS[Tailscale]
    Altar[Altar]
    Relic[Relic]
    Pixel[Pixel 11 Pro]

    subgraph Dexus
        DFW[Empire Firewall]
        DNS[BIND9]
        Caddy[Caddy]
        Docker[Docker Applications]
        Prom[Prometheus]
        Restic[Restic]
    end

    subgraph Nasberrypi
        NFW[Empire Firewall]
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
    Relic --> TS
    Pixel --> TS

    TS --> DFW
    TS --> NFW

    DFW -->|DNS| DNS
    DFW -->|HTTP / HTTPS| Caddy
    DFW --> Docker

    NFW -->|SMB| SMB
    NFW -->|HTTP| NCaddy
    NFW --> NFS
    NFW --> ST
    NFW --> NE

    Caddy --> Docker
    Docker -->|NFS over Tailscale| NFS
    Prom -->|Local Docker bridge DNS| DNS
    Prom -->|Metrics over Tailscale| NE
    Prom -->|Metrics over Tailscale| ST

    NCaddy --> ST

    Restic -->|SFTP over Tailscale| Storage
    NFS --- Storage
    SMB --- Storage
    ST --- Storage
    Storage --> Watch
    Watch -->|Webhook| Discord
    DNS -->|Upstream DNS| Cloudflare
```