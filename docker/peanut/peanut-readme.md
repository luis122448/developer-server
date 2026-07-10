# PeaNUT — Web dashboard for the household UPSs

Lightweight web UI that renders the health and telemetry of NUT-managed UPSs (Battery, Input,
Output, Device, Driver, UPS status) grouped and styled in the browser. Read-only viewer on top
of existing NUT servers; installs nothing on the UPS side.

- Image: `brandawg93/peanut:latest` from Docker Hub (multi-arch: `amd64` + `arm64`).
- Configuration: `config/settings.yml` mounted at `/config` inside the container.
- Local URL: `http://<this-host>:8006`. Public URL (through the cluster ingress): `https://ups.bbg.pe`.

## Servers it monitors

Two NUT servers on this LAN:

| Server | Host | UPS | Where it is configured |
|--------|------|-----|------------------------|
| APC SRV1KRI-E (On-Line) | `192.168.100.111` (raspberry-011) | `apc` | `/srv/kubernetes-server/cluster/power/nut/` |
| Forza FX1500 (line-interactive) | `192.168.100.162` (dev-002) | `forza` | `/srv/kubernetes-server/cluster/power/dev/` |

Both servers expose a dedicated read-only user `[peanut]` (never the `upsmon` credentials).
Passwords MUST be alphanumeric — NUT treats `#` as a comment.

## Install

```bash
cd /srv/developer-server/docker/peanut
cp config/settings.yml.example config/settings.yml
nano config/settings.yml           # fill in the two PASSWORD entries
docker compose up -d
```

Open `http://<this-host>:8006` on the LAN, or `https://ups.bbg.pe` from anywhere
(behind oauth2-proxy).

## Manage

```bash
docker compose ps
docker compose logs -f peanut
docker compose pull && docker compose up -d       # update
docker compose down                                # stop and remove
```

## Notes

- `config/settings.yml` is git-ignored; only `config/settings.yml.example` is committed.
- Bridge networking with port `8006` published. Change the left side of the `ports:` mapping
  in `docker-compose.yml` if the port collides with another container on this host.
- If a UPS is unreachable, the card in the PeaNUT UI will show as offline. The Forza lives on
  a workstation (`dev-002`); expect the card to be offline when the workstation is off.
