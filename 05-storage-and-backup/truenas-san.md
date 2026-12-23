# TrueNAS SAN

## System Overview

| Property | Value |
| --- | --- |
| Hostname | `truenas` (`truenas.domain.local`) |
| Version | TrueNAS `25.10.0.1` |
| CPU | 2 vCPU (`AMD Ryzen 7 7840HS w/ Radeon 780M Graphics`) |
| RAM | ~1.89 GiB (2,029,993,984 bytes) |
| Management Interface | `ens33` — `192.168.10.30/24` (MAC `00:0c:29:a9:7b:fe`, `LINK_STATE_UP`) |
| Gateway / DNS | Gateway `192.168.10.2` / DNS `192.168.10.10` |
| Active Directory | Domain users (`administrator`, `guest`, `krbtgt`, `zeki.dizinci`, `mustafa.yedekci`) visible via `user.query` (`activedirectory.config` method unavailable on this version) |
| Enabled/Running Services | `cifs` (`RUNNING`), `iscsitarget` (`RUNNING`), `ssh` (`RUNNING`) |

## ZFS Pool: `DiskHavuzu`

| Property | Value |
| --- | --- |
| Status / Health | `ONLINE` / `Healthy: true` |
| Topology | `raidz1-0` (`RAIDZ1`) across `sdb` (`sdb1`), `sdc` (`sdc1`), `sdd` (`sdd1`) — 0 read/write/checksum errors |
| Raw Capacity | 59 GiB total / 225.45 MiB allocated / 58.78 GiB free |

## Datasets & Zvols

| Name | Type | Mountpoint | Used | Available | Compression |
| --- | --- | --- | --- | --- | --- |
| `DiskHavuzu` | `FILESYSTEM` | `/mnt/DiskHavuzu` | 10.3 GiB | 27.77 GiB | `LZ4` |
| `DiskHavuzu/SMB_dataset0` | `FILESYSTEM` | `/mnt/DiskHavuzu/SMB_dataset0` | 325.02 KiB | 27.77 GiB | `LZ4` |
| `DiskHavuzu/san-target` | `VOLUME` | — | 10.16 GiB | 37.93 GiB | `ZSTD` |
| `DiskHavuzu/huge_zvol` | `VOLUME` | — | 136.19 MiB | 27.77 GiB | `LZ4` |

## Shares

### SMB Shares

| Name | Path | Enabled | Purpose | Comment |
| --- | --- | --- | --- | --- |
| `SMB_dataset0` | `/mnt/DiskHavuzu/SMB_dataset0` | `true` | `DEFAULT_SHARE` | — |

### NFS Shares

None configured (`sharing.nfs.query` returned empty).