## Relic

**Role:** Portable administration and development client

### System Information

| Property | Details |
|---|---|
| Hostname | `relic` |
| Manufacturer | Dell |
| Model | Latitude 7490 |
| Operating System | Fedora Linux 45 (Workstation Edition) |
| Architecture | x86-64 |
| Processor | Intel Core i7-8650U |
| Memory | 16 GB |
| Storage | 512 GB NVMe SSD |

### Responsibilities

Relic is a portable Linux workstation primarily used for administering and maintaining the Empire.

Its responsibilities include:

- Remote server administration via SSH
- Secure remote access using Tailscale
- Linux troubleshooting and maintenance
- Development and testing of personal applications
- Local virtualisation using GNOME Boxes
- Infrastructure documentation using VS Code and Git

### Notes

Relic is a client device rather than an infrastructure server. It does not provide essential services to other devices in the Empire.

 
## Altar

**Role:** Primary desktop workstation

### System Information

| Property | Details |
|---|---|
| Hostname | `altar` |
| Manufacturer | Custom-built desktop |
| Motherboard | ASUS PRIME B450-PLUS |
| Operating System | Fedora Linux 45 (KDE Plasma Desktop Edition) |
| Architecture | x86-64 |
| Processor | AMD Ryzen 7 3800X |
| CPU Cores | 8 |
| CPU Threads | 16 |
| Memory | Approximately 32 GB (31 GiB usable) |
| Swap | 8 GiB (zram) |
| GPU | NVIDIA GeForce RTX 3060 Ti LHR |
| Virtualisation | AMD-V |

### Storage

| Device | Specification |
|---|---|
| NVMe SSD | 1 TB Western Digital PC SN730 |
| SATA SSD | 250 GB Samsung 860 EVO |
| SATA HDD | 1 TB Western Digital WD10EZEX |

### Responsibilities

Altar is the primary desktop workstation used for everyday computing,
development and administration of the Empire.

Its responsibilities include:

- Remote server administration via SSH
- Secure remote access using Tailscale
- Access to Nasberrypi shared storage
- Development and testing of personal applications
- Local virtualisation
- Infrastructure documentation using Git
- Gaming and creative workloads

### Notes

Altar is a client device rather than an infrastructure server.
Hardware and operating system specifications were collected directly
from the host on 13 December 2026.
