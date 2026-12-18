# Network

## Access model: Tailscale-only

- The server joins a tailnet. SSH and every web UI are reachable only from my other devices on the same tailnet.
- **Zero public exposure:** no port forwarding on the router, no reverse proxy, no DDNS. The web UIs technically bind `0.0.0.0` but nothing routes to them from outside the LAN/tailnet.
- SSH is the raw OpenSSH server on 22, reachable from LAN and Tailscale.

## The MagicDNS quirk

This server's MagicDNS is broken — `tailscale status` shows a health warning because systemd-resolved and NetworkManager are wired together incorrectly. Net effect:

- `http://server:<port>` and `*.ts.net` hostnames **do not resolve** even though the raw tailnet IP works fine.
- Phone clients configured with a hostname keep showing "app down" after every reboot.

So all clients (Tempo, SupoClip UI) are configured with the **raw tailnet IP + port**, and that's the rule for anything new too.

## Ports actually listening

```
22     ssh          LAN + tailscale
3107   supoclip     tailscale (web UI)
8000   supoclip API tailscale
4533   navidrome    tailscale
3001   bookorbit    tailscale
3000   whatsapp bridge  localhost only
9050   onion-tor SOCKS  localhost only (verification)
```

## Inter-container networking

Stacks talk over Docker networks, addressed by container name, not IPs:

- SupoClip's backend/worker reach its Postgres and Redis by compose service names (`postgres`, `redis`) over its own `supoclip-network`.
- BookOrbit runs its own Postgres on its private compose network.
- No cross-stack Docker network joins remain (the old `prowlarr_default` join was removed when Prowlarr was retired).

## What I'd tell a stranger

Don't publish a WebUI to the internet. Tailscale (or WireGuard, or any VPN) plus raw IPs is enough for one user, has no attack surface, and requires no reverse-proxy ceremony.
