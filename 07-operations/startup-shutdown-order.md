# Startup and Shutdown Order

## Purpose

Define the safe boot and graceful shutdown sequence for the homelab VMs based on observed service dependencies (`domain.local` AD/DNS, TrueNAS SAN/SMB/iSCSI, Ubuntu Server, Windows 10 LTSC client).

## Prerequisites

- Host (`HP Victus 16-s0xxx`, Windows 11 Pro, `VMware Workstation 26.5.0`) powered on with `VMAuthdService`, `VMnetDHCP`, and `VMware NAT Service` running.
- Confirm host drive `C:` has adequate free space (only **13.87 GiB** free observed during discovery).
- Conditional / offline components (`pfSense`, `ESXi`, `vCSA`): `TBD` — start/stop before or after the core tier below once deployed/verified.

## Steps

### Startup Order

1. **Network / Edge (conditional):** Start `pfSense` (`TBD / offline` if not yet deployed). Verify VMnet8 NAT (`192.168.10.2`) is reachable.
2. **Identity & DNS:** Start `Emre-WindowsServer` (`192.168.10.10`, Domain Controller & DNS for `domain.local`). Wait for AD DS, DNS, Netlogon, and SYSVOL services to become ready.
3. **Storage:** Start `truenas` (`192.168.10.30`). Wait for pool `DiskHavuzu` to report `ONLINE`, and verify `cifs` and `iscsitarget` services are `RUNNING`.
4. **Compute / Linux:** Start `ubuntu-server` (`192.168.10.40`). Verify `ens33` IP, DNS resolution against `192.168.10.10`, and `/mnt/storage` mount.
5. **Clients / Nested Virtualization:**
   - Start `DESKTOP-Win10Enterprise` (`192.168.10.11`).
   - Conditional: Start nested `ESXi` / `vCSA` (`TBD / offline`).

### Shutdown Order (Reverse)

1. Shut down nested `ESXi` / `vCSA` (`TBD / offline`) and `DESKTOP-Win10Enterprise` (`192.168.10.11`).
2. Shut down `ubuntu-server` (`192.168.10.40`).
3. Shut down `truenas` (`192.168.10.30`) after confirming no active SMB/iSCSI writes remain.
4. Shut down `Emre-WindowsServer` (`192.168.10.10`) last among core VMs.
5. Conditional: Shut down `pfSense` (`TBD / offline`).

## Rollback

If a VM fails to start or loses domain/storage connectivity, halt downstream startups, inspect service status on `Emre-WindowsServer` (`192.168.10.10`) and `truenas` (`192.168.10.30`), and verify VMware NAT (`VMnet8`) services on the host.

## Verification

- `Emre-WindowsServer` (`192.168.10.10`): DNS resolves `domain.local` and forwards external queries via `192.168.10.2`.
- `truenas` (`192.168.10.30`): `DiskHavuzu` is `ONLINE`, `cifs` and `iscsitarget` are `RUNNING`.
- `ubuntu-server` (`192.168.10.40`): SSH reachable and `/mnt/storage` mounted.
- `DESKTOP-Win10Enterprise` (`192.168.10.11`): Domain logon succeeds.