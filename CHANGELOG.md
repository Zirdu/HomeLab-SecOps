# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Malware and rootkit scanning design document (`docs/malware-scanning.md`):
  scanning pipeline, exit-code contracts, design decisions and lessons learned
  from the scanner v2.0 refactor. The weekly scan now includes chkrootkit, as
  described in `docs/security.md`.
- Operations runbook (`docs/operations.md`) and post-incident reviews
  (`docs/lessons-learned.md`), consolidated from internal documentation.
- Traefik reverse proxy in architecture, networking and container docs, plus a
  `traefik.container` placeholder.
- Malware and rootkit scanning section in `docs/security.md`.
- Storage & resilience section in `docs/architecture.md`.
- Threat T5 (data loss or unavailability) in the threat register.
- Threat register with identifiers T1–T4 in `docs/threat-model.md`.
- Index READMEs for `docs/`, `scripts/` and `containers/`.
- Documentation index and architecture diagram in the main `README.md`.
- `.gitignore` rules for secrets, environment files, logs and OS artifacts.
- Placeholder headers for scripts and Quadlets pending implementation.

### Changed
- Platform corrected to Raspberry Pi (ARM64) with a Debian-based OS, instead of
  Debian x64.
- Exposure model corrected: administrative services stay private and a single
  service is published over HTTPS through the reverse proxy.
- Observability status updated (Grafana deployed).
- Renamed `docs/detection & monitoring.md` to `docs/detection-monitoring.md`.
- Renamed `scripts/maintenance/system-healt.sh` to `system-health.sh`.
- Clarified service roles in `docs/architecture.md` (observability vs. application services).
- Clarified that a non-default SSH port is not a security control.
- Marked provisioning-as-code as planned in `docs/observability.md`.

## [0.2.0] - 2026-03-02

### Added
- Detection & Monitoring strategy document.

## [0.1.0] - 2026-01-22

### Added
- Initial documentation: architecture, networking, observability, security
  and threat model.
- Repository structure for documentation, containers and automation scripts.
