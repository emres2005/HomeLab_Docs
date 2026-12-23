# Service Accounts

## Managed Service Accounts (AD MSA / gMSA)

None discovered (`Get-ADServiceAccount -Filter *` returned 0 accounts).

## Active Directory Flagged Service-Like Accounts

Accounts matching `PasswordNeverExpires -eq $true` or having a `ServicePrincipalName`:

| Name | SamAccountName | Enabled | PasswordNeverExpires | Description / Notes | Group Memberships |
| --- | --- | --- | --- | --- | --- |
| `Administrator` | `Administrator` | `true` | `true` | Built-in domain administrator | `Group Policy Creator Owners`, `Domain Admins`, `Enterprise Admins`, `Schema Admins`, `Administrators` |
| `Guest` | `Guest` | `false` | `true` | Built-in guest account | `Guests` |
| `krbtgt` | `krbtgt` | `false` | `false` | Key Distribution Center Service Account | `Denied RODC Password Replication Group` |

## Cross-System Non-Secret Account Summary

| System | Account / Username | Scope / UID | Enabled / Locked | Role / Notes |
| --- | --- | --- | --- | --- |
| TrueNAS (`192.168.10.30`) | `root` | UID `0` (builtin) | Unlocked | Built-in root (`/usr/bin/zsh`) |
| TrueNAS (`192.168.10.30`) | `truenas_admin` | UID `950` | Unlocked | Local TrueNAS admin (`/usr/bin/zsh`) |
| TrueNAS (`192.168.10.30`) | `truenas_container_unpriv_root` | UID `2147000001` (builtin) | Locked | Container service account |
| TrueNAS (`192.168.10.30`) | `administrator`, `guest`, `krbtgt`, `zeki.dizinci`, `mustafa.yedekci` | UID `100000501+` | Unlocked | AD-synced accounts |
| Ubuntu (`192.168.10.40`) | `root` | UID `0` | Active | System root (`/bin/bash`) |
| Ubuntu (`192.168.10.40`) | `emres2005` | UID `1000` | Active | Local admin (`sudo`, `adm`) |
| Win2025 (`192.168.10.10`) | `Administrator`, `zeki.dizinci`, `mustafa.yedekci` | AD | Enabled | Observed in DC `Get-LocalUser` (shows AD accounts on DC) |
| Win2025 (`192.168.10.10`) | `Guest`, `krbtgt` | AD | Disabled | Built-in |
| Win10 LTSC (`192.168.10.11`) | `Administrator`, `DefaultAccount`, `Emre Karasögüt`, `Guest`, `WDAGUtilityAccount` | Local | TBD (`net user` partial) | Observed via `net user` |