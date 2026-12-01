# Lessons Learned

Post-incident summaries from operating Raspberry-Pi-Server. Each entry
describes symptoms, root cause, remediation and the preventive measures adopted.
Operational identifiers (IP addresses, ports, users, paths, hashes) are
intentionally omitted.

| ID | Date | Component | Root cause | Status |
|----|------|-----------|------------|--------|
| INC-01 | — | Jellyfin container | Corrupted container state after OS upgrade + power loss | Resolved |
| INC-02 | May 2026 | Host boot | Kernel panic after `apt upgrade`, wrong kernel file targeted | Resolved |
| INC-03 | Nov 2026 | Jellyfin database | SQLite page corruption, suspected storage write path | Mitigated, root cause open |

---

## INC-01 — Jellyfin container inconsistency after upgrade and power loss

**Symptoms.** After a system upgrade and reboot, the Jellyfin container entered
a restart loop with `System.IO.FileNotFoundException` (missing
`Jellyfin.Server.Implementations` assembly). An unexpected power loss occurred
while the container was looping. Running the same image with `podman run --rm`
worked, so the image itself was intact.

**Root cause.** The persistent container state (OCI metadata) was corrupted by
the upgrade and the abrupt power loss. Bind-mounted volumes and the SQLite
library were not damaged, but the database used `DELETE` journaling, which is
more vulnerable to power loss.

**Remediation.**
1. Removed the corrupted container and pulled a clean image of the same version.
2. Verified bind mounts, the ext4 filesystem and the overlay storage driver.
3. Switched SQLite to WAL journaling and validated with `PRAGMA integrity_check`.

**Preventive measures.**
- WAL journaling for application databases.
- Migration from `podman-compose` to systemd Quadlets for predictable restarts.

---

## INC-02 — Host not booting after `apt upgrade`

**Symptoms.** After `apt update && apt upgrade` and a reboot, the host stopped
responding: SSH refused and then timed out, the device disappeared from the
router and no boot logs were written.

**Root cause (cascade).**
- The new kernel caused a kernel panic (`Attempted to kill init!`,
  `exitcode=0x0000000b`, i.e. SIGSEGV in systemd) before networking started.
- Recovery attempts initially targeted `kernel8.img` (Raspberry Pi 4) instead of
  `kernel_2712.img` (Raspberry Pi 5), so reverting had no effect.
- Latent issues uncovered during diagnosis:

| Issue | Impact |
|-------|--------|
| SSH socket activation in Debian Trixie | `ssh.socket` listened on the default port, ignoring the port set in `sshd_config` |
| NetworkManager `managed=false` | With `dhcpcd` removed by the upgrade, no process brought the Ethernet interface up |
| Stale cloud-init cache | Network configuration for a different interface name |
| `flush ruleset` in `nftables.conf` | Erased UFW rules after they were loaded |

**Remediation.** The SD card was mounted on a separate Linux machine and the
last known-good kernel and initramfs were copied to the Raspberry Pi 5 boot
files. Temporary diagnostic changes were then reverted and the cloud-init cache
cleaned.

**Preventive measures — upgrade protocol.**
1. Confirm the exact hardware model: `cat /proc/device-tree/model`.
2. Record the running kernel: `uname -r`.
3. Back up the boot partition (or the full card) before upgrading.
4. Keep an HDMI monitor available for the first boot after the upgrade.
5. After upgrading, verify that the correct kernel file was updated.
6. Enable a persistent journal (`/var/log/journal/`) so boot failures leave logs.

| File | Raspberry Pi 4 | Raspberry Pi 5 |
|------|----------------|----------------|
| Kernel | `kernel8.img` | `kernel_2712.img` |
| Initramfs | `initramfs8` | `initramfs_2712` |
| Kernel suffix | `+rpt-rpi-v8` | `+rpt-rpi-2712` |

---

## INC-03 — Jellyfin `database disk image is malformed`

**Symptoms.** `SQLite Error 11: database disk image is malformed` on the
activity log endpoint, followed by `DbUpdateConcurrencyException`. The error
appeared less than two hours after a successful `VACUUM`. Previous incidents had
been fixed with `REINDEX`.

**Evidence collected.**
- No power loss or undervoltage (`vcgencmd get_throttled` = `0x0`).
- No USB, ext4 or I/O errors in the kernel journal.
- Read-only `badblocks` found no bad blocks (does not test the write path).
- Damage limited to one table: `Rowid out of order` plus a desynchronized index.

**Remediation.** Following a strict rule — never modify the production database
until a working copy is verified:
1. Stop the service and take a cold copy with SHA-256 verification.
2. Diagnose on a working copy with `PRAGMA integrity_check`.
3. `REINDEX` fixed the index but not the page-level damage.
4. Rebuilt the affected table inside a single transaction, using `Id+0` to avoid
   SQLite optimizations that hide duplicates; 185 duplicated rows of a
   low-value activity log table were discarded.
5. Verified integrity, row counts, sequence and schema; replaced production
   only after matching hashes, and removed stale `-wal`/`-shm` files.

**Lessons learned.**
- `REINDEX` only fixes indexes; `Tree N page M ... out of order` means table
  damage and requires a rebuild.
- `COUNT(*)` can change after `REINDEX` because SQLite may read it from an index.
- On damaged trees, `DISTINCT *` and `GROUP BY <primary key>` are misleading;
  use expressions (`Id+0`) and cross-check with `COUNT(DISTINCT Id)`.
- A healthy database corrupted hours after `VACUUM`, without power loss, points
  to storage rather than the application.

**Open actions.**
- Write-path test of the microSD card (`f3write`/`f3read`).
- Verify persistent journaling actually works.
- Filter noisy IGMP firewall blocks so real kernel messages stay visible.
- Periodic database health check (`PRAGMA quick_check`) with Telegram alert,
  and verified database backups.
- Migrate the root filesystem to SSD storage.
