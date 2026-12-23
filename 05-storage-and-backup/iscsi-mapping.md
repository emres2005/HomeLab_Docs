# iSCSI Mapping

## Global Configuration (TrueNAS `192.168.10.30`)

- **Base IQN:** `iqn.2005-10.org.freenas.ctl`
- **Listen Port:** `3260` (`ALUA: false`, `iSER: false`)
- **Portal (ID `1`):** `0.0.0.0:3260` (comment: `san-target`)

## Targets, Extents & Auth Summary

| Target ID | Target Name | LUN | Extent Name | Backing Zvol | Block Size | NAA | Auth Method | CHAP User/Secret Present | Initiator Allowlist |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `2` | `san-target` | `0` | `san-target` | `zvol/DiskHavuzu/san-target` (`10.16 GiB` used, `ZSTD`) | `512` | `0x6589cfc00000090e83ed5b49e5aaa00c` | `NONE` | No / No | Unrestricted (empty) |
| `3` | `huge-san` | `0` | `huge-san` | `zvol/DiskHavuzu/huge_zvol` (`136.19 MiB` used, `LZ4`) | `512` | `0x6589cfc00000042be35016c44f8f343d` | `CHAP` (auth ID `1`) | Yes / Yes (`peeruser`: No) | Unrestricted (empty) |

## Discovered Initiator Sessions

| Initiator Host | Active Sessions | Notes |
| --- | --- | --- |
| `Emre-WindowsServer` (`192.168.10.10`) | None | `Get-IscsiSession` returned empty |
| `ubuntu-server` (`192.168.10.40`) | None | `iscsiadm -m session` returned no active sessions |
| `DESKTOP-Win10Enterprise` (`192.168.10.11`) | `TBD` | Not accessible via non-admin SSH |