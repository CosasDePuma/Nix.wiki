# Cuentas de AzerothCore

El servidor corre en `gaming` (`10.0.10.10`) como contenedores Podman (`ac-database`, `ac-db-import`, `ac-client-data-init`, `ac-authserver`, `ac-worldserver`), definidos en `dendritic/modules/service/azerothcore.nix`.

## Conectarse a la consola del worldserver

```bash
ssh -J router.homelab -p 64022 gamer@10.0.10.10
sudo podman attach ac-worldserver
```

Para **salir sin matar el servidor**: `Ctrl+P` seguido de `Ctrl+Q` (detach de podman). **Nunca `Ctrl+C`** — eso mata el proceso del worldserver.

## Crear una cuenta

```
account create <usuario> <contraseña>
```

Ejemplo:
```
AC> account create pumita P@ssword1
AC> Account created: pumita
```

## Dar permisos de GM (Game Master)

```
account set gmlevel <usuario> <nivel> -1
```

- `<nivel>`: `1` (moderador), `2` (GM), `3` (admin/GM completo).
- `-1`: aplica en todos los reinos (solo hay uno, pero es el formato esperado).

Ejemplo:
```
account set gmlevel pumita 3 -1
```

## Otros comandos útiles de cuenta

| Comando | Qué hace |
|---|---|
| `account set password <usuario> <pass> <pass>` | Cambia la contraseña |
| `account delete <usuario>` | Borra la cuenta |
| `account onlinelist` | Lista quién está conectado |
| `server info` | Estado general del servidor |

## Notas de red

El realm en la base de datos (`acore_auth.realmlist`) debe apuntar a `10.0.10.10:8085`, no a `127.0.0.1` (que es el valor por defecto que trae AzerothCore de fábrica). Si algún día se reinstala el stack desde cero, hay que corregirlo:

```sql
UPDATE acore_auth.realmlist
SET address='10.0.10.10', localAddress='10.0.10.10', localSubnetMask='255.255.255.0'
WHERE id=1;
```

Se ejecuta contra el contenedor de la base de datos:
```bash
sudo podman exec ac-database mysql -uroot -ppassword -e "UPDATE acore_auth.realmlist SET address='10.0.10.10', localAddress='10.0.10.10', localSubnetMask='255.255.255.0' WHERE id=1;"
```
