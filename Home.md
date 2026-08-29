# Homelab Wiki

Operational documentation for this homelab (`dev/dendritic` branch): router, WoW server, and VPN.

## Pages

- [WoW Client](WoW-Client) — installing the client on Windows and on NixOS
- [AzerothCore Accounts](AzerothCore-Accounts) — creating accounts, granting GM, basic management
- [Headscale Profiles](Headscale-Profiles) — users, tags, pre-auth keys, routes

## Infrastructure overview

| Host | Role | Address |
|---|---|---|
| `router` | Router/firewall, WireGuard, Headscale (subnet router), dynamic DNS, DHCP/DNS | `192.168.1.254` (WAN), `10.0.10.254` (LAN) |
| `gaming` | WoW 3.3.5a server (AzerothCore on Podman) | `10.0.10.10` |
| `wonderland` | Gaming desktop, WoW client via Wine, Tailscale node | tailnet |

All configuration lives in this repo (dendritic pattern), integration branch `dev/dendritic`.
