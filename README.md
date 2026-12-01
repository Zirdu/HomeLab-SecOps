# Raspberry-Pi-Server
Security-focused DevOps homelab on a Raspberry Pi 5 with automation, observability and defensive controls

Raspberry-Pi-Server is a security-focused DevOps and Platform Engineering project
running on a Raspberry Pi 5 (ARM64) with Raspberry Pi OS based on Debian 13
(Trixie), designed as an edge / small-scale production-like environment.

The project emphasizes automation, observability, and defensive security
principles, following a blue team mindset and avoiding unnecessary exposure of
operational details.

---

## Table of contents

- [Design goals](#design-goals)
- [High-level architecture](#high-level-architecture)
- [Security posture](#security-posture)
- [Observability & monitoring](#observability--monitoring)
- [Repository structure](#repository-structure)
- [Documentation](#documentation)
- [Current state](#current-state)
- [Roadmap](#roadmap)
- [Notes on information disclosure](#notes-on-information-disclosure)

---

## Design goals

- Production-grade security by design
- Minimal and controlled network exposure
- Rootless and least-privilege service execution
- Infrastructure automation and repeatability
- Centralized observability and actionable alerting
- Persistence and reliability across system reboots

---

## High-level architecture

The system is built on a hardened Debian-based system and operates as an
edge-oriented server hosting containerized workloads using rootless Podman
integrated with systemd through Quadlets.

Administrative access is only possible through secure channels (WireGuard VPN,
key-based SSH). A single application is intentionally published over HTTPS
through a rootless reverse proxy; all other services stay private. Everything is
monitored and logged centrally.

```mermaid
flowchart LR
    admin([Administrator]) -->|WireGuard VPN / SSH keys| fw
    user([Media user]) -->|HTTPS| router[Router NAT]
    router --> fw

    subgraph host[Raspberry Pi 5 · Debian 13]
        fw[UFW firewall + Fail2Ban]
        subgraph podman[Rootless Podman + systemd Quadlets]
            traefik[Traefik reverse proxy]
            jelly[Jellyfin]
            prom[Prometheus]
            loki[Loki]
            promtail[Promtail]
            grafana[Grafana]
        end
        scripts[Security & maintenance scripts]
    end

    fw --> traefik
    traefik -->|internal network| jelly
    promtail -->|logs| loki
    prom -->|metrics| grafana
    loki -->|logs| grafana
    scripts -->|alerts| telegram([Telegram bots])
    grafana -->|alerts| telegram
```

See [docs/architecture.md](docs/architecture.md) for details.

> Sensitive configuration details are intentionally excluded.

---

## Security posture

Security is treated as a first-class concern:

- Host-based firewall with explicit allow policies (deny incoming by default)
- Intrusion prevention using log-driven banning mechanisms
- Hardened SSH access using key-based authentication only
- Antivirus, malware and rootkit scanning (ClamAV, maldet, rkhunter, chkrootkit)
- Rootless container execution to reduce blast radius
- Single public entry point through a TLS-terminating reverse proxy
- Principle of least privilege applied at system and service level
- Continuous analysis of authentication and access logs

This repository documents security principles and workflows without disclosing
implementation details that could increase attack surface.

---

## Observability & monitoring

Raspberry-Pi-Server includes a centralized observability stack designed for both
operational insight and security monitoring:

- Centralized log aggregation
- Metrics collection for system and services
- Security-oriented dashboards
- Alerting mechanisms designed to reduce noise and highlight anomalies

Provisioning and configuration management are designed to be treated as code.

---

## Repository structure

```text
.
├── containers/          # Container definitions
│   └── podman/quadlets/ # Rootless Podman Quadlets (systemd-managed)
├── docs/                # Architecture, security and monitoring documentation
└── scripts/             # Automation scripts
    ├── lib/             # Shared functions (logging, alerts, helpers)
    ├── maintenance/     # Health, updates and backup checks
    ├── observability/   # Metrics and log export helpers
    └── security/        # SSH, authentication and Fail2Ban tooling
```

---

## Documentation

| Document | Description |
|----------|-------------|
| [Architecture](docs/architecture.md) | System components and design principles |
| [Networking](docs/networking.md) | Exposure model, access channels and firewall strategy |
| [Security](docs/security.md) | Host hardening, SSH, intrusion prevention, container security |
| [Threat Model](docs/threat-model.md) | Assets, threat actors, STRIDE and threat register |
| [Observability](docs/observability.md) | Metrics, logs, dashboards and alerting |
| [Detection & Monitoring](docs/detection-monitoring.md) | Security signals and detection approach |
| [Operations](docs/operations.md) | Runbook: Quadlets, reverse proxy, Fail2Ban and backups |
| [Lessons Learned](docs/lessons-learned.md) | Post-incident reviews and preventive measures |

---

## Current state

| Area | Status |
|------|--------|
| Raspberry Pi 5 · Raspberry Pi OS (Debian 13 Trixie), ARM64 | Operational |
| Rootless container runtime (Podman + Quadlets) | Operational |
| Reverse proxy (Traefik) with HTTPS | Operational |
| Media service (Jellyfin) | Operational |
| Secure remote access (WireGuard VPN, key-based SSH) | Operational |
| Firewall and intrusion prevention (UFW, Fail2Ban) | Operational |
| Malware and rootkit scanning | Operational |
| Telegram alerting bots | Operational |
| Observability stack | In development (temporarily stopped, see INC-03) |
| Documentation | Published |
| Quadlet definitions in this repository | Pending publication |
| Automation scripts in this repository | Pending implementation |
| Provisioning as code (dashboards, datasources, alerts) | Planned |
| CI/CD (Jenkins) | Planned |

See [CHANGELOG.md](CHANGELOG.md) for release history.

---

## Roadmap

- Migrate the root filesystem from microSD to SSD storage
- Database health checks and verified backups with Telegram alerts
- Re-enable and complete the observability stack
- Expand security-focused dashboards and alerts
- Advanced log correlation for incident detection
- TLS enforcement for internal services
- Automated security baselines and compliance checks
- CI/CD pipeline with Jenkins
- Documentation expansion focused on defensive scenarios

---

## Notes on information disclosure

This project intentionally avoids publishing sensitive operational details such
as IP addresses, ports, credentials, or full configurations.

The focus is on **architecture, security mindset, and operational practices**,
not on exposing a live system.

