# Ubuntu Servers

## `ubuntu-server` (`192.168.10.40`)

### System Profile

| Property | Value |
| --- | --- |
| Hostname | `ubuntu-server` |
| OS | Ubuntu 26.04.1 LTS (`resolute`), x86_64 |
| Kernel | `Linux 7.0.0-38-generic #38-Ubuntu SMP PREEMPT_DYNAMIC` |
| Virtualization | VMware (`VMware Virtual Platform`, firmware `6.00`) |
| vCPU | 4 |
| RAM / Swap | 3.3 GiB RAM (517 MiB used, 2.8 GiB available) / 4.0 GiB swap (0 B used) |

### Storage & Mounts

| Device | Size | Type | Mountpoint | Usage |
| --- | --- | --- | --- | --- |
| `/dev/sda1` | 1M | BIOS boot | — | — |
| `/dev/sda2` | 2G | `ext4` | `/boot` | 248M used / 1.6G avail (14%) |
| `/dev/mapper/ubuntu--vg-ubuntu--lv` (on `sda3` 58G) | 29G | `ext4` (LVM) | `/` | 7.3G used / 20G avail (28%) |
| `/dev/sdb1` | 20G | `ext4` | `/mnt/storage` | 2.1M used / 19G avail (1%) |
| `/dev/sr0` | 1G | `rom` | — | — |

### Network & DNS

| Interface | MAC | IPv4 | Gateway | DNS Servers |
| --- | --- | --- | --- | --- |
| `ens33` (`enp2s1`) | `00:0c:29:02:bd:d2` | `192.168.10.40/24` | `192.168.10.2` (static) | `192.168.10.10`, `8.8.8.8` |

> Netplan file `/etc/netplan/01-netcfg.yaml` returned `Permission denied` for the non-root SSH user.

### Listening Ports & Services

- **Listening sockets:**
  - TCP `0.0.0.0:22`, `[::]:22` (`ssh.service`)
  - TCP/UDP `127.0.0.53:53`, `127.0.0.54:53` (`systemd-resolved`)
  - UDP `127.0.0.1:323`, `[::1]:323` (`chrony`)
- **Notable running services (23 total):** `chrony`, `cron`, `dbus`, `fwupd`, `ModemManager`, `multipathd`, `open-vm-tools`, `rsyslog`, `ssh`, `systemd-networkd`, `systemd-resolved`, `unattended-upgrades`, `vgauth`
- **iSCSI sessions:** None active (`iscsiadm: No active sessions.`)
- **Docker:** Not installed (`docker: command not found`)
- **UFW firewall:** `TBD` (`sudo -n ufw status` requires password)

### Local Accounts & Groups

| Username | UID | GID | Shell | Groups |
| --- | --- | --- | --- | --- |
| `root` | `0` | `0` | `/bin/bash` | `root` |
| `emres2005` | `1000` | `1000` | `/bin/bash` | `sudo`, `adm` |
| `nobody` | `65534` | `65534` | `/usr/sbin/nologin` | — |