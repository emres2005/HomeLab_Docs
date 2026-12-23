# IP Plan

## Verified Host, VMnet & VM Allocations

| IP Address | Prefix | Hostname / Interface | MAC Address | Gateway | DNS Servers | Attachment / Source | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `*.*.*.*` | `*` | Host `Wi-Fi` | `*-*-*-*-*-*` | `*.*.*.*` | `1.1.1.1`, `1.0.0.1` | Physical Wi-Fi | Primary host uplink |
| `192.168.23.1` | `/24` | Host `VMnet1` | `00-50-56-C0-00-01` | — | — | Host-Only | No queried VMs |
| `192.168.10.1` | `/24` | Host `VMnet8` | `00-50-56-C0-00-08` | — | — | NAT | Lab VM subnet host interface |
| `192.168.10.2` | `/24` | VMware NAT Gateway (inferred) | TBD | — | — | VMnet8 NAT | Default GW on TrueNAS & Ubuntu; DNS fwd on DC |
| `192.168.10.10` | `/24` | `Emre-WindowsServer.domain.local` (`Ethernet0`) | TBD | None configured (`TBD`) | `127.0.0.1` (fwd `192.168.10.2`) | VMnet8 subnet | Domain Controller & DNS |
| `192.168.10.11` | `/24` | `DESKTOP-Win10Enterprise.domain.local` (`Ethernet0`) | `00-0C-29-66-3E-85` | None configured (`TBD`) | `192.168.10.10` | VMnet8 subnet | Domain-joined Win10 LTSC |
| `192.168.10.30` | `/24` | `truenas.domain.local` (`ens33`) | `00:0c:29:a9:7b:fe` | `192.168.10.2` | `192.168.10.10` | VMnet8 subnet | TrueNAS SAN/NAS |
| `192.168.10.40` | `/24` | `ubuntu-server` (`ens33`) | `00:0c:29:02:bd:d2` | `192.168.10.2` | `192.168.10.10`, `8.8.8.8` | VMnet8 subnet | Ubuntu Server 26.04.1 LTS |

## Offline / Unverified Subnets

- pfSense / ESXi / vCSA management & storage VLANs: `TBD`