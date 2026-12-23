# pfSense NAT and Routing

## VMware Workstation Host Networks (Observed)

| Adapter | Type (Inferred) | Host IP / Prefix | Notes |
| --- | --- | --- | --- |
| `VMware Network Adapter VMnet8` | NAT (`VMware NAT Service` running) | `192.168.10.1/24` | Lab VM subnet (`192.168.10.0/24`); VMs use `192.168.10.2` as default gateway / DNS forwarder |
| `VMware Network Adapter VMnet1` | Host-Only | `192.168.23.1/24` | Host-only subnet (`192.168.23.0/24`); no VMs queried on this subnet |

> Note: `vmnetnat.conf` and `vmnetdhcp.conf` outside the workspace root were not read per scope boundaries.

## Host IPv4 Routing Highlights

| InterfaceAlias | DestinationPrefix | NextHop | Metric |
| --- | --- | --- | --- |
| `Wi-Fi` | `0.0.0.0/0` | `*.*.*.*` | `0` |
| `VMware Network Adapter VMnet8` | `192.168.10.0/24` | `0.0.0.0` | `256` |
| `VMware Network Adapter VMnet1` | `192.168.23.0/24` | `0.0.0.0` | `256` |

## pfSense Internal Routing & Port Forwarding

Status: TBD (pfSense offline / not queried)