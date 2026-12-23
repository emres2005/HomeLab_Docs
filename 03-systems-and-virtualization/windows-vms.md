# Windows VMs

> Active Directory forest/domain/OU/GPO details are documented in [active-directory.md](../04-identity-and-access/active-directory.md) and [group-policy.md](../04-identity-and-access/group-policy.md).

## Windows Server 2025 Standard — `Emre-WindowsServer` (`192.168.10.10`)

### Hardware & OS Profile

| Property | Value |
| --- | --- |
| Computer Name / FQDN | `EMRE-WINDOWSSER` / `Emre-WindowsServer.domain.local` |
| OS | Microsoft Windows Server 2025 Standard (`10.0.26100`, Build `26100`) |
| vCPU / RAM | 4 logical processors / ~2.0 GiB (2,146,463,744 bytes) |
| Disk | Disk 0: `VMware Virtual NVMe Disk` (60 GiB, GPT, `Healthy`) |
| Volumes | `C:` NTFS 57.04 GiB (44.05 GiB free); `E:` (`BS Disk ve Yedekleme`) NTFS 1 GiB (0.99 GiB free); `F:` (`TFKB`) NTFS 0.99 GiB (0.82 GiB free) |
| Network | `Ethernet0`: `192.168.10.10/24`, DNS `127.0.0.1`, Default GW: None |
| iSCSI Sessions | None |

### Roles & Notable Features

- `AD-Domain-Services`, `DNS`, `FS-FileServer`, `GPMC`, `RSAT-AD-PowerShell`, `RSAT-DNS-Server`, `Windows-Defender`, `WindowsAdminCenterSetup`

### SMB Shares

| Name | Path | Description |
| --- | --- | --- |
| `ADMIN$` | `C:\WINDOWS` | Remote Admin |
| `BS_Disk_ve_Yedekleme` | `C:\BS_Disk_ve_Yedekleme` | — |
| `C$`, `E$`, `F$` | `C:\`, `E:\`, `F:\` | Default shares |
| `E` | `E:\` | — |
| `TFKB` | `F:\` | — |
| `NETLOGON` | `C:\WINDOWS\SYSVOL\sysvol\domain.local\SCRIPTS` | Logon server share |
| `SYSVOL` | `C:\WINDOWS\SYSVOL\sysvol` | Logon server share |

### Firewall & Listening Ports

- **Windows Firewall:** `Domain: OFF (0)`, `Private: OFF (0)`, `Public: OFF (0)` (`DefaultInboundAction`/`DefaultOutboundAction`: `NotConfigured`)
- **Listening TCP Ports:** `22`, `53`, `88`, `135`, `139`, `389`, `445`, `464`, `593`, `636`, `3268`, `3269`, `5985`, `9389`, `47001`, `49664-49666`, `49669-49671`, `49675-49676`, `49680`, `49687`, `49693`, `49716`

---

## Windows 10 IoT Enterprise LTSC — `DESKTOP-Win10Enterprise` (`192.168.10.11`)

> SSH session ran as standard (non-admin) domain user `mustafa.yedekci`; `systeminfo`, `wmic`, and `gpresult /R /SCOPE COMPUTER` returned `Access denied`.

### Hardware & OS Profile

| Property | Value |
| --- | --- |
| Host Name / FQDN | `DESKTOP-Win10Enterprise` / `DESKTOP-Win10Enterprise.domain.local` |
| OS (from AD) | Windows 10 IoT Enterprise LTSC (`10.0 / 19044`) |
| vCPU / RAM / Disks | `TBD` (`Access denied` for non-admin SSH session) |
| Network | `Ethernet0` (`Intel(R) 82574L`), MAC `00-0C-29-66-3E-85`, Static `192.168.10.11/24`, Default GW: None, DNS `192.168.10.10`, Search Suffix `domain.local` |
| NetBIOS over Tcpip | Enabled |
| iSCSI Sessions | `TBD` |

### Firewall & Listening Ports

- **Windows Firewall:** `Domain: ON`, `Private: ON`, `Public: ON`
- **Listening TCP Ports:** `22`, `135`, `139` (`192.168.10.11`), `445`, `5040`, `7680`, `49664`, `49665`, `49668-49671`, `49673`