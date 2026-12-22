# IP and VLAN plan

| VLAN | Subnet | DS1 | DS2 | Gateway (HSRP) | HSRP active | STP root |
|---|---|---|---|---|---|---|
| 10 | 192.168.10.0/24 | .100 | .200 | 192.168.10.150 | DS1 | DS1 |
| 20 | 192.168.20.0/24 | .100 | .200 | 192.168.20.150 | DS2 | DS2 |

DHCP server: 192.168.10.1

| Link | Subnet | Addresses |
|---|---|---|
| DS1 Fa0/9 - CORE Fa0/0 | 192.168.1.0/24 | DS1 .1, CORE .2 |
| DS2 Fa0/10 - CORE Fa0/1 | 192.168.2.0/24 | DS2 .1, CORE .2 |
| CORE Se0/1/0 - ISP Se0/1/0 | 50.0.0.0/8 | CORE .1, ISP .2 |
