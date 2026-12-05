# Development

## Testing and CI

```bash
# Lint (production profile) and YAML style
ansible-lint
yamllint .

# Syntax check of the reference playbook
ansible-playbook --syntax-check -i tests/inventory tests/install_rustfs.yml

# Create/start the three Lima test VMs and refresh tests/inventory/hosts.yml
tests/create_lima_vms.sh

# Stop/delete the VMs and remove the generated inventory
tests/cleanup_lima_vms.sh --yes

# Multi-node deployment (needs the Lima nodes and credentials in the env)
export RUSTFS_ACCESS_KEY=... RUSTFS_SECRET_KEY=... RUSTFS_RPC_SECRET=...
ansible-playbook -i tests/inventory tests/install_rustfs.yml
```

`tests/create_lima_vms.sh` creates three Ubuntu 26.04 instances named `node1`,
`node2` and `node3` on Lima's `lima:shared` network, sets their hostnames and
`/etc/hosts` entries, then writes their addresses and SSH settings to
`tests/inventory/hosts.yml`. It requires Lima >= 2.3 on Linux (QEMU) and the
`limactl sudoers` setup described in the
[Lima managed-network documentation](https://lima-vm.io/docs/config/network/managed/linux/).

Tear the test cluster down with:

```sh
tests/cleanup_lima_vms.sh          # asks for confirmation
tests/cleanup_lima_vms.sh --yes    # unattended
```

The cleanup script targets `node1`–`node3` by default, stops and deletes the
instances, and removes the generated inventory when it carries the
`create_lima_vms.sh` marker. Use `--keep-inventory` to retain the file.

The same checks run in `.pre-commit-config.yaml` and in the GitHub Actions
workflow (`.github/workflows/ci.yml`).

The reference playbook lives in [`tests/install_rustfs.yml`](../tests/install_rustfs.yml)
and resolves the role through the `tests/roles/rustfs` symlink, so no Galaxy
install is needed. Idempotency is verified by running the play twice and
expecting `changed=0` on the second run.

> **Molecule is intentionally not configured.** The role needs a multi-node
> cluster, XFS-formatted data disks and a running systemd, none of which a
> default Molecule container scenario provides. Testing is done against the
> Lima cluster above; the lint/syntax layers run in CI.
