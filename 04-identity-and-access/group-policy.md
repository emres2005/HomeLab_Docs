# Group Policy

## Group Policy Objects (GPOs)

| GUID | DisplayName | GpoStatus | Modified | Description |
| --- | --- | --- | --- | --- |
| `{31b2f340-016d-11d2-945f-00c04fb984f9}` | `Default Domain Policy` | `AllSettingsEnabled` | `2025-10-27T13:34:14` | TBD |
| `{6ac1786c-016f-11d2-945f-00c04fb984f9}` | `Default Domain Controllers Policy` | `AllSettingsEnabled` | `2025-10-27T13:26:38` | TBD |
| `{89d88393-268d-4095-8bfa-b50d02a38307}` | `Block USB` | `AllSettingsEnabled` | `2025-12-01T15:13:06` | TBD |
| `{a632d326-43b3-4224-9558-a588bc0108d6}` | `map truenas share` | `AllSettingsEnabled` | `2026-10-27T15:33:12` | TBD |
| `{aab92fdc-bd73-41e9-85f0-0b0836949dfc}` | `Duvar Kagidi Policesi` | `AllSettingsEnabled` | `2025-11-11T21:07:58` | TBD |
| `{d87f07aa-0a30-4c9b-86c4-3f0264a744a0}` | `7 Zip Indir Full HD Virusus torrent` | `AllSettingsEnabled` | `2025-12-01T14:53:28` | TBD |
| `{ec7912fa-9efa-4a66-999e-8e4c88f25ae8}` | `Force_TurkishQ_Layout` | `AllSettingsEnabled` | `2025-12-16T14:45:26` | TBD |

## OU Links

| OU Distinguished Name | Linked GPO DisplayName | Linked GPO GUID |
| --- | --- | --- |
| `OU=Domain Controllers,DC=domain,DC=local` | `Default Domain Controllers Policy` | `{6AC1786C-016F-11D2-945F-00C04fB984F9}` |
| `OU=BS Disk ve Yedekleme,DC=domain,DC=local` | `Force_TurkishQ_Layout` | `{EC7912FA-9EFA-4A66-999E-8E4C88F25AE8}` |
| `OU=BS Disk ve Yedekleme,DC=domain,DC=local` | `Block USB` | `{89D88393-268D-4095-8BFA-B50D02A38307}` |
| `OU=BS Disk ve Yedekleme,DC=domain,DC=local` | `7 Zip Indir Full HD Virusus torrent` | `{D87F07AA-0A30-4C9B-86C4-3F0264A744A0}` |
| `OU=BS Disk ve Yedekleme,DC=domain,DC=local` | `Duvar Kagidi Policesi` | `{AAB92FDC-BD73-41E9-85F0-0B0836949DFC}` |
| `OU=st00pid,OU=BS Disk ve Yedekleme,DC=domain,DC=local` | None | — |

> Note: `Default Domain Policy` (`{31b2f340-...}`) and `map truenas share` (`{a632d326-...}`) are not listed on the three OUs above; domain-root link status is `TBD`.

## Applied Computer Policies (`DESKTOP-Win10Enterprise`)

- Status: `TBD` (`gpresult /R /SCOPE COMPUTER` returned `Access denied` for non-admin SSH user `mustafa.yedekci`).