# Rollback Plan

## Rollback Conditions

- Loss of administrative access.
- Persistent DNS resolution failures.
- Unavailable NAS storage.
- Critical application outages.

## Recovery Access

Use physical console access if Tailscale and SSH
become unavailable. Encrypted backups are available
locally on both servers, with verified independent
copies on Altar.

## Configuration Recovery

| Component | Recovery Action |
|---|---|
| BIND9 | Restore `/etc/bind`, validate configuration and reload BIND9 |
| NFS | Restore `/etc/fstab` and `/etc/exports`, then re-establish mounts |
| Monitoring | Restore the previous Compose and Prometheus configuration |
| Firewall | Reverse the migration-specific rules and reload the firewall |
| Tailscale | Restore the previous access policy through the admin console |
| NetworkManager | Restore relevant network settings and verify connectivity |

Restore only affected configuration files. Adjust any
restored LAN addresses to match the new physical network.

## Recovery Validation

- Confirm administrative access.
- Verify DNS resolution and NAS availability.
- Verify hosted application and monitoring functionality.