# Host Hardware & VMware Workstation Inventory

## Physical Host Specifications

| Property | Value |
| --- | --- |
| Model | HP Victus by HP Gaming Laptop 16-s0xxx |
| OS | Microsoft Windows 11 Pro (`10.0.26300`, Build `26300`, 64-bit) |
| CPU | AMD Ryzen 7 7840HS w/ Radeon 780M Graphics (8 cores / 16 threads, max 3801 MHz) |
| RAM | 15.29 GiB total (0.84 GiB free during discovery) |
| Pagefile | `C:\pagefile.sys` — 4333 MiB allocated (3217 MiB in use during discovery) |
| GPUs | NVIDIA GeForce RTX 3050 6GB Laptop GPU (driver `32.0.16.2147`); AMD Radeon(TM) Graphics (driver `32.0.32031.5009`); Parsec Virtual Display Adapter |
| Storage | `KIOXIA-EXCERIA PRO SSD` (NVMe, GPT, 1863.02 GiB, `Healthy`) |
| Volume `C:` | NTFS, 1861.94 GiB total, **13.87 GiB free** (Status: `Warning`) |

## Hypervisor (VMware Workstation Pro)

| Property | Value |
| --- | --- |
| Product / Version | `VMware Workstation 26.5.0 build-25993741` |
| Running Services | `VMAuthdService`, `VMnetDHCP`, `VMware NAT Service` |
| Stopped Services | `VmwareAutostartService` (Manual) |
| Global Memory / Backing Flags | `TBD` (`vmrun` not on `PATH`; host VMware config files outside `.` not read) |

## Discovered Virtual Machines

> Note: Snapshot counts and `.vmx` hardware flags are `TBD` because `vmrun` is not on `PATH` and `.vmx` files outside `.` were not directly read.

| Display/Host Name | Guest OS | vCPU | RAM | Disks (Observed In-Guest) | Network (Observed) | Snapshots |
| --- | --- | --- | --- | --- | --- | --- |
| `Emre-WindowsServer` (`EMRE-WINDOWSSER`) | Windows Server 2025 Standard (10.0.26100) | 4 | ~2.0 GiB (2,146,463,744 bytes) | 60 GiB NVMe (`C:` 57.04 GiB, `E:` 1 GiB, `F:` 0.99 GiB) | `192.168.10.10/24` (VMnet8 subnet) | TBD |
| `DESKTOP-Win10Enterprise` | Windows 10 IoT Enterprise LTSC (10.0 / 19044) | TBD | TBD | TBD | `192.168.10.11/24` (VMnet8 subnet) | TBD |
| `truenas` | TrueNAS `25.10.0.1` | 2 | ~1.89 GiB (2,029,993,984 bytes) | Pool `DiskHavuzu` RAIDZ1: `sdb`, `sdc`, `sdd` (59 GiB pool total) | `192.168.10.30/24` (`ens33`, VMnet8 subnet) | TBD |
| `ubuntu-server` | Ubuntu 26.04.1 LTS (kernel `7.0.0-38-generic`) | 4 | 3.3 GiB (+ 4.0 GiB swap) | `sda` 60G (LVM `/` 29G, `/boot` 2G), `sdb` 20G (`/mnt/storage`) | `192.168.10.40/24` (`ens33`, VMnet8 subnet) | TBD |