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

`tasks/main.yml` imports the numbered files in order (`ansible.builtin.import_tasks`, static, so tags work); `04`-`07` and `09` are gated by `pve_setup_truenas_plugin`, `pve_setup_storage_manage`, `pve_setup_pveproxy_manage`, `pve_setup_post_install` and `pve_setup_network_manage`; `08` and `10` always run.

- `01_checks.yml`: Debian trixie, `/` is ZFS (sets `pve_setup_root_dataset` from `findmnt -no FSTYPE,SOURCE /`), `hostname --ip-address` has a non-loopback address.
- `02_install_kernel.yml`: keyring (downloaded only if missing), installation repo (only while `proxmox-ve` is not installed), upgrade, optional ZBM kernel command line, `proxmox-default-kernel`, optional series of `pve_setup_kernel_series`, `kernel_pin.yml`, reboot only if the kernel is not `-pve`, assert `-pve`, optional purge of unused kernel series (never the running one).
- `kernel_pin.yml` (imported by `02` and `10`): sets or removes `org.zfsbootmenu:kernel` on the root dataset.
- `03_install_pve.yml`: postfix preseed, `proxmox-ve` etc., `repositories.yml` (removes the install repo, writes the final repo files, `apt update` on change; also imported by `02` when `proxmox-ve` is installed), removal of Debian `linux-image-*` (without `pve`) after asserting the `-pve` kernel runs, zfs-dkms/headers cleanup, optional Proxmox kernel headers (after the cleanup, else DKMS builds Debian's ZFS module against them), autoremove. Package lists come from `package_facts`, so only installed packages are passed to apt.
- `04_truenas_plugin.yml` (optional): TrueNAS plugin APT repo (key `get_url` with checksum), `truenas-proxmox-plugin` + `nvme-cli`, broker service, `nvme_tcp` module, `/etc/nvme/hostnqn`, optional LVM filter (plugin tool `truenas-plugin-lvm-filter`), udev rule for `max_sectors_kb` (handler `Reload udev rules`) and `iscsid.conf` lines (handler `Restart iscsid`, `try-restart`). Runs before `05` so `truenasplugin` storages are only written once the plugin is there.
- `05_storage.yml`, `06_pveproxy.yml` (handler `Restart pveproxy`), `07_post_install.yml` (upgrade, nag removal for desktop and mobile UI), `08_ha_services.yml` (enable or disable `pve-ha-crm`/`pve-ha-lrm`, always imported, fails if HA resources exist while disabling), `09_network.yml` (optional: validates `ipv4`, writes `/etc/network/interfaces`, `/etc/resolv.conf`, `/etc/hosts`; handler `Reload network configuration` runs `ifreload -a` only with `pve_setup_network_apply: reload`), `10_final.yml` (handlers, `kernel_pin.yml`, warning if the root password is expired or locked, snapshot `@pve_setup-<date>`, pause, reboot).

### Reboot and kernel safety

ZFSBootMenu offers the Debian kernel as fallback only as long as it is installed. Therefore the Debian kernels are removed only after a reboot proved that the `-pve` kernel boots, and never if the assert fails. The kernel command line lives in the ZFS property `org.zfsbootmenu:commandline` (not GRUB); `pve_setup_kernel_cmdline_extra` appends missing tokens to the root dataset's value and must run before the first reboot into the Proxmox kernel.

ZFSBootMenu (v3.1.0) boots the highest version in `/boot` (`sort -V`), or the highest kernel matching the regex in `org.zfsbootmenu:kernel`. `proxmox-boot-tool kernel pin` has no effect. A new series on an installed PVE host is booted by the final reboot only, there is no extra reboot in the middle of the run.

## Gotchas

- `/etc/pve` is pmxcfs (FUSE): no `backup`, and `chmod`/`chown` fail with EPERM unless they match what pmxcfs sets (0640 root:www-data, 0600 for `priv/`). Ansible's atomic replace therefore fails there: write with `unsafe_writes: true`, and create a missing file with a shell redirect first, since `atomic_move` always chmods a file it creates (seen on pmxnode01 with ansible-core 2.22). The `etc-pve` dataset of the base role lies under the mount.
- ifupdown2 replaces ifupdown while `proxmox-ve` is installed; the bridge `vmbr0` is created by the base role (`ipv4.bridges`) and, with `pve_setup_network_manage`, kept by `09_network.yml`.
- The base role's apt hook snapshots the root dataset (`@apt_<date>`) before every apt/dpkg run.
- The base role writes `debian.sources`; this role does not touch it. `/etc/network/interfaces`, `/etc/resolv.conf` and `/etc/hosts` are written by this role only with `pve_setup_network_manage: true`, from the base role's variables `ipv4`, `host_name`, `domain_name`; `interfaces.j2`, the validation in `09_network.yml` and the `pve_setup_network_stanzas`/`pve_setup_dns_servers` vars are copies from `../ansible-zfs_on_root`: keep them in sync when the base role changes.
- After `proxmox-ve` the package `proxmox-archive-keyring` owns `/usr/share/keyrings/proxmox-archive-keyring.gpg`: never re-download it unconditionally (checksum would fail on a later version).
- `pve-manager` ships an enabled `pve-enterprise.sources` (conffile, no `Enabled:` line; seen on pmxnode01, no `ceph.sources`). Without a subscription every `apt update` fails with 401 until `repositories.yml` rewrites it, so that runs right after `proxmox-ve` is installed (before `04`, whose apt task updates the cache) and, independent of `pve_setup_post_install`, on every rerun in `02`.
- The apt hook `no-nag-script` calls `/usr/local/sbin/pve-setup-remove-nag || true`, so it never fails apt. The script is idempotent (marker `NoMoreNagging`) and also run by Ansible.
- The mobile UI patch (snippet in `files/`) depends on the `level` field of `/api2/json/nodes`; re-check it after major PVE UI updates.
- TrueNAS plugin: its postinst starts `truenas-plugin-broker` and restarts `pvedaemon`, `pvestatd`, `pvescheduler` and (deferred by 10 s via `systemd-run`) `pveproxy`; the HA units only via `try-restart`, so disabled HA stays off. No restart handler needed. Its repo key (`/etc/apt/keyrings/truenas-proxmox-plugin.gpg`) is binary OpenPGP and not package-owned, so the checksum-verified download runs every time; a rotated key fails the run until `pve_setup_truenas_key_sha256` is updated. `pve_setup_truenas_plugin: false` never uninstalls.
- The base role runs `passwd --expire root` (shadow field 3 = 0). On pmxnode01 the Web UI login `root@pam` failed while it was still expired (PAM logged a password mismatch; whether PVE also refuses an expired but correct password is not verified). `10_final.yml` only warns (never print or register the hash, the check reads field 3 and the lock state).
- Never touch `corosync`: disabling it breaks nodes that later join a cluster. Only the HA services are toggled.
- `command` has no pipes/redirects; every `command`/`shell` needs `changed_when`.

## Conventions

- FQCN module names, `ansible_facts['...']`, all public variables prefixed `pve_setup_`, internal constants in `vars/main.yml`. Exception: `ipv4`, `host_name` and `domain_name` keep the names of ansible-zfs_on_root on purpose (one network block in host_vars for both roles).
- `changed_when` on every `command`/`shell`, quoted file modes (`'0644'`), `true`/`false` booleans, no commented-out code.
- Keep `README.md`, `defaults/main.yml` and `meta/argument_specs.yml` in sync when adding or changing a variable.
- Commit messages: short imperative subject, body explaining why.

## Proposals / open items

- `pve_setup_kernel_series` is not yet verified on a VM: fresh install with an opt-in series (no property set), second run without changes, going back with `"default"` (property set, default kernel boots), an older series such as `"6.14"`, `pve_setup_kernel_headers: true`, and `pve_setup_kernel_purge_unused` (two runs after going back).
- The TrueNAS plugin (`04_truenas_plugin.yml`, `pve_setup_truenas_plugin`) is partly verified on pmxnode01 (2026-12-12): package install and `truenas-plugin-broker` work, the Debian-installed PVE has a `global_filter` line and `--status` prints `NOT active`, `nvme-cli` creates `/etc/nvme/hostnqn` and `hostid` itself. Still open: `--install` of the LVM filter, a second run without changes, and `pvesm status` with an iSCSI and an NVMe/TCP storage against TrueNAS 25.10.
- `{{ ansible_managed }}` is only defined in `template`, not in task arguments such as `copy: content:`; there the role writes the literal `# Ansible managed (ansible_proxmox-setup)`.
- `09_network.yml` is not yet verified on a VM (base role's `tests/vm` harness): unchanged `ipv4` must leave the three files untouched, `ifreload -a` with a changed config, whether `ifup --syntax-check -a -i %s` works as `validate:`, and that the pveproxy restart renews the certificate after an address change in `/etc/hosts`.
