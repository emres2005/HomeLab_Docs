# Backup Policy

## TrueNAS Periodic Snapshot Tasks

| ID | Dataset | Recursive | Schedule | Naming Schema | Retention | State |
| --- | --- | --- | --- | --- | --- | --- |
| `1` | `DiskHavuzu/SMB_dataset0` | `true` | Daily `00:00` (`0 0 * * *`) | `auto-%Y-%m-%d_%H-%M` | 1 `WEEK` | `PENDING` (enabled) |

## TrueNAS Scrub Schedules

| ID | Pool | Schedule | Threshold | Enabled |
| --- | --- | --- | --- | --- |
| `1` | `DiskHavuzu` | Weekly Sunday `00:00` (`00 00 * * 7`) | 35 days | `true` |

## VMware Workstation Snapshots

- Status: `TBD` (`vmrun` not on `PATH`; snapshots could not be enumerated read-only).

## Off-Box / External Backups & Recovery Targets

- Off-site / external backup destination: `TBD`
- RPO target: `TBD`
- RTO target: `TBD`
- Restore drill schedule: `TBD`