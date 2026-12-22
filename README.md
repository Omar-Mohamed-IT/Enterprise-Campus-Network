# Enterprise Campus Network (v1.0)

A small campus network built in Cisco Packet Tracer 8.2.2 to practise enterprise switching, gateway redundancy, routing and internet access.

## Topology
![Topology](enterprise-campus-network/topology.png)

| Layer | Devices |
|---|---|
| Access | AS1 to AS4 (2960) |
| Distribution | DS1, DS2 (3560) |
| Core / edge | CORE router |
| Outside | ISP router (1841) with two loopbacks as test destinations |

## Technologies
- VLANs, 802.1Q trunks and inter-VLAN routing (SVIs)
- PVST+ with a different root switch for each VLAN
- HSRP with preemption and uplink tracking
- DHCP server with DHCP relay (`ip helper-address`)
- RIPv2 with a default route sent from CORE
- NAT overload (PAT), using a standard ACL to select inside addresses

## IP and VLAN plan
See [docs/ip-plan.md](docs/ip-plan.md).

## How to open the lab
Open `packet-tracer/Campus_Network.pkt` in Cisco Packet Tracer 8.2.2 or newer.

## Verification
| Test | Command |
|---|---|
| HSRP roles | `show standby brief` |
| STP root | `show spanning-tree vlan 10` / `vlan 20` |
| Trunks | `show interfaces trunk` |
| Routes | `show ip route` |
| NAT | `show ip nat translations` |
| Internet reachability | `ping 80.1.1.1` from a PC |
| Failover | Shut DS1 Fa0/9, then check `show standby brief` |

Screenshots are in [tests/](tests/).

## Limitations
- No direct link between DS1 and DS2
- No EtherChannel, OSPF or device hardening yet

## Roadmap
- v1.x: EtherChannel, OSPF, security ACLs, SSH
- v2: second campus (ENARSI topics)
- v3: DMVPN and path control
- v4: network automation
