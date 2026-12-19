# RustFS Installation

Installs [RustFS](https://rustfs.com) 1.1.0 - a high-performance, S3-compatible,
distributed object storage server - on Ubuntu 24.04 virtual machines, managed
by `systemd`. Supports air-gapped deployments, applies OS kernel tuning, installs
the required standard tools and enables the opt-in `io_uring` read backend plus
the RustFS 1.1.0 performance defaults (see [Configuration](docs/configuration.md)).

## Requirements

- Ansible on the control node with the `ansible.posix` and `community.crypto`
  collections: `ansible-galaxy collection install -r requirements.yml`.
- Ubuntu 24.04 LTS targets with `systemd`. Linux 5.10 or later is recommended
  for the optional `io_uring` read backend.
- Dedicated data disks formatted XFS, mounted in JBOD mode at the paths in
  `rustfs_datadirs`. The role creates directories but does not format or mount
  disks - see [Disk preparation](docs/operations.md#disk-preparation).
- Resolvable, sequential hostnames matching the `{x...y}` expansion in
  `rustfs_volumes`, time sync across all nodes, and at least **4 nodes per
  storage pool** for production.

## Quickstart

### 1. Create the inventory

```yaml
all:
  children:
    rustfs_cluster:
      hosts:
        node1:
          ansible_host: 10.0.20.21
        node2:
          ansible_host: 10.0.20.22
        node3:
          ansible_host: 10.0.20.23
        node4:
          ansible_host: 10.0.20.24
      vars:
        ansible_user: ubuntu
```

### 2. Create the playbook

`rustfs_access_key` and `rustfs_secret_key` have no defaults and must be
supplied from a vault, the environment, or `-e`.

```yaml
- name: Deploy RustFS
  hosts: rustfs_cluster
  roles:
    - role: rustfs
      vars:
        rustfs_access_key: "{{ vault_rustfs_access_key }}"
        rustfs_secret_key: "{{ vault_rustfs_secret_key }}"
        rustfs_rpc_secret: "{{ vault_rustfs_rpc_secret }}"
        rustfs_volumes:
          - "http://node{1...4}:9000/data/rustfs{0...3}"
        rustfs_datadirs:
          - /data/rustfs0
          - /data/rustfs1
          - /data/rustfs2
          - /data/rustfs3
```

### 3. Run the playbook

```bash
ansible-playbook -i inventory/hosts.yml deploy-rustfs.yml
```

> **Note:** RustFS forbids rolling restarts. Run the play against the whole
> cluster at once (no `serial`) so every node restarts together. Use `--limit`
> only when adding a new storage pool.
>
> **Upgrading to 1.1.0:** every storage pool must use the same erasure set
> width. RustFS 1.1.0 refuses to start when pools have different drives-per-set
> widths (for example four and six). Check the layout before upgrading; stay on
> 1.0.7 if the pools differ. See [Upgrading to 1.1.0](docs/operations.md#upgrading-to-110).

## Documentation

- [Configuration](docs/configuration.md) - role variables, kernel/log tuning and FTP(S).
- [Operations](docs/operations.md) - checklists, disk preparation, air-gapped installs and upgrades.
- [Troubleshooting](docs/troubleshooting.md)
- [Development](docs/development.md) - linting, syntax checks and the Lima test cluster.
- [Changelog](docs/CHANGELOG.md) - release notes and configuration changes.
- [License](LICENSE)

BSD licensed. Created for the vhkt automation repository.
