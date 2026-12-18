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

## Implementation — 18 December 2026

- Retained Tailscale split DNS and MagicDNS.
- Updated `syncthing.dexus` IPv4 and IPv6 records to resolve to Nasberrypi.
- Configured Docker and localhost clients to use the Tailscale DNS view.
- Migrated Prometheus to a local Docker bridge DNS upstream.
- Restricted BIND9 queries and recursion to permitted networks.
- Removed hardcoded LAN DNS dependencies from both servers.
- Configured Cloudflare as the external system DNS provider on both servers.
- Retained the existing LAN DNS view until cutover.

## Validation

| Test | Result |
|---|---|
| BIND9 configuration validation | PASS |
| DNS zone validation | PASS |
| Internal IPv4 resolution | PASS |
| Internal IPv6 resolution | PASS |
| External domain resolution | PASS |
| Docker DNS resolution | PASS |
| Prometheus monitoring targets | 5/5 UP |
| Application HTTP connectivity | 8/8 PASS |

## Outstanding Items

- Retire the LAN DNS view following successful cutover.
- Address existing internal HTTPS certificate trust issues separately.
- Relic validation deferred as the device is not currently required.