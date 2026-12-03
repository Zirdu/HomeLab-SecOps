# Containers

Container definitions for the workloads hosted on HomeLab-SecOps.

All services run as rootless Podman containers managed by systemd. See
[`podman/`](podman/README.md) for details.

| Service | Role |
|---------|------|
| Traefik | Reverse proxy and TLS termination (single public entry point) |
| Prometheus | Metrics collection |
| Grafana | Dashboards and alerting |
| Loki | Centralized log aggregation |
| Promtail | Log shipping to Loki |
| Application services | Self-hosted applications |

Operating procedures: [Operations runbook](../docs/operations.md).

Related documentation: [Architecture](../docs/architecture.md),
[Observability](../docs/observability.md).
