# Scripts

Automation scripts for security, observability and maintenance tasks.

> Status: scripts are placeholders pending implementation.

## Layout

| Path | Purpose |
|------|---------|
| `lib/common.sh` | Shared helper functions |
| `lib/logging.sh` | Consistent logging format for all scripts |
| `lib/alerts.sh` | Alert delivery (e.g., Telegram notifications) |
| `security/ssh-monitor.sh` | Monitoring of SSH login activity |
| `security/auth-log-analyzer.sh` | Detection of unusual authentication patterns |
| `security/fail2ban-hooks.sh` | Alert hooks triggered by Fail2Ban actions |
| `observability/metrics-helper.sh` | Helpers for metrics collection |
| `observability/log-exporter.sh` | Log export to the centralized log stack |
| `maintenance/system-health.sh` | System health checks |
| `maintenance/update-audit.sh` | Audit of pending and applied updates |
| `maintenance/backup-check.sh` | Verification of backup status |

## Conventions

- Scripts in `security/`, `observability/` and `maintenance/` source shared
  functions from `lib/`.
- No credentials, IP addresses or ports are hardcoded; sensitive values are
  provided through environment files excluded from version control.
- Scripts run with the least privilege required.
