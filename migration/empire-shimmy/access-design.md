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

## Implementation — 18 December 2026

- Replaced the default unrestricted grant with role-based access.
- Retained full access for the Owner and Admin.
- Retained existing device ownership and SSH policy.
- Restricted shared guests through implicit denial.
- Future game server access will require explicit port grants.

### Validation

- Dexus to Nasberrypi connectivity: PASS.
- Nasberrypi to Dexus connectivity: PASS.
- DNS resolution over Tailscale: PASS.
- Owner client connectivity: PASS.
- Admin access policy test: PASS.
- Guest denial policy tests: PASS.

Live connection testing from Admin and guest devices
remains outstanding.

### Scope

Host firewall enforcement and migration of existing LAN
dependencies will be handled separately during cutover.

The full policy and recipient identities are maintained privately.