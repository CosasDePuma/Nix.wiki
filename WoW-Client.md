# WoW 3.3.5a Client

Server: **AzerothCore** (the [mod-playerbots](https://github.com/mod-playerbots/azerothcore-wotlk) fork, plus `mod-ale`, `mod-spelldraft`, `mod-hardcore`, `mod-ah-bot-plus` and `mod-dungeon-clear`) on host `gaming` (`10.0.10.10`), ports `3724` (auth) and `8085` (world).

**⚠️ Hardcore is on, levels 1–79**: death is permanent anywhere in that range. It turns off again at level 80 (max level). Know this before you create a character.

Rates: **5x XP** (kill/quest/explore), **2x item drops** (every quality tier).

## Getting the client

A clean WoW 3.3.5a client (build 12340) from [ChromieCraft](https://chromiecraft.com/en/downloads/) (torrent or direct download) works fine — the only change needed is the `realmlist.wtf` file, pointed at this server instead of theirs.

## Mods

The server runs six mods, built into custom images published by `.github/workflows/azerothcore-kikewtf.yml` (`ghcr.io/cosasdepuma/nix:azerothcore-*`) since upstream's mod-playerbots fork never publishes prebuilt images itself:

- **mod-playerbots** — AI-controlled bot characters. Server-side only, nothing to install on the client.
- **mod-ale** (Eluna) — Lua scripting engine other mods (mod-spelldraft) build on. Server-side only.
- **mod-spelldraft** — every level-up offers a choice of 3 random class abilities instead of the normal fixed spell list. Needs a client-side patch MPQ and a Lua addon — see below, this is the one mod that isn't purely server-side.
- **mod-hardcore** — permadeath, levels 1–79 (see warning above). Server-side only.
- **mod-ah-bot-plus** — keeps the auction house populated. Server-side only; currently **not yet activated** (needs a real, non-bot character's GUID wired in first).
- **mod-dungeon-clear** — lets playerbots auto-clear dungeons. Server-side only.

Everything except mod-spelldraft needs nothing on the client — you only ever have to think about the client side for that one mod.

## Windows

1. Download and extract the client anywhere.
2. Edit **every** `realmlist.wtf` file inside the client folder (there are usually two: one in the client root, another under `Data/enUS/`) to:
   ```
   set realmlist 10.0.10.10
   ```
3. **Install mod-spelldraft's client files** — [download the mod's repo as a ZIP](https://github.com/bdodroid/mod-spelldraft/archive/refs/heads/main.zip) and copy, from inside the extracted `mod-spelldraft-main/wow-client/` folder:
   - `Data/patch-P.mpq` → your client's `Data/patch-P.mpq`
   - `Interface/AddOns/SpellDraft/` (the whole folder) → your client's `Interface/AddOns/SpellDraft/`

   Only install **one** SpellDraft patch archive — a duplicate silently corrupts the client's memory and crashes it with `ERROR #132` on every exit.
4. If connecting from outside the homelab LAN (e.g. over Tailscale), connect to the tailnet first — see [Headscale Profiles](Headscale-Profiles). The server is only reachable through the route the router advertises.
5. Launch `Wow.exe`. **Custom `.mpq` patches only load at client startup** — if you add or update `patch-P.mpq` while the client is already running, fully close it and relaunch; `/reload` isn't enough.
6. At the character select screen, click **AddOns** (bottom left) and confirm **SpellDraft** is checked/enabled.

## NixOS

The `software-wow` module (`dendritic/modules/software/wow.nix`) manages the runtime declaratively:

- **NixOS side**: enables `hardware.graphics.enable32Bit`, required for Wine to render a 32-bit client through the GPU driver.
- **Home Manager side**: installs `wineWow64Packages.stable` and `winetricks`, generates a `wow-335a` launcher with its own dedicated `WINEPREFIX`, declaratively writes both `realmlist.wtf` files (root and `Data/enUS`) pointing at the server, and drops mod-spelldraft's `Data/patch-P.mpq` and `Interface/AddOns/SpellDraft` addon into place (fetched from the mod's own public repo, pinned to a rev in `wow.nix` — bump it together with `MOD_SPELLDRAFT_REF` in the CI workflow if the mod is ever updated).
- Shows up in the application launcher as **World of Warcraft 3.3.5a**.

The SpellDraft addon still needs to be enabled once at the character select screen (**AddOns** button, bottom left) — Nix places the files, it doesn't touch your account's addon-enabled list.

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

**Leveling up doesn't show the SpellDraft spell-choice popup**
Check, in this order:
1. The client has `Data/patch-P.mpq` and `Interface/AddOns/SpellDraft/` present (NixOS: automatic; Windows: see the manual step above).
2. The client was **fully closed and relaunched** after those files were added — `.mpq` patches only load at startup, never on `/reload`.
3. **SpellDraft** is checked in the AddOns list at character select.

If all three check out and it's still not firing, it's a server-side issue, not a client one — the addon writes real state to `WTF/Account/<ACCOUNT>/SavedVariables/SpellDraft.lua` once it has loaded even once, which is a fast way to confirm the client side is fine and rule it out.
