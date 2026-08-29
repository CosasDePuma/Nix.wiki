# Cliente de WoW 3.3.5a

Servidor: **AzerothCore** en el host `gaming` (`10.0.10.10`), puertos `3724` (auth) y `8085` (world).

## Descargar el cliente

Un cliente "limpio" de WoW 3.3.5a (build 12340) desde [ChromieCraft](https://chromiecraft.com/en/downloads/) (torrent o directo) sirve perfectamente — solo hay que cambiar el `realmlist.wtf` para apuntar a nuestro servidor en vez del suyo.

## Windows

1. Descarga y extrae el cliente en cualquier carpeta.
2. Edita **todos** los `realmlist.wtf` que encuentres dentro del cliente (normalmente hay uno en la raíz y otro en `Data/enUS/`) y pon:
   ```
   set realmlist 10.0.10.10
   ```
3. Si te conectas desde fuera de la LAN del homelab (por ejemplo con Tailscale), asegúrate de estar conectado al tailnet primero (ver [Perfiles de Headscale](Perfiles-Headscale)) — el servidor solo es alcanzable vía la ruta que anuncia el router.
4. Lanza `Wow.exe`.

## NixOS (wonderland)

El módulo `dendritic/modules/software/wow.nix` (`software-wow`) gestiona el runtime declarativamente:

- **NixOS**: activa `hardware.graphics.enable32Bit` (necesario para que Wine renderice un cliente de 32 bits contra la GPU NVIDIA).
- **Home Manager**: instala `wineWow64Packages.stable` + `winetricks`, genera un launcher `wow-335a` con su propio `WINEPREFIX`, y coloca declarativamente ambos `realmlist.wtf` (raíz y `Data/enUS`) apuntando a `10.0.10.10`.
- Aparece en el launcher de aplicaciones como **World of Warcraft 3.3.5a**.

### Instalación (paso manual, una sola vez)

El cliente en sí (varios GB, con copyright de Blizzard) **no lo gestiona Nix** — hay que extraerlo a mano:

```
~/Games/WoW/ChromieCraft_3.3.5a/Wow.exe
```

Ojo con la ruta exacta: el ZIP de ChromieCraft trae su propia carpeta (`ChromieCraft_3.3.5a`), así que hay que extraerlo *dentro* de `~/Games/WoW/`, no directamente en `~/Games/WoW/`.

Tras extraerlo, aplica el config:
```bash
sudo nixos-rebuild switch --flake .#wonderland
```

Lánzalo con `wow-335a` en terminal o desde el launcher de apps.

### Gotchas ya resueltos (por si reaparecen)

- **Solo se ve una esquina de la pantalla, o crashea**: el monitor de wonderland es ultrawide (3440x1440), resolución que este cliente de 2010 no soporta bien en fullscreen nativo vía Wine. El launcher lo arregla ejecutando el juego dentro de un escritorio virtual de Wine a 1920x1080 (`wine explorer /desktop=WoW,1920x1080 Wow.exe`).
- **El cliente llena el disco / builds de Nix fallan por falta de espacio**: la raíz de wonderland es un tmpfs (impermanence). El cliente ocupa ~2GB; el tmpfs está a 50G con `mode=755` explícito (el `defaults` de tmpfs es `1777`, mundo-escribible, y el sandbox de Nix se niega a compilar bajo una ruta así).
- **No conecta / "no válida" en el login**: comprobar que el `realmlist.wtf` real apunta a `10.0.10.10` (no a `127.0.0.1` ni al de ChromieCraft), y que la ruta de red hasta ahí funciona — ver la nota de `nftables`/Tailscale en [Perfiles de Headscale](Perfiles-Headscale).
