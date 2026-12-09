# CLAUDE.md

Guidance for Claude Code (and other agents) working on this repository.

## What This Is

An Ansible role that installs Proxmox VE 9 on Debian 13 (Trixie) by the official "Install Proxmox VE on Debian 13 Trixie" route. It is meant to run on top of the sibling role `../ansible-zfs_on_root` (ZFS root `rpool/ROOT/pve-1`, ZFSBootMenu, static IP in `/etc/hosts`, datasets `rpool/data`, `var/lib/vz`, optional LVM thin pool `pve/data`). Trixie and PVE 9 only. The role is re-runnable, but not a general configuration management role for PVE.

## Running the Role

`playbook.yml`, `inventory.yml`, `ansible.cfg` and secrets are gitignored (local per deployment).

```bash
ansible-playbook -i inventory.yml ./playbook.yml -l <host>
ansible-playbook -i inventory.yml ./playbook.yml -l <host> -e '{pve_setup_confirm_reboot: false}'
```

Requirements: ansible-core >= 2.18, fact gathering enabled (the role uses `ansible_facts`).

There are no unit tests. Local checks:

- `ansible-lint --offline -p .` (line-length warnings are acceptable)
- `ansible-playbook -i localhost, --syntax-check` on a scratch playbook that applies the role (all task files are imported statically, so the whole role is parsed)
- Render the templates with a scratch playbook against `localhost` (`vars_files` for `vars/main.yml` and `defaults/main.yml`, fake `ansible_facts: {distribution_release: trixie}`)

Real verification needs a VM installed by ansible-zfs_on_root (its `tests/vm/` harness can produce one). Expected: the first run reboots into the `-pve` kernel; a second run changes nothing except the snapshot and the final reboot.

## Architecture

`tasks/main.yml` imports the numbered files in order (`ansible.builtin.import_tasks`, static, so tags work); `04`-`06` are gated by `pve_setup_storage_manage`, `pve_setup_pveproxy_manage` and `pve_setup_post_install`; `07` and `08` always run.

- `01_checks.yml`: Debian trixie, `/` is ZFS (sets `pve_setup_root_dataset` from `findmnt -no FSTYPE,SOURCE /`), `hostname --ip-address` has a non-loopback address.
- `02_install_kernel.yml`: keyring (downloaded only if missing), installation repo (only while `proxmox-ve` is not installed), upgrade, optional ZBM kernel command line, `proxmox-default-kernel`, reboot only if the kernel is not `-pve`, assert `-pve`.
- `03_install_pve.yml`: postfix preseed, `proxmox-ve` etc., removal of Debian `linux-image-*` (without `pve`) after asserting the `-pve` kernel runs, zfs-dkms/headers cleanup, autoremove. Package lists come from `package_facts`, so only installed packages are passed to apt.
- `04_storage.yml`, `05_pveproxy.yml` (handler `Restart pveproxy`), `06_post_install.yml` (final repo files, upgrade, nag removal for desktop and mobile UI), `07_ha_services.yml` (enable or disable `pve-ha-crm`/`pve-ha-lrm`, always imported, fails if HA resources exist while disabling), `08_final.yml` (handlers, snapshot `@pve_setup-<date>`, pause, reboot).

### Reboot and kernel safety

ZFSBootMenu offers the Debian kernel as fallback only as long as it is installed. Therefore the Debian kernels are removed only after a reboot proved that the `-pve` kernel boots, and never if the assert fails. The kernel command line lives in the ZFS property `org.zfsbootmenu:commandline` (not GRUB); `pve_setup_kernel_cmdline_extra` appends missing tokens to the root dataset's value and must run before the first reboot into the Proxmox kernel.

## Gotchas

- `/etc/pve` is pmxcfs (FUSE): no `backup`, `chmod`/`chown` there. The `etc-pve` dataset of the base role lies under the mount.
- ifupdown2 replaces ifupdown while `proxmox-ve` is installed; the bridge `vmbr0` is created by the base role (`ipv4.bridges`).
- The base role's apt hook snapshots the root dataset (`@apt_<date>`) before every apt/dpkg run.
- The base role writes `debian.sources` and `/etc/hosts`; this role does not touch them.
- After `proxmox-ve` the package `proxmox-archive-keyring` owns `/usr/share/keyrings/proxmox-archive-keyring.gpg`: never re-download it unconditionally (checksum would fail on a later version).
- The repository files are always written (also `ceph.sources`), so enterprise sources that the PVE packages may create are overwritten with `Enabled: no`. With `pve_setup_post_install: false` such files stay as the packages left them (enterprise repos without subscription make `apt update` fail with 401). Not yet verified on a VM which files `proxmox-ve` creates.
- The apt hook `no-nag-script` calls `/usr/local/sbin/pve-setup-remove-nag || true`, so it never fails apt. The script is idempotent (marker `NoMoreNagging`) and also run by Ansible.
- The mobile UI patch (snippet in `files/`) depends on the `level` field of `/api2/json/nodes`; re-check it after major PVE UI updates.
- Never touch `corosync`: disabling it breaks nodes that later join a cluster. Only the HA services are toggled.
- `command` has no pipes/redirects; every `command`/`shell` needs `changed_when`.

## Conventions

- FQCN module names, `ansible_facts['...']`, all public variables prefixed `pve_setup_`, internal constants in `vars/main.yml`.
- `changed_when` on every `command`/`shell`, quoted file modes (`'0644'`), `true`/`false` booleans, no commented-out code.
- Keep `README.md`, `defaults/main.yml` and `meta/argument_specs.yml` in sync when adding or changing a variable.
- Commit messages: short imperative subject, body explaining why.

## Proposals / open items

- `vmbr0` is handled by the base role's `ipv4.bridges`; verify the combination on a VM via the base role's `tests/vm` harness.
