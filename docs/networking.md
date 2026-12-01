# Networking Overview

## 1. Networking Objectives
The networking design of Raspberry-Pi-Server prioritizes security, control, and
observability. The primary objectives are:

- Minimize attack surface by default
- Prevent unauthorized access and lateral movement
- Enforce strict access policies
- Ensure full visibility into network-related events

## 2. Network Exposure Model
- Network exposure follows a deny-by-default approach
- Administrative services (SSH, monitoring, dashboards) are never published to
  the Internet
- A single media service is intentionally published over HTTPS through a
  rootless reverse proxy (Traefik); the router only forwards HTTP/HTTPS to the
  proxy, which terminates TLS and routes to the backend
- Backend containers are not reachable directly from the Internet; they are
  attached to an internal Podman network shared with the reverse proxy
- Any new public exposure is an explicit, documented decision

This model keeps the public attack surface limited to the reverse proxy and a
single application, while administrative access stays private.

## 3. Secure Access Channels
- Remote administrative access is performed via WireGuard VPN tunnels
- WireGuard uses public-key cryptography (no passwords or certificates); keys
  are generated with restrictive permissions and never leave the host
- SSH access is restricted and available only through trusted channels
- Key-based authentication enforced; password and empty-password logins are
  disabled

## 4. Firewall Strategy
- Host-based firewall (UFW) enforces allowlist policies
- Default policy: deny incoming, allow outgoing
- Only explicitly required traffic is permitted (SSH, VPN and the published
  service), each rule documented with a comment
- Firewall logging enabled to feed Fail2Ban and the observability stack
- Firewall rules are designed to be auditable and maintainable
- Changes to network policies are logged and reviewed

> On Debian Trixie, UFW writes rules through `iptables-nft`. A `flush ruleset`
> in `nftables.conf` can silently erase UFW rules at boot, so both
> configurations must be reviewed together.

## 5. Container Networking
- Container networking is isolated from the host network
- Internal communication between containers is restricted where possible
- Network namespaces used to prevent cross-container interference
- Service exposure tightly controlled at container level

## 6. Monitoring & Logging
- Network-related logs are collected centrally
- Firewall events monitored for anomalous patterns
- VPN and access events integrated into observability stack
- Alerts generated for suspicious or unexpected network activity

## 7. Design Principles
- Deny by default, allow by exception
- Encrypt all access channels
- Separate management, service, and monitoring traffic conceptually
- Treat networking as a core security control, not just connectivity
