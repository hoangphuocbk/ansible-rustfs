# Configuration

Role variables, kernel/log tuning and the optional FTP/FTPS gateway.

## Role variables

See [defaults/main.yml](../defaults/main.yml) for the full list. Key variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `rustfs_version` | `1.1.0` | Release used to build the download URL. |
| `rustfs_artifact_name` | `rustfs-linux-x86_64-gnu-v<version>.zip` | Release artifact (swap for arm64/musl). |
| `rustfs_download_url` | GitHub release zip | Binary archive URL (online deploys). |
| `rustfs_verify_checksum` / `rustfs_checksums_url` | `true` / release `SHA256SUMS` | Verify the archive before unpacking. |
| `rustfs_download_validate_certs` | `true` | Verify TLS on control-node downloads. |
| `rustfs_enable_download_binary` | `true` | `false` for air-gapped (pre-stage binary). |
| `rustfs_download_local_dir` | `~/.cache/rustfs` | Control-node staging dir (created with mode `0700`). |
| `rustfs_bin_path` | `/usr/local/bin/rustfs` | Install path on targets. |
| `rustfs_install_packages` | `true` | Install `rustfs_system_packages`. |
| `rustfs_system_packages` | `bash`, `ca-certificates`, `libc6`, `openssl` | Standard tools. |
| `rustfs_user` / `rustfs_group` | `rustfs` | Service identity (set `root` to match upstream). |
| `rustfs_working_directory` | `/opt/rustfs` | systemd `WorkingDirectory` (created by the role). |
| `rustfs_address` | `:9000` | S3 API listen address. |
| `rustfs_region` | `""` | `RUSTFS_REGION`; used for bucket location validation. |
| `rustfs_internode_http_protocol` | `auto` | Internode data plane: `auto` (TLS ALPN) or `http1`. |
| `rustfs_console_enable` / `rustfs_console_address` | `true` / `:9001` | Web console. |
| `rustfs_console_prefix` | `""` | Console URL path prefix for reverse-proxy subpaths. |
| `rustfs_console_oidc_session_duration` | `null` | OIDC console credential lifetime in seconds (1-604800). |
| `rustfs_veeam_sosapi_enable` | `true` | Veeam SOSAPI virtual system objects (1.0.5). |
| `rustfs_startup_peer_readmission_enable` | `true` | Hold startup readiness until peers re-admit the node (1.0.5). |
| `rustfs_startup_readiness_max_wait_seconds` | `null` | Peer re-admission budget (upstream default 120s). |
| `rustfs_heal_replacement_mount_roots` | `""` | Colon-separated mount roots for data dirs below a mount (1.0.7). |
| `rustfs_scanner_walkers_per_disk` | `null` | Scanner walkers per local disk (1-16). |
| `rustfs_scanner_disk_io_budget_iops` / `..._bytes_per_sec` | `null` | Per-disk scanner I/O ceilings (`auto`/`off`/number). |
| `rustfs_scanner_recovery_backoff_cap_seconds` | `null` | Cap on scanner recovery retry backoff. |
| `rustfs_cors_allowed_origins` | `""` | S3 endpoint CORS allow-list (same-origin only when empty). |
| `rustfs_console_cors_allowed_origins` | `""` | Console CORS allow-list (same-origin only when empty). |
| `rustfs_ftp_enable` / `rustfs_ftp_address` | `false` / `127.0.0.1:8021` | Plain FTP listener (testing only; loopback by default). |
| `rustfs_ftp_passive_ports` / `rustfs_ftp_external_ip` | `40000-50000` / `""` | FTP passive range and NAT-advertised address. |
| `rustfs_ftps_enable` / `rustfs_ftps_address` | `false` / `0.0.0.0:8022` | Explicit FTPS (FTPES) listener. |
| `rustfs_ftps_certs_dir` | `/etc/rustfs/ftps-certs` | Directory holding `rustfs_cert.pem` and `rustfs_key.pem`. |
| `rustfs_ftps_self_signed` | `false` | Generate a test-only self-signed certificate. |
| `rustfs_ftps_self_signed_*` | see defaults | CN, SANs, key size, validity and renewal window. |
| `rustfs_ftps_passive_ports` / `rustfs_ftps_external_ip` | `40000-50000` / `""` | FTPS passive range and NAT-advertised address. |
| `rustfs_access_key` / `rustfs_secret_key` | **required** | Root credentials - no default is shipped (see note below). |
| `rustfs_rpc_secret` | `""` | Internode RPC secret; derived from the key pair when empty. |
| `rustfs_volumes` | 4x4 expansion | `RUSTFS_VOLUMES`, identical on every node. |
| `rustfs_datadirs` | `/data/rustfs0..3` | Data directories to create. |
| `rustfs_log_dir` / `rustfs_log_level` | `/var/log/rustfs` / `error` | Logging. |
| `rustfs_tune_kernel` | `true` | Apply sysctl performance tuning. |
| `rustfs_enable_io_uring` | `true` | Set `RUSTFS_IO_URING_READ_ENABLE`. |
| `rustfs_io_uring_read_chunk_bytes` | `null` | Per-operation io_uring read cap (4 KiB-128 MiB). |
| `rustfs_bind_interface` / `rustfs_bind_address` | `eth0` / derived | Cluster NIC and its IPv4 address; override the address for a VIP. |
| `rustfs_configure_iptables` | `false` | Open API/console ports to cluster peers. |

