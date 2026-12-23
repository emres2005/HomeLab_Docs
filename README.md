# Homelab Documentation

Read-only verified documentation for a VMware Workstation Pro homelab running Active Directory/DNS (`domain.local`), TrueNAS storage/iSCSI, Ubuntu Server, and a Windows 10 LTSC client on a Windows 11 Pro host.

## Master Topology

```mermaid
flowchart TD
    Host["HP Victus 16 (Windows 11 Pro)<br/>Ryzen 7 7840HS | 15.29 GiB RAM<br/>VMware Workstation 26.5.0"]
    VMnet8["VMnet8 (NAT)<br/>192.168.10.1/24 | GW 192.168.10.2"]
    VMnet1["VMnet1 (Host-Only)<br/>192.168.23.1/24"]

    DC["Emre-WindowsServer<br/>Win Server 2025 Std | 192.168.10.10<br/>AD DS / DNS / FSMO / GC"]
    TN["truenas<br/>TrueNAS 25.10.0.1 | 192.168.10.30<br/>RAIDZ1 DiskHavuzu | SMB / iSCSI"]
    UB["ubuntu-server<br/>Ubuntu 26.04.1 LTS | 192.168.10.40<br/>Linux VM"]
    W10["DESKTOP-Win10Enterprise<br/>Win 10 IoT LTSC | 192.168.10.11<br/>Domain Client"]
    OFFLINE["pfSense / ESXi / vCSA<br/>(TBD / offline)"]

    Host --> VMnet8
    Host --> VMnet1
    VMnet8 --> DC
    VMnet8 --> TN
    VMnet8 --> UB
    VMnet8 --> W10
    VMnet1 -.-> OFFLINE
```

## Quick Inventory

| Hostname | OS | vCPU | RAM | IP | Role | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| `Emre-WindowsServer.domain.local` | Windows Server 2025 Standard (10.0.26100) | 4 | ~2.0 GiB | `192.168.10.10` | AD DS, DNS, GC, all 5 FSMO roles | Firewall disabled; no default gateway |
| `truenas.domain.local` | TrueNAS `25.10.0.1` | 2 | ~1.89 GiB | `192.168.10.30` | SAN / NAS (ZFS RAIDZ1, SMB, iSCSI) | 2 iSCSI targets (`san-target`, `huge-san`) |
| `ubuntu-server` | Ubuntu 26.04.1 LTS (`7.0.0-38-generic`) | 4 | 3.3 GiB | `192.168.10.40` | Linux server | No active iSCSI/Docker |
| `DESKTOP-Win10Enterprise.domain.local` | Windows 10 IoT Enterprise LTSC (10.0 / 19044) | TBD | TBD | `192.168.10.11` | Domain-joined client | Non-admin SSH; firewall ON |

## Navigation

- [01-architecture](./01-architecture/) — [network-topology.md](./01-architecture/network-topology.md), [ADRs](./01-architecture/adrs/)
- [02-networking](./02-networking/) — [ip-plan.md](./02-networking/ip-plan.md), [dns.md](./02-networking/dns.md), [pfsense](./02-networking/pfsense/)
- [03-systems-and-virtualization](./03-systems-and-virtualization/) — [host-hardware.md](./03-systems-and-virtualization/host-hardware.md), [windows-vms.md](./03-systems-and-virtualization/windows-vms.md), [ubuntu-servers.md](./03-systems-and-virtualization/linux/ubuntu-servers.md), [vmware](./03-systems-and-virtualization/vmware/)
- [04-identity-and-access](./04-identity-and-access/) — [active-directory.md](./04-identity-and-access/active-directory.md), [group-policy.md](./04-identity-and-access/group-policy.md), [service-accounts.md](./04-identity-and-access/service-accounts.md)
- [05-storage-and-backup](./05-storage-and-backup/) — [truenas-san.md](./05-storage-and-backup/truenas-san.md), [iscsi-mapping.md](./05-storage-and-backup/iscsi-mapping.md), [backup-policy.md](./05-storage-and-backup/backup-policy.md)
- [06-security](./06-security/) — [hardening-baseline.md](./06-security/hardening-baseline.md), [certificates.md](./06-security/certificates.md), [audit-checklist.md](./06-security/audit-checklist.md)
- [07-operations](./07-operations/) — [startup-shutdown-order.md](./07-operations/startup-shutdown-order.md), [incident-log.md](./07-operations/incident-log.md), [change-log.md](./07-operations/change-log.md)

Note: `PROMPT_LOG.md` is local-only (gitignored) and intentionally not linked here.