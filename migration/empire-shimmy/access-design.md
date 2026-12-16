# Tailscale Access Design

## Planned Permissions

| Role | Access |
|---|---|
| Tailnet Owner | Full tailnet access |
| Tailnet Admin | Full tailnet access |
| Shared guests | Explicitly authorised game server ports only |

- Replace the default allow-all grant.
- Retain existing server ownership.
- Enable guest access only when required.

## Host Firewall

- Restrict inbound application and administration traffic to Tailscale.
- Preserve localhost, Docker bridge and physical network connectivity.
- Review Docker published ports to prevent unintended LAN access.

## Implementation

- Validate administrator access before enforcing restrictions.
- Verify that guests cannot access unrelated services.
- Maintain individual identities and policy configuration privately.