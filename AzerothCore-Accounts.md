# AzerothCore Accounts

The server runs on `gaming` (`10.0.10.10`) as a set of Podman containers (`ac-database`, `ac-db-import`, `ac-client-data-init`, `ac-authserver`, `ac-worldserver`), defined in `dendritic/modules/service/azerothcore.nix`.

## Connecting to the worldserver console

```bash
ssh -J router.homelab -p 64022 gamer@10.0.10.10
sudo podman attach ac-worldserver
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

The realm entry in the database (`acore_auth.realmlist`) needs to point at the server's actual address (`10.0.10.10:8085` here), not the `127.0.0.1` default AzerothCore ships with. If the stack is ever reinstalled from scratch, this needs fixing again:

```sql
UPDATE acore_auth.realmlist
SET address='10.0.10.10', localAddress='10.0.10.10', localSubnetMask='255.255.255.0'
WHERE id=1;
```

Run against the database container:
```bash
sudo podman exec ac-database mysql -uroot -ppassword -e "UPDATE acore_auth.realmlist SET address='10.0.10.10', localAddress='10.0.10.10', localSubnetMask='255.255.255.0' WHERE id=1;"
```
