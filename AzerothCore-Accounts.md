# AzerothCore Accounts

The server ("**Isekai of Warcraft**") runs on `gaming` (`10.0.10.10`) as a set of Podman containers (`isekaiofwarcraft-database`, `isekaiofwarcraft-db-import`, `isekaiofwarcraft-client-data-init`, `isekaiofwarcraft-authserver`, `isekaiofwarcraft-worldserver`), defined in `dendritic/modules/service/azerothcore.nix`. The `isekaiofwarcraft-` prefix is a single `prefix` variable in that file — renaming the realm again means bumping it there, not touching every container individually.

## Connecting to the worldserver console

```bash
ssh -J router.homelab -p 64022 gamer@10.0.10.10
sudo podman attach isekaiofwarcraft-worldserver
```

To **detach without stopping the server**: `Ctrl+P` then `Ctrl+Q` (standard podman/docker detach sequence). **Never `Ctrl+C`** — that kills the worldserver process.

## Creating an account

```
account create <username> <password>
```

Example:
```
AC> account create alice hunter2
AC> Account created: alice
```

## Granting GM (Game Master) rights

```
account set gmlevel <username> <level> -1
```

- `<level>`: `1` (moderator), `2` (GM), `3` (full admin/GM).
- `-1`: applies to all realms (there's only one here, but this is the expected syntax).

Example:
```
account set gmlevel alice 3 -1
```

## Other useful account commands

| Command | What it does |
|---|---|
| `account set password <username> <pass> <pass>` | Change a password |
| `account delete <username>` | Delete an account |
| `account onlinelist` | List currently connected players |
| `server info` | General server status |

## Realmlist configuration

This is handled automatically now by the `ac-realmlist-config` systemd service (`dendritic/modules/service/azerothcore.nix`), which waits for the database to be reachable and then runs the `UPDATE acore_auth.realmlist ...` itself on every boot — nothing to do by hand, including on a from-scratch reinstall.

The actual name/address come from that service's `REALM_NAME`/`REALM_ADDRESS` environment, overridden per-host in `dendritic/hosts/homelab/x86_64-linux/gaming/default.nix` — currently `Isekai of Warcraft` / `wow.game.kike.wtf`. Change the realm's name or address by editing those two values there, not the database directly (a manual DB edit gets overwritten on the next boot/switch by this same service).
