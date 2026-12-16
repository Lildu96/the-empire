# BIND9 DNS Migration

## Implementation Plan

- Retain the existing Tailscale split DNS configuration.
- Update `syncthing.dexus` to resolve to Nasberrypi.
- Replace Prometheus's LAN DNS upstream with a local Docker bridge address.
- Permit DNS queries from authorised Tailscale clients, localhost and required Docker networks.
- Review NetworkManager for hardcoded LAN DNS dependencies.
- Retire the LAN view after successful migration validation, retaining a backup of its configuration.

## Validation

-  BIND9 configuration and zone validation pass.
-  MagicDNS hostnames resolve correctly.
-  Existing `.dexus` hostnames resolve to the intended Tailscale addresses.
-  DNS resolution works from local and remote Tailscale clients.
-  Docker containers resolve internal hostnames correctly.
-  Prometheus targets remain reachable.
-  External domain resolution remains functional.