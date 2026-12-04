# Security Overview

## 1. Security Objectives
HomeLab-SecOps is designed with a security-first approach to minimize attack surface,
ensure auditability, and provide resilience against unauthorized access. The
objectives include:

- Protect system and container workloads from compromise
- Enforce least privilege across users and services
- Maintain visibility on critical events
- Ensure reproducibility and consistency through automation

## 2. Host Hardening
- Base system regularly updated with security patches
- Minimal software installed to reduce potential vulnerabilities
- Unnecessary services disabled
- Secure permissions on critical directories and files
- User accounts follow principle of least privilege

## 3. SSH Access & Authentication
- SSH access allowed only via key-based authentication
  (`PubkeyAuthentication yes`, `PasswordAuthentication no`,
  `PermitEmptyPasswords no`)
- Root login disabled
- Non-default port may be used to reduce automated scan noise; this is not
  considered a security control on its own
- On recent Debian releases, SSH uses systemd socket activation: a non-default
  port must be declared in an `ssh.socket` override, not only in `sshd_config`
- Monitoring of login attempts through log analysis

## 4. Firewall & Network Policies
- Host-based firewall (UFW) active with allowlist rules only
  (deny incoming, allow outgoing)
- Administrative services are never exposed to the Internet; a single service
  is published over HTTPS through a reverse proxy
- VPN (WireGuard) provides secure external administrative access
- Network segmentation for container workloads to reduce lateral movement

## 5. Intrusion Detection & Prevention
- Fail2Ban configured to block repeated failed login attempts; configuration is
  kept in `jail.local`, never in the packaged `jail.conf`
- Firewall logging enabled as an input for Fail2Ban
- Hooks trigger alerts via scripts to notify administrator of suspicious events
- Log analysis scripts detect unusual authentication patterns
- Proactive measures in place to mitigate brute-force or automated attacks

## 6. Malware & Rootkit Detection
Complementary tools are used, each covering a different layer:

| Tool | Focus | Usage |
|------|-------|-------|
| ClamAV | Signature-based antivirus | Daemon with automatic signature updates (freshclam) |
| Linux Malware Detect (maldet) | Web/user-space malware (webshells, backdoors) | Integrated with ClamAV as scan engine |
| rkhunter | Rootkits, modified binaries, suspicious permissions | Deep system integrity checks |
| chkrootkit | Known rootkit signatures (heuristic) | Fast complementary checks |

Recommended workflow:
1. Update signatures (`freshclam`, `maldet -u`, `rkhunter --update`)
2. Quick check with chkrootkit
3. Deep system check with `rkhunter --checkall`
4. Targeted scan of user and data paths with maldet
5. Manual review of rootkit findings (heuristics may produce false positives)
6. Results summarized and sent to the alerting channel

Scans are scheduled and scoped to keep resource usage under control on
constrained hardware. See [Malware & Rootkit Scanning](malware-scanning.md) for
the automated scanning pipeline.

## 7. Container Security
- Containers run rootless to minimize privilege escalation risk
- Each workload isolated to prevent cross-container compromise
- Immutable container images where possible
- Security principles applied to Quadlets and systemd integration

## 8. Logging & Alerting
- Centralized logging for system, SSH, and container events
- Alerts delivered through automated scripts to dedicated Telegram bots, each
  with its own isolated configuration
- Logs structured to support both operational monitoring and security review
- Retention policies ensure relevant events are kept for incident analysis

## 9. Security Best Practices
- Apply defense-in-depth principles at host, container, and network level
- Regularly review and update scripts, firewall rules, and container policies
- Avoid exposing sensitive configuration or credentials in repositories
- Maintain documentation for reproducibility and auditability
