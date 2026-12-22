# IP Plan

## Discovered Subnet & IPv4 Allocations (`192.168.10.0/24`)

| IP Address | Prefix | Hostname / FQDN | Interface / Source | Notes |
| --- | --- | --- | --- | --- |
| `192.168.10.2` | `/24` | TBD | DNS Forwarder on DC | Discovered via `Get-DnsServerForwarder` |
| `192.168.10.10` | `/24` | `Emre-WindowsServer.domain.local` (`EMRE-WINDOWSSER`) | `Ethernet0` (DC) / AD / DNS | Domain Controller & DNS server |
| `192.168.10.11` | `/24` | `DESKTOP-Win10Enterprise.domain.local` (`DESKTOP-WIN10EN`) | AD / DNS | Domain-joined computer |
| `192.168.10.30` | `/24` | `truenas.domain.local` (`TRUENAS`) | AD / DNS | Domain-joined computer |

## Domain Controller IPv4 Routes (`Ethernet0` & Loopback)

Default gateway (`0.0.0.0/0`): `TBD` (not present in `Get-NetRoute` output from DC).

| InterfaceAlias | DestinationPrefix | NextHop |
| --- | --- | --- |
| `Ethernet0` | `192.168.10.0/24` | `0.0.0.0` |
| `Ethernet0` | `192.168.10.10/32` | `0.0.0.0` |
| `Ethernet0` | `192.168.10.255/32` | `0.0.0.0` |
| `Ethernet0` | `224.0.0.0/4` | `0.0.0.0` |
| `Ethernet0` | `255.255.255.255/32` | `0.0.0.0` |
| `Loopback Pseudo-Interface 1` | `127.0.0.0/8` | `0.0.0.0` |
| `Loopback Pseudo-Interface 1` | `127.0.0.1/32` | `0.0.0.0` |
| `Loopback Pseudo-Interface 1` | `127.255.255.255/32` | `0.0.0.0` |
| `Loopback Pseudo-Interface 1` | `224.0.0.0/4` | `0.0.0.0` |
| `Loopback Pseudo-Interface 1` | `255.255.255.255/32` | `0.0.0.0` |