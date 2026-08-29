# Homelab Wiki

Documentación operativa del homelab (`dev/dendritic`): router, servidor de WoW y VPN.

## Páginas

- [Cliente de WoW](Cliente-WoW) — instalación en Windows y en NixOS (wonderland)
- [Cuentas de AzerothCore](Cuentas-AzerothCore) — crear usuarios, dar GM, gestión básica
- [Perfiles de Headscale](Perfiles-Headscale) — usuarios, tags, pre-auth keys, rutas

## Resumen de la infraestructura

| Host | Rol | IP |
|---|---|---|
| `router` | Router/firewall, WireGuard, Headscale (subnet router), ddclient, dnsmasq | `192.168.1.254` (WAN), `10.0.10.254` (LAN) |
| `gaming` | Servidor de WoW 3.3.5a (AzerothCore sobre Podman) | `10.0.10.10` |
| `wonderland` | Escritorio gaming, cliente de WoW vía Wine, nodo Tailscale (admin) | `100.64.0.2` (tailnet) |

Todo el config vive en el repo `Nix` (patrón dendritic), rama de integración `dev/dendritic`.
