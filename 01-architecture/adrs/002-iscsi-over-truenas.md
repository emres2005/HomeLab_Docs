# ADR 002: iSCSI Over TrueNAS

- **Status:** Accepted / Active (targets configured on TrueNAS; no active initiator sessions observed on Windows Server 2025 or Ubuntu Server)
- **Context:** TrueNAS (`25.10.0.1` at `192.168.10.30`) exposes two ZFS zvol-backed iSCSI targets over TCP port `3260` on portal `0.0.0.0:3260` (`DiskHavuzu` RAIDZ1 pool).
- **Observed Configuration:**
  - Global base IQN: `iqn.2005-10.org.freenas.ctl`
  - Service `iscsitarget`: `RUNNING` (enabled at boot)
  - Target `san-target` (LUN 0 → `zvol/DiskHavuzu/san-target`, `10.16 GiB` used, `ZSTD`, `authmethod: NONE`)
  - Target `huge-san` (LUN 0 → `zvol/DiskHavuzu/huge_zvol`, `136.19 MiB` used, `LZ4`, `authmethod: CHAP`)
  - Ubuntu Server (`192.168.10.40`): `iscsiadm -m session` returned no active sessions.
  - Windows Server 2025 (`192.168.10.10`): `Get-IscsiSession` returned no active sessions.
  - Windows 10 LTSC (`192.168.10.11`): `TBD` (pending client check).
- **Consequences / Rationale:** `TBD` (note: `san-target` currently uses `NONE` auth and `auth_networks` is empty on both targets; initiator allowlists are not restricted).