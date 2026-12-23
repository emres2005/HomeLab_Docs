# ADR 001: Nested ESXi

- **Status:** TBD (no ESXi or vCSA VM was queried or discovered via SSH in this run)
- **Context:** The lab runs on a Windows 11 Pro host (`HP Victus 16-s0xxx`, AMD Ryzen 7 7840HS, 15.29 GiB RAM) with `VMware Workstation 26.5.0 build-25993741`. Only four VMs were targeted and reachable via SSH (`Emre-WindowsServer`, `DESKTOP-Win10Enterprise`, `truenas`, `ubuntu-server`).
- **Observed Configuration:**
  - `vmrun` is not on the host `PATH`, and `.vmx` files outside `.` were not directly read per scope boundaries.
  - No ESXi/vCSA VM appears in AD DNS or AD computers (`domain.local`).
  - Nested ESXi configuration, CPU/memory allocation, and VMnet wiring: `TBD`.
- **Consequences / Rationale:** `TBD`