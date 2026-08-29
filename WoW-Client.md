# WoW 3.3.5a Client

Server: **AzerothCore** (the [mod-playerbots](https://github.com/mod-playerbots/azerothcore-wotlk) fork, plus `mod-ale` and `mod-spelldraft`) on host `gaming` (`10.0.10.10`), ports `3724` (auth) and `8085` (world).

## Getting the client

A clean WoW 3.3.5a client (build 12340) from [ChromieCraft](https://chromiecraft.com/en/downloads/) (torrent or direct download) works fine — the only change needed is the `realmlist.wtf` file, pointed at this server instead of theirs.

## Mods

The server runs three mods, built into custom images published by `.github/workflows/azerothcore-kikewtf.yml` (`ghcr.io/cosasdepuma/nix:azerothcore-*`) since upstream's mod-playerbots fork never publishes prebuilt images itself:

- **mod-playerbots** — AI-controlled bot characters. Server-side only, nothing to install on the client.
- **mod-ale** (Eluna) — Lua scripting engine. Server-side only.
- **mod-spelldraft** — needs a client-side patch MPQ and a Lua addon to match what the server expects. The `software-wow` module (below) installs both automatically; nothing to do by hand.

## Windows

1. Download and extract the client anywhere.
2. Edit **every** `realmlist.wtf` file inside the client folder (there are usually two: one in the client root, another under `Data/enUS/`) to:
   ```
   set realmlist 10.0.10.10
   ```
3. If connecting from outside the homelab LAN (e.g. over Tailscale), connect to the tailnet first — see [Headscale Profiles](Headscale-Profiles). The server is only reachable through the route the router advertises.
4. Launch `Wow.exe`.

## NixOS

The `software-wow` module (`dendritic/modules/software/wow.nix`) manages the runtime declaratively:

- **NixOS side**: enables `hardware.graphics.enable32Bit`, required for Wine to render a 32-bit client through the GPU driver.
- **Home Manager side**: installs `wineWow64Packages.stable` and `winetricks`, generates a `wow-335a` launcher with its own dedicated `WINEPREFIX`, declaratively writes both `realmlist.wtf` files (root and `Data/enUS`) pointing at the server, and drops mod-spelldraft's `Data/patch-P.mpq` and `Interface/AddOns/SpellDraft` addon into place (fetched from the mod's own public repo, pinned to a rev in `wow.nix` — bump it together with `MOD_SPELLDRAFT_REF` in the CI workflow if the mod is ever updated).
- Shows up in the application launcher as **World of Warcraft 3.3.5a**.

### One-time manual setup

The client itself (several GB, Blizzard-copyrighted) isn't fetched by Nix — it has to be extracted by hand into:

```
~/Games/WoW/ChromieCraft_3.3.5a/Wow.exe
```

Note the nesting: the ChromieCraft archive contains its own top-level folder, so extract it *into* `~/Games/WoW/`, not directly as `~/Games/WoW/`.

After extracting, apply the config:
```bash
sudo nixos-rebuild switch --flake .#<host>
```

Launch it with `wow-335a` from a terminal or from the application launcher.

## Troubleshooting

**Only a corner of the screen renders, or the game crashes after a while**
Older DirectX 9 games like this one often don't handle ultrawide or otherwise non-standard host resolutions well when run fullscreen through Wine — the client can end up rendering into a small, fixed-size region while the rest of the screen stays blank. Running the game inside a Wine virtual desktop at a standard resolution avoids the problem entirely:
```bash
wine explorer /desktop=WoW,1920x1080 Wow.exe
```
This is already what the NixOS launcher does by default.

**Build errors or disk-space issues on a NixOS host with impermanence**
If the root filesystem is an ephemeral tmpfs (impermanence pattern), remember the client's ~2GB footprint counts against that filesystem's size limit unless its directory is explicitly persisted. A full tmpfs can also break Nix's own build cache in confusing, unrelated-looking ways (SQLite I/O errors, builds failing on seemingly random dependencies) — check `df -h /` first if builds start failing for no obvious reason.

**Login fails, or the client can't reach the realm**
Confirm `realmlist.wtf` actually points at `10.0.10.10` (not `127.0.0.1` or a third-party server), and that there's a working network path from the client to that address and port. See the networking notes in [Headscale Profiles](Headscale-Profiles) if connecting over a VPN/subnet route — both a DNS entry and a firewall rule are needed for that path to work end to end.
