# Lessons Learned

Post-incident summaries from operating HomeLab-SecOps. Each entry
describes symptoms, root cause, remediation and the preventive measures adopted.
Operational identifiers (IP addresses, ports, users, paths, hashes, software
versions and hardware details) are intentionally omitted.

| ID | Component | Root cause | Status |
|----|-----------|------------|--------|
| INC-01 | Application container | Corrupted container state after OS upgrade + power loss | Resolved |
| INC-02 | Host boot | Kernel panic after a system upgrade, wrong kernel file targeted | Resolved |
| INC-03 | Application database | SQLite page-level corruption | Mitigated |

---

## INC-01 — Application container inconsistency after upgrade and power loss

**Symptoms.** After a system upgrade and reboot, an application container
entered a restart loop with a missing-assembly exception. An unexpected power
loss occurred while the container was looping. Running the same image in a
throwaway container worked, so the image itself was intact.

**Root cause.** The persistent container state (OCI metadata) was corrupted by
the upgrade and the abrupt power loss. Bind-mounted volumes and the SQLite
database were not damaged, but the database used `DELETE` journaling, which is
more vulnerable to power loss.

**Remediation.**
1. Removed the corrupted container and pulled a clean image of the same version.
2. Verified bind mounts, the filesystem and the storage driver.
3. Switched SQLite to WAL journaling and validated with `PRAGMA integrity_check`.

**Preventive measures.**
- WAL journaling for application databases.
- Migration from `podman-compose` to systemd Quadlets for predictable restarts.

---

## INC-02 — Host not booting after a system upgrade

**Symptoms.** After a system upgrade and a reboot, the host stopped responding
on the network and no boot logs were written.

**Root cause (cascade).**
- The new kernel caused a kernel panic (`Attempted to kill init!`, SIGSEGV in
  systemd) before networking started.
- Recovery attempts initially targeted the kernel file of a different board
  model, so reverting had no effect.
- Latent issues uncovered during diagnosis, all of them fixed:

| Issue | Impact |
|-------|--------|
| SSH socket activation | `ssh.socket` ignored the listening configuration set in `sshd_config` |
| NetworkManager `managed=false` | After the upgrade removed the previous DHCP client, no process brought the interface up |
| Stale cloud-init cache | Network configuration for a different interface name |
| `flush ruleset` in `nftables.conf` | Erased UFW rules after they were loaded |

**Remediation.** The storage medium was mounted on a separate Linux machine and
the last known-good kernel and initramfs were restored to the boot partition.
Temporary diagnostic changes were then reverted, the cloud-init cache cleaned,
and the firewall configuration fixed so UFW rules persist across reboots.

**Preventive measures — upgrade protocol.**
1. Confirm the exact hardware model: `cat /proc/device-tree/model`.
2. Record the running kernel: `uname -r`.
3. Back up the boot partition (or the full disk) before upgrading.
4. Keep local console access available for the first boot after the upgrade.
5. After upgrading, verify that the kernel file for the actual board model was
   updated.
6. After the first boot, verify that firewall rules are loaded.
7. Keep a persistent journal so boot failures leave logs.

---

## INC-03 — Application database `database disk image is malformed`

**Symptoms.** `SQLite Error 11: database disk image is malformed` on one
application endpoint, followed by `DbUpdateConcurrencyException`. The error
appeared shortly after a successful `VACUUM`. Earlier, smaller incidents had
been fixed with `REINDEX`.

**Evidence collected.**
- No power loss or undervoltage.
- No filesystem or I/O errors in the kernel journal.
- Damage limited to one table: `Rowid out of order` plus a desynchronized index.

**Remediation.** Following a strict rule — never modify the production database
until a working copy is verified:
1. Stop the service and take a cold copy with SHA-256 verification.
2. Diagnose on a working copy with `PRAGMA integrity_check`.
3. `REINDEX` fixed the index but not the page-level damage.
4. Rebuilt the affected table inside a single transaction, using `Id+0` to avoid
   SQLite optimizations that hide duplicates; duplicated rows of a low-value
   log table were discarded.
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

**Preventive measures.**
- Periodic database health checks (`PRAGMA quick_check`) with alerting.
- Verified database backups.
- Migration of the root filesystem to more reliable storage.
