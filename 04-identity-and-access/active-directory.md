# Active Directory

## Forest & Domain Overview

| Property | Value |
| --- | --- |
| Forest Name | `domain.local` |
| Root Domain | `domain.local` |
| Forest Mode | `Windows2025Forest` |
| Domain DNS Root | `domain.local` |
| NetBIOS Name | `DOMAIN` |
| Domain Mode | `Windows2025Domain` |
| Distinguished Name | `DC=domain,DC=local` |
| Global Catalogs | `Emre-WindowsServer.domain.local` |

## FSMO Roles

| Role | Holder |
| --- | --- |
| Schema Master | `Emre-WindowsServer.domain.local` |
| Domain Naming Master | `Emre-WindowsServer.domain.local` |
| PDC Emulator | `Emre-WindowsServer.domain.local` |
| RID Master | `Emre-WindowsServer.domain.local` |
| Infrastructure Master | `Emre-WindowsServer.domain.local` |

## Organizational Units (OU Tree)

```text
DC=domain,DC=local
├── OU=Domain Controllers
│   └── Linked GPOs: 1 (Default Domain Controllers Policy)
└── OU=BS Disk ve Yedekleme
    ├── Linked GPOs: 4 (Force_TurkishQ_Layout, Block USB, 7 Zip Indir Full HD Virusus torrent, Duvar Kagidi Policesi)
    └── OU=st00pid
        └── Linked GPOs: 0
```

## AD Groups Summary

- **Total groups:** 52 (all `Security` category)
- **By scope:** 34 `DomainLocal`, 14 `Global`, 4 `Universal`
- **By container:**
  - `CN=Builtin,DC=domain,DC=local`: 29 built-in groups
  - `CN=Users,DC=domain,DC=local`: 22 built-in/default domain groups
  - `OU=BS Disk ve Yedekleme,DC=domain,DC=local`: 1 custom group (`BS Disk ve Yedekleme`, `Global` / `Security`)

## Domain-Joined Computers Inventory

| Hostname | OS | vCPU | RAM | IP | Role | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| `Emre-WindowsServer.domain.local` (`EMRE-WINDOWSSER`) | Windows Server 2025 Standard (10.0.26100) | 4 | ~2.0 GiB (2,146,463,744 bytes) | `192.168.10.10` | Domain Controller (GC, all 5 FSMO roles), DNS | Enabled: `true` |
| `DESKTOP-Win10Enterprise.domain.local` (`DESKTOP-WIN10EN`) | Windows 10 IoT Enterprise LTSC (10.0 / 19044) | TBD | TBD | `192.168.10.11` | Domain-joined client | Enabled: `true`; non-admin SSH |
| `truenas.domain.local` (`TRUENAS`) | TrueNAS `25.10.0.1` (OS field blank in AD) | 2 | ~1.89 GiB | `192.168.10.30` | SAN / NAS (AD users visible in TrueNAS `user.query`) | Enabled: `true` |

> `ubuntu-server` (`192.168.10.40`) is not domain-joined.