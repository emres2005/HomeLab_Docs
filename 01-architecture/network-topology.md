# Network Topology

```mermaid
flowchart LR
    subgraph Host["Physical Host (Windows 11 Pro)"]
        NIC_WiFi["Wi-Fi: *.*.*.*/*<br/>GW: *.*.*.* | DNS: 1.1.1.1, 1.0.0.1"]
        VMnet8["VMnet8 (NAT)<br/>192.168.10.1/24<br/>NAT GW: 192.168.10.2"]
        VMnet1["VMnet1 (Host-Only)<br/>192.168.23.1/24"]
    end

    subgraph Lab["Lab Subnet (192.168.10.0/24)"]
        DC["Emre-WindowsServer<br/>192.168.10.10/24<br/>AD DS / DNS (domain.local)"]
        W10["DESKTOP-Win10Enterprise<br/>192.168.10.11/24<br/>Domain Client"]
        TN["truenas<br/>192.168.10.30/24<br/>SMB / iSCSI :3260"]
        UB["ubuntu-server<br/>192.168.10.40/24<br/>Linux VM"]
    end

    OFF["pfSense / ESXi / vCSA<br/>(TBD / offline)"]

    NIC_WiFi --- VMnet8
    VMnet8 -->|"DNS fwd / GW 192.168.10.2"| DC
    VMnet8 -->|"GW 192.168.10.2"| TN
    VMnet8 -->|"GW 192.168.10.2"| UB
    VMnet8 --- W10
    VMnet1 -.-> OFF

    W10 -->|"DNS / AD"| DC
    TN -->|"DNS"| DC
    UB -->|"DNS (primary)"| DC
    TN -.->|"iSCSI :3260 (no active sessions observed)"| UB
```

## Data-Flow Notes

- **Primary lab subnet:** All four running VMs share `192.168.10.0/24` (matching host `VMnet8` NAT adapter `192.168.10.1/24`).
- **Egress / NAT gateway:** `truenas` and `ubuntu-server` use `192.168.10.2` as their default gateway; `Emre-WindowsServer` forwards external DNS queries to `192.168.10.2`, though neither Windows VM has a `0.0.0.0/0` default gateway configured.
- **Identity & DNS:** `Emre-WindowsServer` (`192.168.10.10`) serves AD DS and DNS for `domain.local`. `truenas`, `ubuntu-server`, and `DESKTOP-Win10Enterprise` all point to `192.168.10.10` as primary DNS.
- **Storage:** TrueNAS (`192.168.10.30`) serves SMB (`SMB_dataset0`) and listens on iSCSI TCP `3260` (`san-target`, `huge-san`). No active iSCSI initiator sessions were observed on Ubuntu Server or Windows Server 2025.
- **Host-Only / Offline:** `VMnet1` (`192.168.23.1/24`) is active on the host, but no queried VMs reside on it. `pfSense`, `ESXi`, and `vCSA` are `TBD / offline`.