### RustFS 1.1.0 performance settings

New in 1.1.0. The defaults marked **default on** are enabled by the role
because they improve capacity refresh, erasure layout hints, PUT hashing or
internode RPCs without needing a measured workload profile. Everything else
keeps the upstream default; change it after measuring on your hardware.

| Variable | Default | Description |
|----------|---------|-------------|
| `rustfs_capacity_use_mount_usage` | `true` (default on) | Read filesystem usage directly on dedicated drive mounts instead of walking directories. Requires one filesystem per `rustfs_datadirs` entry. |
| `rustfs_ec_block_size_hint_enable` / `..._fleet_confirmed` | `true` / `true` (default on) | Allow the per-object `x-amz-meta-rustfs-ec-block-size-hint` metadata key (64 KiB-4 MiB blocks). Both gates must be true; set fleet confirmation false in a mixed-version cluster. |
| `rustfs_ec_read_quantum_enable` / `..._fleet_confirmed` | `true` / `true` (default on) | Write bounded bitrot frames so small Range GETs read less data. Readers older than 1.1.0 cannot read written objects. |
| `rustfs_object_etag_md5_offload_min_bytes` | `8388608` (default on) | Offload ETag MD5 to the blocking pool for bodies at least this large; `0` keeps every hash inline. |
| `rustfs_internode_rpc_inline_data_binary` | `true` (default on) | Omit the JSON copy of inline `RenameData` payloads once the peer proves support. Disable behind an L7 proxy without connection affinity. |
| `rustfs_erasure_shard_bytes` | `0` | Shard size for new objects; `0` keeps the 1 MiB block. Larger shards reduce stripes but raise per-GET memory and small-range TTFB. |
| `rustfs_erasure_encode_auto_stream_mib_per_sec` / `..._buffer_ms` / `..._peak_streams` / `..._adaptive` | `null` / `null` / `null` / `false` | Automatic encode queue sizing. Provide all three positive profile inputs; adaptive mode requires a complete profile. |
| `rustfs_bitrot_verify_offload_min_bytes` | `null` | Override the 2 MiB threshold for parallel off-thread bitrot verification. |
| `rustfs_object_mmap_read_max_inflight_bytes` | `null` | Override the 256 MiB in-flight budget for buffered shard reads. |
| `rustfs_object_stream_read_ahead_bytes` | `null` | Override the 16 MiB read-ahead for shard streams served to peers. |
| `rustfs_delete_log_enable` | `false` | Group-committed delete log (Linux 5.8+). Drain before downgrading to a binary without delete-log support. |
| `rustfs_fsync_workers_per_disk` | `null` | Fsync workers per disk (1-128); unset derives the count from the block-device queue (8-64). |
| `rustfs_object_data_cache_fill_on_put` | `false` | Insert qualifying PUT bodies into the object data cache. Only effective with an object data cache mode enabled. |
| `rustfs_scanner_read_only_handoff` | `false` | Preserve scanner checkpoints across verified read-only restarts. Enable only when every writer is 1.1.0+ and disable before rollback. |
| `rustfs_sse_kms_bucket_keys_enable` | `false` | Permit SSE-KMS Bucket Key writes. Requires every reader and replication target to understand the new wrapping format. |
| `rustfs_internode_rpc_msgpack_only` / `..._fleet_confirmed` / `..._peer_capability` | `false` / `false` / `false` | Staged msgpack-only internode RPC convergence. Enable only after the fallback/decode-error counters stay at zero for a full observation window. |
| `rustfs_lockless_cache_buckets` | `""` | Comma-separated buckets served without distributed locks (gives up the locked-path guarantees). |

