# Ansible role: Proxmox VE 9 on Debian 13 (ZFS on root)

Installs Proxmox VE 9 on a Debian 13 (Trixie) host that was prepared by [ansible-zfs_on_root](https://github.com/karigeo/ansible-zfs_on_root), following the official guide [Install Proxmox VE on Debian 13 Trixie](https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_13_Trixie).

On top of the plain package installation the role switches to the Proxmox kernel safely (ZFSBootMenu boots the kernels), removes the Debian kernels and `zfs-dkms`, writes `/etc/pve/storage.cfg`, and can configure pveproxy access, the apt repositories and the subscription nag.

## Requirements

- ansible-core >= 2.18, run with fact gathering enabled.
- Target: Debian 13 (Trixie) with ZFS root, as created by [ansible-zfs_on_root](https://github.com/karigeo/ansible-zfs_on_root). The role checks this and stops otherwise (Debian Trixie, `/` on ZFS, host name resolving to a non-loopback address in `/etc/hosts`).
- `pve_setup_storage_config` has to match the datasets and pools that the base role created (`rpool/data`, `/var/lib/vz`, optional LVM thin pool `pve/data`).
- Network access to `download.proxmox.com` and `enterprise.proxmox.com` (and `truenas.github.io` with `pve_setup_truenas_plugin`).

## What the role does

1. **Checks** (`01_checks.yml`): Debian Trixie, `/` is ZFS (the dataset is remembered as root dataset), the host name resolves to a non-loopback IP.
2. **Kernel** (`02_install_kernel.yml`): downloads the Proxmox archive keyring (sha256 verified), adds the installation repository, upgrades the system, optionally adds `pve_setup_kernel_cmdline_extra` to the ZFSBootMenu property `org.zfsbootmenu:commandline` of the root dataset, installs `proxmox-default-kernel` and the series of `pve_setup_kernel_series`, points ZFSBootMenu to that series (`kernel_pin.yml`, see [Opt-in kernel](#opt-in-kernel)), reboots if the running kernel is not a `-pve` kernel, asserts that the Proxmox kernel is running and optionally purges unused kernel series (`pve_setup_kernel_purge_unused`).
3. **Install** (`03_install_pve.yml`): preseeds postfix, purges `systemd-timesyncd`, installs `proxmox-ve postfix open-iscsi chrony`, replaces the installation repository with `pve-enterprise.sources`, `proxmox.sources` and `ceph.sources` (`repositories.yml`, disabled stanzas use `Enabled: no`; this also disables the enterprise repository that `pve-manager` installs, unless `pve_setup_repo_enterprise` is set), removes the Debian `linux-image-*` packages (only after the Proxmox kernel was verified), purges `zfs-dkms`, the Debian kernel headers and `/etc/dkms/zfs.conf` (`pve_setup_remove_zfs_dkms`), installs the Proxmox kernel headers (`pve_setup_kernel_headers`) and runs `apt autoremove`.
4. **TrueNAS plugin** (`04_truenas_plugin.yml`, `pve_setup_truenas_plugin`): adds the APT repository of the [TrueNAS Proxmox VE storage plugin](https://github.com/truenas/truenas-proxmox-plugin) (key sha256 verified), installs `truenas-proxmox-plugin` and `nvme-cli`, makes sure `truenas-plugin-broker` runs, loads `nvme_tcp` (also at boot) and creates `/etc/nvme/hostnqn` if missing. The package restarts the Proxmox VE daemons itself.
5. **storage.cfg** (`05_storage.yml`, `pve_setup_storage_manage`): one managed block per entry of `pve_setup_storage_config`.
6. **pveproxy** (`06_pveproxy.yml`, `pve_setup_pveproxy_manage`): writes `/etc/default/pveproxy` and restarts pveproxy.
7. **Post install** (`07_post_install.yml`, `pve_setup_post_install`): runs `apt dist-upgrade`, removes the subscription nag from the desktop and mobile Web UI (script `/usr/local/sbin/pve-setup-remove-nag`, run by an apt hook after every dpkg run) or, when disabled, removes script and hook and reinstalls the patched packages to restore the original files.
8. **HA services** (`08_ha_services.yml`, `pve_setup_ha_services_enabled`): disables and stops `pve-ha-lrm` and `pve-ha-crm` (fails if HA resources are configured) or enables and starts them. `corosync` is not touched.
9. **Network** (`09_network.yml`, `pve_setup_network_manage`): validates `ipv4` and writes `/etc/network/interfaces`, `/etc/resolv.conf` and `/etc/hosts` from the variables of ansible-zfs_on_root, see [Network](#network).
10. **Final** (`10_final.yml`): runs handlers, checks the kernel selection again (`kernel_pin.yml`), warns if the root password is expired or locked (the Web UI login as `root@pam` fails until it is changed with `passwd root`), takes the ZFS snapshot `<root dataset>@pve_setup-<date>`, asks for confirmation (`pve_setup_confirm_reboot`), reboots (`pve_setup_final_reboot`) and checks that the selected kernel series is running.

## Role variables

Defaults are in `defaults/main.yml`, the specification in `meta/argument_specs.yml`.

| Variable | Default | Description |
|---|---|---|
| `pve_setup_kernel_series` | `""` | Kernel series to boot: `"X.Y"` (e.g. an opt-in kernel), `"default"` or `""` (leave the kernel selection alone). See [Opt-in kernel](#opt-in-kernel). |
| `pve_setup_kernel_headers` | `false` | Install the Proxmox kernel headers for DKMS modules (`proxmox-headers-X.Y` for a series, else `proxmox-default-headers`). Needs `pve_setup_remove_zfs_dkms`, installed headers are never removed. |
| `pve_setup_kernel_purge_unused` | `false` | Purge kernels and headers of all series except the default, the selected and the running one. |
| `pve_setup_kernel_cmdline_extra` | `""` | Extra kernel command line tokens, e.g. `nomodeset i915.modeset=0`. Missing tokens are appended to `org.zfsbootmenu:commandline` of the root dataset, existing tokens are kept. |
| `pve_setup_remove_zfs_dkms` | `true` | Purge Debian `zfs-dkms`, Debian kernel headers and `/etc/dkms/zfs.conf`. |
| `pve_setup_postfix_mailer_type` | `"Local only"` | `Local only`, `Satellite system`, `Internet Site` or `No configuration`. |
| `pve_setup_postfix_relayhost` | `""` | Relay host, e.g. `[smtp.example.com]:587`. |
| `pve_setup_truenas_plugin` | `false` | Install the TrueNAS Proxmox VE storage plugin, see [TrueNAS storage](#truenas-storage). `false` skips it, an installed plugin is never removed. |
| `pve_setup_truenas_lvm_filter` | `true` | Add TrueNAS devices to the LVM `global_filter` (`truenas-plugin-lvm-filter`). `false` leaves the LVM config as it is. |
| `pve_setup_truenas_nvme_max_sectors_kb` | `1024` | `max_sectors_kb` of TrueNAS NVMe/TCP namespaces (udev rule, workaround for TrueNAS 25.10.x). `0` removes the rule. |
| `pve_setup_truenas_iscsid_settings` | `{}` | `key: value` settings for `/etc/iscsi/iscsid.conf`. |
| `pve_setup_storage_manage` | `true` | Write `/etc/pve/storage.cfg`. |
| `pve_setup_storage_config` | `local` (dir), `local-zfs` (zfspool `rpool/data`) | List of storages, every key besides `name` and `type` is written as `key value`. Example for the LVM thin pool is in `defaults/main.yml`. |
| `pve_setup_pveproxy_manage` | `false` | Manage `/etc/default/pveproxy`. |
| `pve_setup_pveproxy_allow_from` | `"all"` | `ALLOW_FROM`. |
| `pve_setup_pveproxy_deny_from` | `""` | `DENY_FROM`. |
| `pve_setup_pveproxy_policy` | `"allow"` | `POLICY` (`allow` or `deny`). |
| `pve_setup_post_install` | `true` | Run the post install steps (upgrade, subscription nag). The repository files are written in any case. |
| `pve_setup_repo_enterprise` | `false` | Enable the pve-enterprise repository. |
| `pve_setup_repo_no_subscription` | `true` | Enable the pve-no-subscription repository. |
| `pve_setup_repo_test` | `false` | Enable the pve-test repository. |
| `pve_setup_ceph_repo` | `false` | Enable the Ceph repositories matching the repository switches above. |
| `pve_setup_ceph_release` | `ceph-tentacle` | Ceph release in the repository URLs. |
| `pve_setup_remove_subscription_nag` | `true` | Remove the subscription dialog from the desktop and mobile Web UI (an apt hook re-applies the patch after package updates). `false` removes the hook and restores the original files by reinstalling `proxmox-widget-toolkit` and `pve-yew-mobile-gui`. |
| `pve_setup_ha_services_enabled` | `false` | Enable `pve-ha-crm` and `pve-ha-lrm`. They are only needed for High Availability; when `false` they are disabled and stopped and the role fails if HA resources are configured. Set `true` on all nodes before using HA. `corosync` is not touched. |
| `pve_setup_network_manage` | `false` | Write `/etc/network/interfaces`, `/etc/resolv.conf` and `/etc/hosts` from `ipv4`, `host_name` and `domain_name`. |
| `pve_setup_network_apply` | `reboot` | `reboot`: the final reboot applies a changed network configuration. `reload`: also run `ifreload -a`, see [Network](#network). |
| `ipv4` | none | Network configuration of ansible-zfs_on_root (same name, same structure). Needed with `pve_setup_network_manage`. |
| `host_name` / `domain_name` | current host name / `localdomain` | Names for `/etc/hosts`, as in ansible-zfs_on_root. |
| `pve_setup_final_reboot` | `true` | Reboot at the end. |
| `pve_setup_confirm_reboot` | `true` | Ask for ENTER before the final reboot, `false` for unattended runs. |

## Migration from the old variable names

This is a breaking change. Positive switches replace the old negated ones.

| Old | New |
|---|---|
| `debug` | removed (use `-v`) |
| `distro_release` | removed (taken from facts, Trixie only) |
| `define_storage_locations` | `pve_setup_storage_manage` |
| `storage_config` | `pve_setup_storage_config` |
| `config_pveproxy_access` | `pve_setup_pveproxy_manage` |
| `pveproxy_access.allow` / `.deny` / `.policy` | `pve_setup_pveproxy_allow_from` / `_deny_from` / `_policy` |
| `skip_post_install_config` | `pve_setup_post_install` (inverted) |
| `post_install_correct_sources` | removed (always done) |
| `post_install_disable_erepo` | `pve_setup_repo_enterprise` (inverted) |
| `post_install_enable_nsrepo` | `pve_setup_repo_no_subscription` |
| `post_install_disable_subnag` | `pve_setup_remove_subscription_nag` (inverted) |
| `post_install_disable_pvetestrepo` | `pve_setup_repo_test` (inverted) |
| `post_install_disable_ceph` | `pve_setup_ceph_repo` (inverted) |
| `root_pool_name` / `root_dataset_name` | removed (detected from `findmnt`) |

## Opt-in kernel

Proxmox offers newer kernels as opt-in series (`proxmox-kernel-X.Y`) next to the default one. Select one with:

```yaml
pve_setup_kernel_series: "7.3"   # quoted: 6.10 without quotes is the number 6.1
```

The series has to be available in an enabled repository. New opt-in kernels are published to the test and no-subscription repositories first.

ZFSBootMenu boots the highest kernel version in `/boot`. The role sets the property `org.zfsbootmenu:kernel` of the root dataset only if that would not be the selected series (an older series, or going back), and removes it as soon as it is no longer needed. With a non-empty `pve_setup_kernel_series` the role owns this property and overwrites manual values. `proxmox-boot-tool kernel pin` has no effect on these hosts.

On a new installation the host boots the selected series right away. On an installed Proxmox VE host the switch happens at the final reboot.

**DKMS modules** (e.g. NVIDIA) need the headers of the kernel: set `pve_setup_kernel_headers: true`. ZFS comes prebuilt with the Proxmox kernels. Check that your modules support a new series before selecting it.

**Going back:** set `pve_setup_kernel_series: "default"`. The role points ZFSBootMenu to the default series and reboots into it. The opt-in kernel stays installed.

**Removing series:** `pve_setup_kernel_purge_unused: true` purges all series except the default, the selected and the running one, including series installed by hand. The running series is never purged, so removing an opt-in kernel after going back takes two runs: the first one reboots into the default series, the second one purges the opt-in series and removes the property. `apt autoremove` handles old builds within a series.

**If a kernel does not boot:** open ZFSBootMenu (console or dropbear), press `Ctrl+K` on the boot environment and boot another kernel. Then set `pve_setup_kernel_series: "default"` and run the role again.

## Network

With `pve_setup_network_manage: true` the role takes over the network configuration of [ansible-zfs_on_root](https://github.com/karigeo/ansible-zfs_on_root): it reads the **same variables** (`ipv4`, `host_name`, `domain_name`), so the host_vars file keeps one network block and a change is made by editing it and rerunning this role. The structure of `ipv4` (interfaces, bonds, bridges, VLANs, MTU, routes, extra addresses, bridge port options, DNS) is documented in the base role under *Network* in `docs/computer-config-settings.md`. The role validates it with the same checks, then writes:

- `/etc/network/interfaces` (previous version kept as `interfaces.<id>.<date>~`),
- `/etc/resolv.conf`,
- `/etc/hosts` (first static address of the bridges, bonds and interfaces for `<host_name>.<domain_name>`; pveproxy is restarted so its certificate follows).

`templates/interfaces.j2` is a copy of the template of ansible-zfs_on_root: keep both in sync. `ipv4` has no default here and replaces the whole dictionary, so list everything, as in the base role.

`pve_setup_network_apply` decides how a change gets applied:

- `reboot` (default): the files are written and the final reboot applies them. With `pve_setup_final_reboot: false` the change stays pending (the role warns).
- `reload`: additionally runs `ifreload -a`, like *Apply Configuration* in the Web UI. **Use with care on remote hosts:** changing the management address or bridge ports can cut the SSH session in the middle of the run, and some changes (bond mode, removed bridge ports) are not applied cleanly without a reboot.

Do not change the management address of a node that is part of a cluster with this role; corosync and the cluster node data would have to be changed as well. `/etc/pve` is not touched.

## TrueNAS storage

With `pve_setup_truenas_plugin: true` the role installs the official [TrueNAS Proxmox VE storage plugin](https://github.com/truenas/truenas-proxmox-plugin) from its APT repository (stable releases; later updates come with the `apt dist-upgrade` of the post install step). In a cluster enable it on all nodes.

The role prepares the host for both transports: `open-iscsi` and `multipath-tools` come as package dependencies, `nvme-cli` is installed, `nvme_tcp` is loaded now and at boot (`/etc/modules-load.d/truenas-nvme-tcp.conf`), and `/etc/nvme/hostnqn` is generated if missing.

TrueNAS storages are entries of `pve_setup_storage_config` with `type: truenasplugin` and the keys of the plugin (all options: [Configuration](https://github.com/truenas/truenas-proxmox-plugin/blob/main/wiki/Configuration.md)):

```yaml
pve_setup_truenas_plugin: true
pve_setup_storage_config:
  - name: local
    type: dir
    path: /var/lib/vz
    content: iso,vztmpl,backup
    shared: 0
  - name: local-zfs
    type: zfspool
    pool: rpool/data
    content: images,rootdir
    sparse: 1
  - name: truenas-iscsi
    type: truenasplugin
    tn_api_host: 192.168.100.20
    tn_api_key: "{{ vault_truenas_api_key }}"
    tn_dataset: tank/proxmox
    tn_target_iqn: iqn.2005-10.org.freenas.ctl:proxmox
    tn_discovery_portal: 192.168.100.20:3260
    content: images
    shared: 1
  - name: truenas-nvme
    type: truenasplugin
    tn_api_host: 192.168.100.20
    tn_api_key: "{{ vault_truenas_api_key }}"
    tn_transport_mode: nvme-tcp
    tn_dataset: tank/proxmox-nvme
    tn_subsystem_nqn: nqn.2005-10.org.freenas.ctl:proxmox-nvme
    tn_discovery_portal: 192.168.100.20:4420
    content: images
    shared: 1
```

Before anything is installed the role checks every `truenasplugin` entry: `pve_setup_truenas_plugin` must be `true`, `tn_api_host`, `tn_api_key`, `tn_dataset` and `tn_discovery_portal` (`host:port`, IPv6 in brackets) must be set, `tn_transport_mode` is `iscsi` (default) or `nvme-tcp`, and `tn_target_iqn` (iSCSI) or `tn_subsystem_nqn` (NVMe/TCP) must be given. `tn_transport_mode` and `tn_subsystem_nqn` cannot be changed once the storage is in use.

Optional host tuning (only with `pve_setup_truenas_plugin`):

- `pve_setup_truenas_lvm_filter`: runs the plugin's `truenas-plugin-lvm-filter --install` (and `pvscan --cache`) when its `--status` reports a filter as not active, so the host's LVM does not activate volume groups inside guest disks on TrueNAS LUNs and namespaces. The tool needs an existing `global_filter` line; `false` leaves the LVM configuration alone, undo with `truenas-plugin-lvm-filter --uninstall`.
- `pve_setup_truenas_nvme_max_sectors_kb`: udev rule `/etc/udev/rules.d/60-nvme-tcp-max-sectors.rules` against I/O errors (`err -5`) of large transfers with TrueNAS 25.10.x and 26.0 beta (plugin's Known Limitations). Applied with `udevadm trigger` at the end of the run.
- `pve_setup_truenas_iscsid_settings`: lines in `/etc/iscsi/iscsid.conf`, then `iscsid` is restarted if it runs. For TrueNAS HA pairs the plugin recommends:

  ```yaml
  pve_setup_truenas_iscsid_settings:
    node.session.timeo.replacement_timeout: 280
    node.conn[0].timeo.noop_out_interval: 15
    node.conn[0].timeo.noop_out_timeout: 30
  ```

  `node.*` values are copied into a node record when the target is discovered; records that exist keep their values until they are rediscovered or updated with `iscsiadm -m node -o update`.

Notes:

- The plugin keeps the API key (and CHAP/DH-CHAP secrets) in plain text in `/etc/pve/storage.cfg`, which is replicated to all cluster nodes. The role writes these blocks without log and diff output; keep the key in Ansible Vault.
- `content: images` is for VM disks; for containers (`rootdir`) see the plugin's [LXC notes](https://github.com/truenas/truenas-proxmox-plugin/blob/main/wiki/LXC-Setup.md).
- TrueNAS 25.10 or later. The TrueNAS side is not set up by the role: for iSCSI the iSCSI service, a target and a portal; for NVMe/TCP the NVMe-oF target service (the plugin creates the subsystem); and a user with an API key and the privileges listed in the plugin's [API permissions](https://github.com/truenas/truenas-proxmox-plugin/blob/main/wiki/API-Permissions.md). The plugin creates the zvols, extents and namespaces itself.
- Removing an entry from `pve_setup_storage_config` does not remove it from `storage.cfg` (as for all storages): delete the block including its `ANSIBLE MANAGED BLOCK FOR <name>` markers by hand.

## Example playbook

```yaml
- hosts: pve
  roles:
    - role: ansible_proxmox-setup
      vars:
        pve_setup_kernel_cmdline_extra: "nomodeset i915.modeset=0"
        pve_setup_pveproxy_manage: true
        pve_setup_pveproxy_allow_from: "192.168.1.0/24"
        pve_setup_pveproxy_policy: deny
        pve_setup_confirm_reboot: false
```

## Rerun behaviour

The role is safe to run again. The keyring is only downloaded if missing, the installation repository is only written while `proxmox-ve` is not installed (afterwards the repository files are written on every run, so a run that stopped in between is repaired), the reboot into the Proxmox kernel only happens if a non-`-pve` kernel is running, and package, file, storage and kernel command line tasks only change what differs. The subscription nag script runs again only if a deployed file changed or a UI file is not patched. The HA step fails while HA resources are configured and `pve_setup_ha_services_enabled` is `false`. Each run takes a new ZFS snapshot `@pve_setup-<date>` and reboots at the end; set `pve_setup_final_reboot: false` to skip the reboot on reruns.

## Notes

- `/etc/pve` is the Proxmox cluster file system (FUSE): `storage.cfg` is written without backup files.
- `/etc/network/interfaces`, `/etc/resolv.conf` and `/etc/hosts` are only touched with `pve_setup_network_manage: true`, otherwise the base role's files stay.
- After the final reboot the Web UI is at `https://<host>:8006` (user `root`, realm Linux PAM). ansible-zfs_on_root expires the root password, so change it with `passwd root` (console or SSH) before the first login; the role warns while it is still expired. It does not set the password itself.
