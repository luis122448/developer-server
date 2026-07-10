# PeaNUT — Web dashboard for the APC UPS

Lightweight web UI that renders the health and telemetry of a NUT-managed UPS (Battery, Input,
Output, Device, Driver, UPS status) grouped and styled in the browser. Read-only viewer on top
of an existing NUT server; installs nothing on the UPS side.

- Image: `brandawg93/peanut:latest` from Docker Hub (multi-arch: `amd64` + `arm64`).
- Backend: consumes a NUT server (`upsd`) over TCP.

## Where it points

Backend NUT server lives in the `kubernetes-server` repo (Raspberry Pi
`raspberry-011` = `192.168.100.111`, driver `apcsmart` on the APC SRV1KRI-E). See
`/srv/kubernetes-server/cluster/power/nut/nut-readme.md`. This container is only the frontend.

## Prerequisite on the NUT server (one-time)

Create a read-only user for PeaNUT in `/etc/nut/upsd.users` on the Pi. Do NOT reuse the
`upsmon` password (that account can trigger cluster FSD; a dashboard has no business holding
it). Password MUST be alphanumeric (NUT treats `#` as a comment).

```bash
sudo nano /etc/nut/upsd.users
```
Append:
```ini
[peanut]
    password = YOUR-READONLY-PASSWORD
    actions = SET
    instcmds = NONE
```
Reload upsd:
```bash
sudo systemctl reload nut-server
```
Also make sure `upsd` listens on the LAN IP (not just localhost) so this container can reach
it — the Pi's `/etc/nut/upsd.conf` should contain `LISTEN 192.168.100.111 3493`.

## Install (on this Docker host)

```bash
cd /srv/developer-server/docker/peanut
cp .env.example .env
nano .env                        # set NUT_HOST, NUT_USER, NUT_PASSWORD
docker compose up -d
```

Open `http://<this-host-ip>:8080` on the LAN.

## Manage

```bash
docker compose ps
docker compose logs -f peanut
docker compose pull && docker compose up -d       # update
docker compose down                                # stop and remove
```

## Notes

- Bridge networking (not `--network host`): the container reaches the NUT server over the LAN
  by IP, which is the standard multi-host pattern in this repo.
- `.env` is git-ignored (see repo root `.gitignore`); `.env.example` is the committed template.
- If the port `8080` collides with another container on this host, change the left side of the
  `ports:` mapping in `docker-compose.yml` (e.g. `"8090:8080"`).
