# Hardening Baseline

| System | Firewall Status | SSH / Remote Access | Notable Exposure / Notes |
| --- | --- | --- | --- |
| `Emre-WindowsServer` (`192.168.10.10`) | **OFF** (`Domain`, `Private`, `Public` all `0`) | SSH (`:22`), WinRM (`:5985`) listening | AD DS/DNS ports (`53`, `88`, `389`, `445`, `636`, `3268`, `3269`, `9389`) listening; firewall profiles disabled |
| `DESKTOP-Win10Enterprise` (`192.168.10.11`) | **ON** (`Domain`, `Private`, `Public`) | SSH (`:22`) listening | SMB/RPC (`135`, `139`, `445`) listening |
| `ubuntu-server` (`192.168.10.40`) | `TBD` (`sudo -n ufw status` requires password) | SSH (`:22`) listening; `/etc/ssh/sshd_config` flags use defaults (none explicitly overridden) | Only SSH (`22`), `systemd-resolved` (loopback `53`), and `chrony` (loopback `323`) listening |
| `truenas` (`192.168.10.30`) | N/A | SSH (`:22`) `RUNNING` | `cifs` and `iscsitarget` (`:3260`) `RUNNING`; `san-target` has `authmethod: NONE` and unrestricted initiator allowlists; self-signed TLS cert expires `2027-01-16` |
| Host (`VMware Workstation`) | `TBD` | NAT (`VMnet8`), Host-Only (`VMnet1`) | Host volume `C:` has only **13.87 GiB** free (`Warning`) |