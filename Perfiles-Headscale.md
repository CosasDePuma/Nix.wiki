# Perfiles de Headscale (Tailscale)

Headscale corre en el `router` (`dendritic/modules/service/headscale.nix`), en `https://vpn.kike.wtf` (mismo dominio que WireGuard, puerto distinto — `443`). El router actúa como **subnet router**: anuncia `10.0.10.0/24` (la VLAN del homelab), así que los clientes del tailnet llegan a `gaming`, `services`, etc. sin que esas máquinas necesiten el cliente Tailscale instalado.

La política de acceso vive en `dendritic/hosts/homelab/x86_64-linux/router/.headscale/acl.hujson`.

## Conceptos

- **Usuario de Headscale**: una identidad interna (no necesita ser un email real si no usas OIDC). Los tags que puede usar un dispositivo al registrarse dependen de qué usuario "posee" ese tag en `tagOwners`.
- **Tag**: el "perfil" real. Actualmente hay dos:
  - `tag:admin` — acceso completo a `10.0.10.0/24`.
  - `tag:gaming` — solo puede llegar a `10.0.10.10:3724,8085` (los puertos del WoW).
- **Pre-auth key**: la clave que un dispositivo usa una sola vez para unirse al tailnet con un tag concreto. Son de un solo uso (nunca `--reusable`) y expiran (usa `--expiration` explícito, el valor por defecto es de 1 hora y se pasa rápido).

> Nota sobre la sintaxis de usuarios locales (sin OIDC) en el ACL: se referencian como `"nombre@"` (con `@` final y sin dominio), no `"nombre"` a secas — headscale 0.29+ lo exige así.

## Crear un usuario

```bash
headscale users create <nombre>
headscale users list
```
(apunta el `ID` numérico que sale en `users list`, lo pide la siguiente orden)

## Generar una pre-auth key

Para tu propio dispositivo (acceso completo):
```bash
sudo headscale preauthkeys create --user <ID> --tags tag:admin --expiration 24h
```

Para un amigo que solo va a jugar al WoW:
```bash
sudo headscale preauthkeys create --user <ID> --tags tag:gaming --expiration 24h
```

**El valor completo de la key solo se imprime en el momento del `create`** — `headscale preauthkeys list` solo muestra un prefijo enmascarado (`hskey-auth-xxxx-***`). Cópialo entero antes de cerrar la terminal.

## Usarla en un dispositivo

- **NixOS** (como `router`/`wonderland`): la key se guarda cifrada con `agenix` en `.tailscale/preauth-key.age` de cada host, y `services.tailscale.authKeyFile` la usa automáticamente en el arranque. Para (re)cifrarla:
  ```bash
  agenix -e dendritic/hosts/.../.tailscale/preauth-key.age
  ```
  y luego `nixos-rebuild switch`.
- **Cualquier otro dispositivo** (móvil, Windows, macOS...): instala el cliente oficial de Tailscale y, al iniciar sesión, indícale el servidor propio (`--login-server=https://vpn.kike.wtf` por CLI, o el equivalente en la app) y pega la pre-auth key cuando la pida.

## Aprobar la ruta del subnet router

Cada vez que el router (re)anuncia la ruta, hay que aprobarla a mano (una vez, no hace falta repetirlo salvo que se borre el nodo):

```bash
sudo headscale nodes list-routes
sudo headscale nodes approve-routes --identifier <ID-del-nodo-router> --routes 10.0.10.0/24
```

## Comprobar el estado

```bash
sudo headscale nodes list
tailscale status
```

## Nota sobre DNS

`vpn.kike.wtf` tiene una entrada específica en el `dnsmasq` del router (`/vpn.kike.wtf/10.0.10.254`) que gana por especificidad sobre el comodín `/kike.wtf/10.0.10.1` heredado de la vieja arquitectura de proxy interno. Sin esa entrada, tanto el propio router como cualquier cliente de la LAN resolverían mal el hostname de Headscale y el `tailscaled-autoconnect` fallaría por timeout.

Además, el `nftables` del router tiene que permitir explícitamente el tráfico `tailscale0 → vl10.homelab` (regla en `.nftables/tables.nft`, sección "Tailscale") — sin ella, el forward chain (política `drop` por defecto) descarta en silencio el tráfico que llega por el túnel, aunque la ruta esté aprobada y el ACL lo permita.
