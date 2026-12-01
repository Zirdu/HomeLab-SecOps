# Threat Model

## 1. Scope & Assumptions
This threat model covers the Raspberry-Pi-Server platform as an edge / small-scale
production-like Linux environment. The focus is on infrastructure, access
channels, containerized services, and observability components.

Assumptions:
- Administrative services are not publicly exposed; a single application is
  published over HTTPS through a reverse proxy
- Security controls are active at host, network, and container levels
- This model intentionally abstracts implementation details

## 2. Assets
Critical assets identified within the platform include:

- Host operating system and kernel
- Authentication mechanisms (SSH keys, VPN access)
- Containerized workloads and configurations
- Application data and databases
- Storage medium and backups
- Logs and monitoring data
- Automation scripts and operational tooling

## 3. Threat Actors
Potential threat actors considered:

- Opportunistic external attackers performing automated scans
- Unauthorized internal users or compromised credentials
- Malicious actors targeting misconfigured services
- Accidental misconfiguration by administrators

## 4. Threat Categories
Threats are grouped using a simplified STRIDE-based approach:

- **Spoofing:** Unauthorized access via stolen or weak credentials
- **Tampering:** Modification of system files, scripts, or container images
- **Repudiation:** Lack of traceability for actions performed on the system
- **Information Disclosure:** Exposure of logs, credentials, or configurations
- **Denial of Service:** Resource exhaustion or service disruption
- **Privilege Escalation:** Abuse of misconfigurations or excessive privileges

## 5. Identified Risks
High-level risks identified include:

- Brute-force or credential-based attacks against remote access services
- Misconfigured firewall or container networking rules
- Compromised container images or dependencies
- Insufficient log monitoring leading to delayed detection
- Human error during maintenance or updates
- Vulnerabilities in the publicly reachable reverse proxy or application
- Data corruption caused by storage failures or power loss
- Unbootable host after system or kernel upgrades

### Threat register
The following identifiers are referenced across the documentation (see
[Detection & Monitoring](detection-monitoring.md)):

| ID | Threat | STRIDE | Primary mitigations |
|----|--------|--------|---------------------|
| T1 | Unauthorized access (brute-force, stolen or weak credentials) | Spoofing, Privilege Escalation | Key-based SSH, VPN-only access, Fail2Ban, authentication alerts |
| T2 | Container exploitation or misconfigured container networking | Tampering, Privilege Escalation | Rootless containers, network isolation, service integrity monitoring |
| T3 | Denial of Service (resource exhaustion, service disruption) | Denial of Service | Single HTTPS entry point via reverse proxy, firewall allowlist, resource and availability monitoring |
| T4 | Supply chain risk (compromised images or dependencies) | Tampering, Information Disclosure | Trusted images, controlled updates, runtime anomaly visibility |
| T5 | Data loss or unavailability (storage corruption, power loss, failed upgrades) | Tampering, Denial of Service | WAL journaling, verified backups, upgrade protocol, database health checks (see [Lessons learned](lessons-learned.md)) |

## 6. Mitigation Strategies
Mitigations implemented or planned include:

- Key-based authentication and hardened access policies
- Host firewall with allowlist rules and VPN-based access
- Reverse proxy as the single public entry point, with TLS termination
- Rootless containers and least privilege execution
- Malware and rootkit scanning (ClamAV, maldet, rkhunter, chkrootkit)
- Centralized logging and security-oriented dashboards
- Automated alerts for suspicious activity
- Verified backups and a documented upgrade protocol
- Infrastructure documentation and change tracking

## 7. Residual Risk & Continuous Improvement
Residual risk is acknowledged and continuously evaluated. The threat model is
considered a living document and is updated as the platform evolves.

Future improvements include:
- Enhanced log correlation and anomaly detection
- Regular review of security controls and access policies
- Expansion of monitoring to cover additional threat scenarios
