# Operations

Day-two procedures and host preparation for the RustFS role.

## References

- https://docs.rustfs.com/en/installation/linux/prerequisites-and-service
- https://docs.rustfs.com/en/installation/requirement/disk-preparation
- https://docs.rustfs.com/en/installation/requirement/checklists/software-checklists
- https://github.com/rustfs/rustfs/blob/main/docs/operations/io-uring-initialization.md
- https://github.com/rustfs/rustfs/blob/main/crates/obs/README.md
- https://docs.rustfs.com/en/administration/protocols/ftps
- https://docs.rustfs.com/en/integration/tls-configured
- [CHANGELOG.md](CHANGELOG.md) - release notes and configuration changes

## Pre-installation checklist

The role implements the host-side items from the upstream
[pre-installation checklists](https://docs.rustfs.com/en/installation/requirement/checklists)
([software](https://docs.rustfs.com/en/installation/requirement/checklists/software-checklists),
[network](https://docs.rustfs.com/en/installation/requirement/checklists/network-checklists),
[hardware](https://docs.rustfs.com/en/installation/requirement/checklists/hardware-checklists),
[security](https://docs.rustfs.com/en/installation/requirement/checklists/security-checklists)).
Some items are deliberately outside the role because they are host- or
organization-specific.

**Handled by the role**

- Installs the standard tools and root certificates (`bash`, `glibc`/`libc6`,
  `openssl`, `ca-certificates`), the binary under `/usr/local/bin` with mode
  `0755`, and the same version on every node.
- Verifies the release `SHA256SUMS` before installing and verifies TLS on the
  download itself.
- Creates a dedicated, no-login service user/group and grants it access to the
  data and log directories.
- Applies the four sysctls from the network checklist and installs a hardened
  `systemd` unit (`User=`, `EnvironmentFile=`, `ExecStart=`, resource limits).
- Keeps CORS same-origin by default and FTPS certificates private (`0700`
  directory, `0600` key).

**Operator responsibilities**

- **OS/kernel:** install Ubuntu 20.04+/RHEL 8/9 with Linux 5.10+, and keep the
  OS, OpenSSL and RustFS patched.
- **Interfering services:** disable file indexing and auditing services such
  as `mlocate`, `auditd` and antivirus so they do not compete with RustFS I/O.
- **Time sync and DNS:** configure chrony/`systemd-timesyncd` on every node
  (drift under 1s in production) and make all `rustfs_volumes` hostnames
  resolvable.
- **Disks:** XFS on dedicated JBOD disks, no NFS, no hardware RAID; mount by
  filesystem UUID and make the mount paths match `rustfs_datadirs`.
- **Network:** homogeneous nodes, a separate storage network (leaf-spine,
  redundant links, 25/100 GbE for production), jumbo frames only when the
  whole path supports them, and firewall openings for TCP 9000/9001 (plus 443
  when a TLS reverse proxy terminates HTTPS).
- **Memory and capacity:** at least 2 GB for a test node; the hardware guide's
  entry profile is 64 GB per node (the Linux prerequisites page recommends
  128 GB for production). Size bandwidth and drives from the hardware guide.
- **SELinux/AppArmor:** allow RustFS access to its binary, config, data and log
  paths, or disable the policy if appropriate for your environment.
- **TLS:** provide a CA-issued server certificate when exposing HTTPS; the
  role does not manage the S3 TLS listener.
- **Observability, backups and rollback:** configure Prometheus/Grafana,
  audit-log export, configuration backups and a tested rollback plan.
- **Data protection:** enable bucket versioning and Object Lock where
  regulatory retention (WORM) applies.
- **Production validation:** run the upstream 72-hour stress test (failover,
  network partition, 120% burst writes) before go-live.

## Disk preparation

Disks are formatted and mounted **outside** this role (formatting is
destructive and host-specific). Prepare each dedicated data disk as an
independent XFS file system with a stable label/mount point on every node
before running the role. See the upstream guide:
https://docs.rustfs.com/en/installation/requirement/disk-preparation

Quick version:

```
# 1. Identify the dedicated data disks (do NOT touch the OS disk).
sudo lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL,UUID,MOUNTPOINTS

# 2. Format XFS with a label (repeat per disk: RUSTFS1, RUSTFS2, ...).
sudo mkfs.xfs -f -i size=512 -n ftype=1 -L RUSTFS0 /dev/sdb

# 3. Create the mount point and a persistent fstab entry.
#    Upstream recommends mounting by filesystem UUID (stable across reboots
#    and duplicate labels); LABEL=RUSTFS0 works too.
sudo mkdir -p /data/rustfs0
UUID=$(sudo blkid -s UUID -o value /dev/sdb)
echo "UUID=$UUID /data/rustfs0 xfs defaults,noatime,nodiratime 0 0" | sudo tee -a /etc/fstab

# 4. Mount and verify (XFS + expected free space).
sudo mount -a
df -hT /data/rustfs0
sudo xfs_info /data/rustfs0
```

Use one mount point and one `/etc/fstab` entry per disk, matching the paths in
`rustfs_datadirs`. Keep labels/UUIDs and mount paths consistent across all
nodes.

## Role behaviour

**Files managed by the role (replaced, not modified).** The role owns the
following paths outright; any local edit is overwritten on the next run (the
`template` tasks keep a `backup: true` copy):

| Path | Owner / mode |
|------|--------------|
| `{{ rustfs_envfile }}` (`/etc/default/rustfs`) | `rustfs:rustfs`, `0640` |
| `/etc/systemd/system/{{ rustfs_service_name }}.service` | `root:root`, `0644` |
| `{{ rustfs_sysctl_file }}` (`/etc/sysctl.d/90-rustfs.conf`) | `root:root` |
| `{{ rustfs_ftps_certs_dir }}` (`/etc/rustfs/ftps-certs`) | `rustfs:rustfs`, `0700` |
| `{{ rustfs_log_dir }}`, `{{ rustfs_working_directory }}`, `{{ rustfs_datadirs }}` | `rustfs:rustfs` |

**Idempotent: yes.** A second run against an unchanged host reports
`changed=0`. Service restarts are driven by handlers, so the unit is only
restarted when the binary, the unit file or the environment file changes.
Note that RustFS requires the whole cluster to restart together, so a single
node's change restarts every node in the run.

**Check mode: supported.** `ansible-playbook --check` does not modify the
hosts. Two documented exceptions:

- On a host where the binary has not been staged yet, the binary copy is
  skipped instead of diffed (the role asserts on a staged binary in normal
  mode).
- With `rustfs_ftps_self_signed: true`, generation is skipped while the private
  key is absent (check mode cannot create the certificate directory), and the
  certificate assertions are skipped for that one case.

**Rollback.** The role has no automatic rollback. To undo a deployment:

1. `systemctl disable --now {{ rustfs_service_name }}`.
2. Remove `/etc/systemd/system/{{ rustfs_service_name }}.service`,
   `{{ rustfs_envfile }}` and `{{ rustfs_sysctl_file }}`, then
   `systemctl daemon-reload` and `sysctl --system`.
3. Remove the data directories **only** after confirming that no node still
   participates in the same storage pool - removing them on a live cluster
   destroys the pool.
4. To go back one version, re-run the role with the previous `rustfs_version`.
   Rolling back across a format change is not supported by upstream. Since
   1.0.7 the scanner persists per-bucket progress and usage snapshots: keep
   that state intact, and settle or preserve any pending delete transactions
   before downgrading. RustFS 1.1.0 also writes per-object erasure layout
   markers (block-size hints and bounded bitrot frames) that 1.0.7 cannot
   read: stop writing them and rewrite or export affected objects before
   returning to 1.0.7 (see [Upgrading to 1.1.0](#upgrading-to-110)).

## Air-gapped deployment

1. On a machine with internet access, download, verify and extract the binary:
   ```
   wget https://github.com/rustfs/rustfs/releases/download/1.1.0/rustfs-linux-x86_64-gnu-v1.1.0.zip
   wget https://github.com/rustfs/rustfs/releases/download/1.1.0/SHA256SUMS
   sha256sum -c --ignore-missing SHA256SUMS
   unzip rustfs-linux-x86_64-gnu-v1.1.0.zip   # produces ./rustfs
   ```
2. Copy the extracted `rustfs` binary to the Ansible **control node** at
   `{{ rustfs_download_local_dir }}/rustfs` (default `~/.cache/rustfs/rustfs`;
   create the directory with mode `0700` if it does not exist).
3. Run the role with `rustfs_enable_download_binary: false`. The role copies the
   pre-staged binary to every target host - no internet access required on
   the targets or control node. Checksum verification only applies to online
   downloads, so verify the archive manually as shown above.

## Upgrading to 1.1.0

> **Note:** RustFS forbids rolling restarts. Run the play against the whole
> cluster at once (no `serial`) so every node restarts together.

- **Breaking layout check:** RustFS 1.1.0 refuses to start when storage pools
  use different erasure set widths (drives per set). In the upstream 1.0.7
  upgrade test, a pool with four drives per set and another with six failed
  startup validation. Check every pool before upgrading and stay on 1.0.7 if
  the widths differ.
- Complete the upgrade on **every** node before adding or removing pools, or
  before retrying a decommission operation.
- The security checklist mentions rolling restarts, but RustFS distributed
  clusters require all nodes to restart together; follow the release-specific
  upgrade notes.
- The role now enables the 1.1.0 performance defaults:
  `rustfs_capacity_use_mount_usage`, `rustfs_ec_block_size_hint_enable` and
  `rustfs_ec_block_size_hint_fleet_confirmed`,
  `rustfs_ec_read_quantum_enable` and
  `rustfs_ec_read_quantum_fleet_confirmed`,
  `rustfs_object_etag_md5_offload_min_bytes` (8 MiB) and
  `rustfs_internode_rpc_inline_data_binary`. The block-size hint and
  read-quantum gates require every node to run 1.1.0 and are not compatible
  with a mixed 1.0.7/1.1.0 fleet. Objects written with these markers stay
  unreadable to 1.0.7 readers even after the write gates are disabled, so
  rewrite or export them before downgrading.
- `rustfs_capacity_use_mount_usage` assumes each `rustfs_datadirs` entry is its
  own filesystem (the disk guide above). Set it to false if directories share
  a mount.
- `rustfs_internode_rpc_inline_data_binary` takes effect only after a peer
  proves support and falls back to dual-write otherwise. Keep it off behind an
  L7 proxy that can route one HTTP/2 connection to different backends.
- The opt-in 1.1.0 settings - `rustfs_erasure_shard_bytes`, delete-log group
  commit, scanner read-only handoff, SSE-KMS Bucket Keys, msgpack-only
  internode RPCs, object data cache fill-on-PUT and lockless cache buckets -
  remain off by default. Enable them only after reading the upstream
  preconditions and plan their exit procedure: disable and drain the delete
  log before downgrading, disable scanner handoff and clear receipts before
  rolling back, and keep SSE-KMS Bucket Key objects away from older readers
  and MinIO targets.
- 1.1.0 also enables several faster defaults the role does not set explicitly:
  internode channel isolation, four isolated bulk channels, larger HTTP/2
  receive windows, listing directory/object caches, automatic fsync worker
  sizing and the new listing/read-path optimizations.
- 1.0.7 persists per-bucket scanner progress, usage snapshots and inventory
  coverage across restarts and leader handoffs. Keep the scanner state intact.
  A partial sweep written by an older release (including 1.0.6) may resume as
  mixed coverage and require a fresh certifying sweep; returning to an older
  binary can likewise require recertification. Do not delete scanner
  checkpoints or published usage state to force a rebuild.
- The STS subsystem validates the configured root credentials at startup and
  reports parent-policy access denials. No role change is required, but the
  same non-default pair must be present on every node.
- 1.0.7 adds inspection and guarded discard for blocked legacy delete
  transactions (`rc admin heal delete-residue`, Admin API
  `/rustfs/admin/v4/heal/delete-residue`). Read the evidence and confirm the
  application owner's intent before discarding anything. Before a downgrade,
  check affected buckets for pending transactions and settle or preserve the
  evidence; a version round trip cannot resolve them.
- If auto-heal replaces drives whose volume endpoints are subdirectories of a
  mount, set `rustfs_heal_replacement_mount_roots` to the canonical mount
  paths on that node (colon-separated, no trailing slashes). This disables the
  unsafe directory-backed heal fallback.
- **Coming from 1.0.7 or earlier:** the 1.0.7 scanner, delete-transaction and
  heal-mount notes above still apply. For 1.0.5 or earlier, finish the
  upgrade on every node before adding or removing pools, or retrying a
  decommission. Retry DELETE requests that return HTTP 503 while old and new
  nodes coexist; the mixed-version behavior is resolved once every node runs
  1.1.0. Startup readiness also waits for a strict majority of each erasure
  set's peers to re-admit the node (fails open when peers are unreachable or
  still old). The unit's `TimeoutStartSec` is 300s to cover the default 120s
  budget; keep `rustfs_startup_readiness_max_wait_seconds` below that value,
  or disable the gate with `rustfs_startup_peer_readmission_enable: false`.
