# Documentation

Design and security documentation for HomeLab-SecOps.

| Document | Description |
|----------|-------------|
| [Architecture](architecture.md) | System components, containerized services and design principles |
| [Networking](networking.md) | Exposure model, secure access channels, firewall and container networking |
| [Security](security.md) | Host hardening, SSH, intrusion prevention and container security |
| [Threat Model](threat-model.md) | Assets, threat actors, STRIDE categories and threat register (T1–T5) |
| [Observability](observability.md) | Metrics, logs, dashboards and alerting stack |
| [Detection & Monitoring](detection-monitoring.md) | Security signals, detection approach and alerting philosophy |
| [Malware & Rootkit Scanning](malware-scanning.md) | Automated scanning pipeline, exit-code contracts and v2.0 refactor lessons |
| [Operations](operations.md) | Runbook: Quadlets, reverse proxy, Fail2Ban and backups |
| [Lessons Learned](lessons-learned.md) | Post-incident reviews and preventive measures |

## Suggested reading order

1. Architecture
2. Threat Model
3. Security and Networking
4. Observability, Detection & Monitoring and Malware & Rootkit Scanning
5. Operations and Lessons Learned

> Implementation details such as IP addresses, ports, credentials or full
> configurations are intentionally excluded.
