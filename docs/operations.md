# Operations Runbook

Day-to-day procedures for operating the platform. Commands are generic; replace
placeholders such as `<service>` with the relevant unit.

## 1. Rootless Podman prerequisites

```bash
sudo apt install podman -y
podman --version

# The service user must have subordinate UID/GID ranges
grep "^$USER" /etc/subuid /etc/subgid

# Allow user services to run at boot without an active session
sudo loginctl enable-linger "$USER"
loginctl show-user "$USER" | grep Linger   # expected: Linger=yes
```

Quadlet files live in `~/.config/containers/systemd/`. Using Quadlets instead
of `--restart=always` provides unified logs in `journalctl`, reliable startup
after reboots and a consistent service model.

## 2. Managing a Quadlet service

```bash
systemctl --user start <service>.service
systemctl --user stop <service>.service
systemctl --user status <service>.service
journalctl --user -u <service>.service
```

## 3. Creating or modifying a Quadlet

1. Stop the service:
   ```bash
   systemctl --user stop <service>.service
   ```
2. Edit the `.container` file and validate the generated unit:
   ```bash
   /usr/libexec/podman/quadlet --user --dryrun -v
   ```
3. Regenerate units:
   ```bash
   systemctl --user daemon-reload
   ```
4. Verify the unit was generated (state `generated`):
   ```bash
   systemctl --user list-unit-files | grep <service>
   ```
5. Start and check the service and container health:
   ```bash
   systemctl --user start <service>.service
   systemctl --user status <service>.service
   podman ps
   ```

## 4. Reverse proxy prerequisites

Traefik discovers containers through the Podman API socket:

```bash
systemctl --user enable --now podman.socket
systemctl --user status podman.socket
```

## 5. Fail2Ban operations

```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo fail2ban-client set sshd banip <ip>
sudo fail2ban-client set sshd unbanip <ip>
```

## 6. Backups

Full-disk image (run from a separate system or with services stopped):

```bash
lsblk -p
sudo dd if=<device> bs=4M status=progress | gzip > <backup-dir>/raspi_$(date +%F).img.gz
```

SQLite application databases are backed up with the online backup API and
verified:

```bash
sqlite3 -readonly <db> ".backup '<backup-dir>/<name>.db'"
sqlite3 <backup-dir>/<name>.db "PRAGMA integrity_check;"   # expected: ok
```

## 7. Before upgrading the system

Follow the upgrade protocol in [Lessons learned — INC-02](lessons-learned.md#inc-02--host-not-booting-after-a-system-upgrade).
