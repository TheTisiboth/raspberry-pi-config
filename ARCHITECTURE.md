# Pi5 self-hosted stack — architecture

Overview of everything deployed on the Raspberry Pi 5 (`leopi`, LAN
`192.168.178.13`). Each service is its own repo under
`github.com/TheTisiboth`; locally they sit side by side in `~/projects/pi`.

## Services

| Repo | Service | Prod URL | Notes |
|---|---|---|---|
| `homepage` | Dashboard (gethomepage) | https://dashboard.leojan.fr | Landing page + system metrics |
| `adguard-home` | AdGuard Home | https://adguard.leojan.fr | Network DNS + ad blocking (port 53) |
| `vaultwarden` | Vaultwarden | https://vault.leojan.fr | Bitwarden-compatible password manager |
| `stirling-pdf` | Stirling PDF | https://pdf.leojan.fr | PDF toolbox, built-in login, storage off |
| `WebCV` | Web CV (Next.js front) | https://leojan.fr | Personal CV site |
| `WebCV_backend` | Strapi CMS | https://admin.leojan.fr | CV content backend for WebCV |
| `AdventCalendar` | Advent Calendar (Next.js) | https://calendar.leojan.fr | + Postgres |
| `dot` | Frisbee Bot | https://dot.leojan.fr | Telegram bot + its admin panel; + Ollama |
| `isponsorblocktv` | iSponsorBlockTV | _(no web UI)_ | Skips YouTube sponsors/ads on the Google TV via the Lounge API |
| `raspberry-pi-config` | Host config (this repo) | — | DuckDNS, DNS split-horizon, NetworkManager |

## Deployment

- **Dokploy** builds and runs every service on the Pi from its repo's `docker-compose.yml`
  (+ `docker-compose.prod.yml`). Only public services join the external `dokploy-network`;
  databases, Redis and model servers stay on each project's private network. Dockerfile,
  compose and image-pinning conventions: [`DOCKER.md`](DOCKER.md).
- **Traefik** (inside Dokploy) terminates TLS and routes `*.leojan.fr` subdomains to
  containers. `APP_PORT` in each `.env` sets the external port; containers keep a
  fixed internal port.
- **DNS**: `leojan.fr` is managed at Squarespace; `dokploy.home.leojan.fr` → DuckDNS
  (`leojan.duckdns.org`, updated by the Fritzbox router). The Pi resolves its own
  subdomains via AdGuard DNS rewrites → `192.168.178.13` to avoid hairpin-NAT. See
  `README.md`.
- **Monitoring**: Netdata (`:19999`) + Glances (`:61208`) run alongside homepage;
  Uptime Kuma (`status.leojan.fr`) probes each service (badges embedded in repo READMEs).

## Conventions

- Every repo pins its external port through `APP_PORT` (see each `.env.example`).
- Secrets live only in each service's `.env` on the Pi — never committed.
- A new service repo must be registered in `homepage/config/services.yaml` and in the
  table above (ADR-002).
- Docker setup follows [`DOCKER.md`](DOCKER.md) (ADR-003).

## Decisions

Architecture decision records live in [`ADR.md`](ADR.md):

- ADR-001: homepage dashboard uses a curated service list
- ADR-002: every new Pi service must be registered in homepage
- ADR-003: shared Docker conventions, optimized for cold builds on the Pi
