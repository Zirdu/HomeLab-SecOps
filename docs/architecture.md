# Architecture Overview

## 1. Project Scope
Raspberry-Pi-Server is designed as an edge / small-scale production-like environment
focused on automation, observability, and defensive security. Its goal is to
provide a stable and auditable infrastructure while supporting containerized
workloads.

## 2. System Components
- **Hardware:** Raspberry Pi 5 (8 GB RAM), ARM64 (aarch64)
- **Base OS:** Raspberry Pi OS based on Debian GNU/Linux 13 (Trixie)
- **Container runtime:** Podman (rootless) integrated with systemd via Quadlets
- **Reverse proxy:** Traefik (rootless), HTTPS termination for published services
- **Security layers:** UFW firewall, Fail2Ban, SSH hardening, malware and
  rootkit scanning (ClamAV, Linux Malware Detect, rkhunter, chkrootkit)
- **Monitoring:** Centralized logs, metrics collection, alerting
- **Alerting:** Telegram notifications through dedicated bots
- **Access channels:** WireGuard VPN and key-based SSH for administration

## 3. Containerized Services
All services run in isolated, rootless containers to enforce principle of least
privilege. Key workloads include:

- **Edge:** Traefik reverse proxy
- **Observability stack:** Prometheus, Grafana, Loki, Promtail
- **Media services:** Jellyfin
- **CI/CD (planned):** Jenkins
- Containers orchestrated via systemd Quadlets for automatic start and recovery

Quadlets run under a dedicated unprivileged user with lingering enabled, so
services start at boot without a login session and without root privileges.
Startup ordering is declared explicitly (the reverse proxy starts before the
services it routes to), and published services share an internal Podman
network.

> Implementation details such as ports, credentials, or internal IPs are omitted
> to avoid exposing attack surface.

## 4. Networking & Access Control
- Administrative services (SSH, monitoring) are never exposed to the Internet
- A single, explicitly selected service is published over HTTPS through the
  reverse proxy; everything else is reachable only from the LAN or the VPN
- Administrative access through WireGuard VPN or key-based SSH
- Firewall enforces allowlist-only policies for known services
- Logging and alerts ensure visibility on any unauthorized access attempts

## 5. Storage & Resilience
- The system currently runs from a microSD card through a USB reader, which is
  the main known reliability risk (see [Lessons learned](lessons-learned.md))
- Application databases (SQLite) use WAL journaling to improve resilience
  against unexpected power loss
- Full-disk images and verified application backups are taken before risky
  operations such as system upgrades
- Planned: migrate the root filesystem to USB/NVMe SSD storage

## 6. Observability Integration
- Centralized log aggregation and metric collection
- Security-oriented dashboards with alerting on anomalies
- Logs and metrics collected for both host and container workloads
- Integration designed for proactive incident detection

## 7. Security Considerations
- Rootless containers reduce risk in case of compromise
- Principle of least privilege applied to both system users and containers
- Audit-ready logging for authentication, container events, and system changes
- Intrusion prevention and alerting via Fail2Ban hooks and monitoring scripts

## 8. Design Principles
- Security-first mindset (blue team orientation)
- Automation for repeatability and consistency
- Observability embedded into every service
- Separation of concerns: containers isolated, scripts reusable, documentation
  complete