Further upstream opt-ins that this role does not model directly - NIXL/cuObject
S3-over-RDMA, object data cache modes and sizing, independent shard integrity,
remote tier version state, MRF lifecycle V2, per-bucket scanner quanta and the
fsync worker policy experiments - can be passed through `rustfs_env_extra`.
See [CHANGELOG.md](CHANGELOG.md) for the details and preconditions.

### Kernel tuning applied

Written to `/etc/sysctl.d/90-rustfs.conf`:

```
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_keepalive_time = 600
net.ipv4.tcp_slow_start_after_idle = 0
```

These are exactly the four settings from the upstream
[network checklist](https://docs.rustfs.com/en/installation/requirement/checklists/network-checklists).
The role does not apply undocumented extras (such as `vm.swappiness` or
`net.core.somaxconn`); add them through `rustfs_sysctl_settings` if your
environment needs them.

> **io_uring:** since RustFS 1.0.x `io_uring` is an opt-in **read** backend,
> disabled by default. The role enables it with
> `RUSTFS_IO_URING_READ_ENABLE=true` when `rustfs_enable_io_uring: true` - no
> kernel-wide `kernel.io_uring_disabled` sysctl is needed (that stale setting
> was removed). Optional tuning is available via `rustfs_io_uring_shards`,
> `rustfs_io_uring_max_driver_threads`, the shared read-budget variables and
> `rustfs_io_uring_read_chunk_bytes` (added in 1.0.1).

### Log cleanup

Rolling-file logging and automatic cleanup are handled by `rustfs-obs`
([reference](https://github.com/rustfs/rustfs/blob/main/crates/obs/README.md)).
The systemd unit sends stdout/stderr to the journal; `rustfs-obs` writes the
rotated files configured below to `rustfs_log_dir`. The role renders these into
the environment file:

| Variable | Default | Purpose |
|----------|---------|---------|
| `rustfs_log_max_total_size_bytes` | `2147483648` | Hard cap on total log dir size (2 GiB). |
| `rustfs_log_max_single_file_size_bytes` | `0` | Per-file cap; `0` = unlimited. |
| `rustfs_log_keep_files` | `30` | Rolling files to keep. |
| `rustfs_log_rotation_time` | `hourly` | `minutely` / `hourly` / `daily`. |
| `rustfs_log_compress_old_files` | `true` | Compress before deleting. |
| `rustfs_log_compression_algorithm` | `zstd` | `zstd` or `gzip`. |
| `rustfs_log_compressed_file_retention_days` | `30` | Delete archives older than N days; `0` = forever. |
| `rustfs_log_cleanup_interval_seconds` | `1800` | Cleanup task interval. |
| `rustfs_log_parallel_compress` | `true` | Work-stealing parallel compression. |
| `rustfs_log_parallel_workers` | `6` | Cleaner worker threads. |
| `rustfs_log_zstd_compression_level` | `8` | zstd level 1-21. |
| `rustfs_log_dry_run` | `false` | Report deletions without removing files. |

## FTP(S) gateway

RustFS can expose buckets over plain FTP or explicit FTPS (FTPES). Both
listeners are disabled by default. Authenticate with a RustFS access key as the
username and its secret key as the password; IAM policies are enforced per
operation. `RMD` deletes the bucket and all its objects recursively, and
rename/append operations are not supported. The standard RustFS release binary
includes the `ftps` compile-time feature, so no custom build is required.

> **Plain FTP is unencrypted.** It sends credentials and data in clear text and
> is for loopback or isolated test networks only. The role defaults
> `rustfs_ftp_address` to `127.0.0.1:8021` (upstream defaults to
> `0.0.0.0:8021`); do not expose it to untrusted networks.

For a loopback-only test listener:

```yaml
rustfs_ftp_enable: true
rustfs_ftp_address: "127.0.0.1:8021"
rustfs_ftp_passive_ports: "40000-40010"
```

### FTPS

Enable explicit FTPS with a CA-issued certificate pair:

```yaml
rustfs_ftps_enable: true
rustfs_ftps_address: "0.0.0.0:8022"
rustfs_ftps_passive_ports: "40000-40100"
# Only when clients connect through NAT or a load balancer:
# rustfs_ftps_external_ip: "storage.example.com"

# Holds rustfs_cert.pem + rustfs_key.pem (CA-issued or generated). When
# rustfs_ftps_self_signed is true the role also keeps the CSR here.
rustfs_ftps_certs_dir: /etc/rustfs/ftps-certs
rustfs_ftps_self_signed: false
```

The role creates the directory with mode `0700`, sets the private key to `0600`
and the certificate to `0644`, and verifies that the certificate is not expired
and that its public key matches the private key. Clients must use
**explicit FTP over TLS** (FTPES); implicit FTPS is not supported. Certificate
SANs must cover every hostname or IP address clients use.

For a **test-only** self-signed certificate:

```yaml
rustfs_ftps_enable: true
rustfs_ftps_self_signed: true
rustfs_ftps_self_signed_ip_sans:
  - 10.0.20.21
```

The role generates a 4096-bit RSA, SHA-256 certificate valid for 365 days with
`CA:false`, `serverAuth` EKU, key identifiers and SANs. The SAN list always
includes the common name, inventory/host/FQDN names, `localhost`, `127.0.0.1`
and the default IPv4 address; add any other names or addresses clients use. The
certificate is regenerated when it expires within
`rustfs_ftps_self_signed_renew_days` (default 30). Delete the files to force
regeneration after changing SAN settings.

Self-signed certificates are for testing and isolated internal use only. They
are not publicly trusted, and clients must explicitly trust the certificate. In
production, install a CA-issued pair and keep certificate verification enabled.
The private key has no passphrase because the systemd service must read it
unattended; the `0700` directory and `0600` key permissions are the protection.

Passive mode needs inbound TCP on the FTPS control port (8022 by default) and
on every port in `rustfs_ftps_passive_ports`; set `rustfs_ftps_external_ip`
when clients connect through NAT. The role's optional cluster firewall only
opens the S3/console ports to peers and does not cover FTP clients.

Test the listener and certificate with:

```
openssl s_client -connect node1:8022 -starttls ftp
```

A client session with `lftp`:

```
lftp -u <access-key> -e '
  set ftp:ssl-force true;
  set ftp:ssl-protect-data true;
  open ftp://storage.example.com:8022
'
```

For the self-signed test certificate only, add `set ssl:verify-certificate no`
to the session (never in production), or install the generated certificate in
the client trust store.
