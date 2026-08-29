# Headscale Profiles (Tailscale)

Headscale runs on `router` (`dendritic/modules/service/headscale.nix`) at `https://vpn.kike.wtf`. The router acts as a **subnet router**, advertising `10.0.10.0/24` (the homelab VLAN) — tailnet clients can reach `gaming` and other homelab hosts through it without those hosts needing their own Tailscale client.

Access policy lives in `dendritic/hosts/homelab/x86_64-linux/router/.headscale/acl.hujson`.

## Concepts

- **Headscale user**: an internal identity (doesn't need to be a real email unless using OIDC). Which tags a device is allowed to register with depend on which user "owns" that tag in `tagOwners`.
- **Tag**: the actual access profile. Two are defined here:
  - `tag:admin` — full access to `10.0.10.0/24`.
  - `tag:gaming` — restricted to `10.0.10.10:3724,8085` (just the WoW server's ports).
- **Pre-auth key**: a one-time credential a device uses to join the tailnet with a given tag. Keep these single-use (never `--reusable`) and set an explicit `--expiration` — the 1-hour default expires faster than you might expect.

> Syntax note: local (non-OIDC) headscale usernames are referenced in the ACL file as `"name@"` (trailing `@`, no domain), not `"name"` — this is required as of headscale 0.29+.

## Creating a user

```bash
headscale users create <name>
headscale users list
```
(note the numeric `ID` from `users list` — later commands need it, not the name)

## Generating a pre-auth key

For a fully-trusted device:
```bash
sudo headscale preauthkeys create --user <ID> --tags tag:admin --expiration 24h
```

For a device that should only reach the WoW server:
```bash
sudo headscale preauthkeys create --user <ID> --tags tag:gaming --expiration 24h
```

**The full key value is only printed once, at creation time** — `headscale preauthkeys list` only shows a masked prefix (`hskey-auth-xxxx-***`). Copy it in full before closing the terminal.

## Using a key on a device

- **NixOS hosts**: the key is stored encrypted with `agenix` at `.tailscale/preauth-key.age` per host, and `services.tailscale.authKeyFile` picks it up automatically at boot. To (re)encrypt it:
  ```bash
  agenix -e dendritic/hosts/.../.tailscale/preauth-key.age
  ```
  then `nixos-rebuild switch`.
- **Any other device** (phone, Windows, macOS…): install the official Tailscale client, point it at the self-hosted server (`--login-server=https://vpn.kike.wtf` via CLI, or the equivalent field in the app), and paste the pre-auth key when prompted.

## Approving the subnet route

Each time the router (re-)advertises the route, it needs approving once (not needed again unless the node is removed and re-registered):

```bash
sudo headscale nodes list-routes
sudo headscale nodes approve-routes --identifier <router-node-ID> --routes 10.0.10.0/24
```

## Checking status

```bash
sudo headscale nodes list
tailscale status
```

## Networking notes

Two things have to line up for traffic from a tailnet client to actually reach a subnet-routed host, beyond the ACL and the approved route:

- **DNS**: if the Headscale server's own hostname falls under a domain that also has broader internal DNS overrides (e.g. a wildcard pointing the whole domain at an internal reverse proxy), make sure there's a more specific override for the Headscale hostname itself — otherwise clients (including the router) may resolve it to the wrong address and time out during authentication.
- **Firewall**: a router with a hand-written nftables/iptables ruleset predating Tailscale won't have a rule permitting forwarded traffic from the `tailscale0` interface into the target VLAN. The default-deny policy will silently drop it even though the route is approved and the ACL allows it — an explicit forward rule for `tailscale0 → <target VLAN interface>` is needed.
