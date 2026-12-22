# DNS

## Forwarders

- `192.168.10.2`

## DNS Zones

| ZoneName | ZoneType | IsDsIntegrated | IsReverseLookupZone | SRV Record Count |
| --- | --- | --- | --- | --- |
| `domain.local` | `Primary` | `true` | `false` | 13 |
| `_msdcs.domain.local` | `Primary` | `true` | `false` | 8 |
| `10.168.192.in-addr.arpa` | `Primary` | `true` | `true` | 0 |
| `TrustAnchors` | `Primary` | `true` | `false` | 0 |
| `0.in-addr.arpa` | `Primary` | `false` | `true` | 0 |
| `127.in-addr.arpa` | `Primary` | `false` | `true` | 0 |
| `255.in-addr.arpa` | `Primary` | `false` | `true` | 0 |

## Resource Records (`A`, `AAAA`, `CNAME`, `PTR`, `MX`, `NS`)

| ZoneName | HostName | RecordType | TTL | Data |
| --- | --- | --- | --- | --- |
| `_msdcs.domain.local` | `@` | `NS` | `01:00:00` | `emre-windowsserver.domain.local.` |
| `_msdcs.domain.local` | `21dcc99f-17e0-4f72-89df-ef30fdfdcba9` | `CNAME` | `00:10:00` | `emre-windowsserver.domain.local.` |
| `_msdcs.domain.local` | `gc` | `A` | `00:10:00` | `192.168.10.10` |
| `0.in-addr.arpa` | `@` | `NS` | `01:00:00` | `emre-windowsserver.domain.local.` |
| `10.168.192.in-addr.arpa` | `@` | `NS` | `01:00:00` | `emre-windowsserver.domain.local.` |
| `10.168.192.in-addr.arpa` | `10` | `PTR` | `00:20:00` | `Emre-WindowsServer.domain.local.` |
| `10.168.192.in-addr.arpa` | `11` | `PTR` | `01:00:00` | `DESKTOP-Win10Enterprise.domain.local.` |
| `10.168.192.in-addr.arpa` | `30` | `PTR` | `01:00:00` | `truenas.domain.local.` |
| `127.in-addr.arpa` | `@` | `NS` | `01:00:00` | `emre-windowsserver.domain.local.` |
| `127.in-addr.arpa` | `1.0.0` | `PTR` | `01:00:00` | `localhost.` |
| `255.in-addr.arpa` | `@` | `NS` | `01:00:00` | `emre-windowsserver.domain.local.` |
| `domain.local` | `@` | `A` | `00:10:00` | `192.168.10.10` |
| `domain.local` | `@` | `NS` | `01:00:00` | `emre-windowsserver.domain.local.` |
| `domain.local` | `_msdcs` | `NS` | `01:00:00` | `emre-windowsserver.domain.local.` |
| `domain.local` | `DESKTOP-Win10Enterprise` | `A` | `00:20:00` | `192.168.10.11` |
| `domain.local` | `DomainDnsZones` | `A` | `00:10:00` | `192.168.10.10` |
| `domain.local` | `emre-windowsserver` | `A` | `01:00:00` | `192.168.10.10` |
| `domain.local` | `ForestDnsZones` | `A` | `00:10:00` | `192.168.10.10` |
| `domain.local` | `truenas` | `A` | `01:00:00` | `192.168.10.30` |
| `TrustAnchors` | `@` | `NS` | `01:00:00` | `emre-windowsserver.domain.local.` |