# Podman Quadlets

Services are defined as [Podman Quadlets](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html),
which allow systemd to manage containers for automatic start and recovery
across reboots.

> Status: Quadlet files are placeholders pending publication.

## Files

| File | Service |
|------|---------|
| `quadlets/prometheus.container` | Prometheus |
| `quadlets/grafana.container` | Grafana |
| `quadlets/loki.container` | Loki |
| `quadlets/promtail.container` | Promtail |
| `quadlets/app.container` | Published application service |
| `quadlets/traefik.container` | Traefik |

## Principles

- Rootless execution under an unprivileged user with lingering enabled
- Explicit startup ordering (the reverse proxy starts before routed services)
- Least privilege and isolated container networking (internal network shared
  only between the reverse proxy and published services)
- No ports, credentials or host paths published in this repository

See the [Operations runbook](../../docs/operations.md) for create/modify/restart
procedures.
