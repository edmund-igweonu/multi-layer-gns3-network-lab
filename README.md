# Multi-Layer GNS3 Network Lab

A multi-layer network lab built in GNS3 covering OSPF routing, inter-VLAN routing, DHCP, and access control lists. All routers run Cisco IOS (c2691) via Dynamips on a remote Ubuntu server, with the GNS3 client connecting over Tailscale.

## Topology

```
PC1 (VLAN 10)
     |
    SW1 ---- R1 ---- R2 ---- R3
     |
PC2 (VLAN 20)
```

![GNS3 topology](screenshots/topology.png)

R1 connects to SW1 using a router-on-a-stick setup with two subinterfaces. R1 also connects to R2, which connects to R3. All three routers run OSPF in Area 0.

## What Was Built

**OSPF**
R1, R2 and R3 form OSPF adjacencies across /30 links. Each router has a loopback interface to simulate a LAN. Every subnet is advertised into area 0 with network statements, so each router learns the others' routes and PC1 can reach all the way to R3's loopback.

**Inter-VLAN Routing**
R1 handles inter-VLAN routing using subinterfaces on f0/0. The switch port connecting to R1 is configured as a trunk. PC1 sits on VLAN 10 and PC2 on VLAN 20, each on its own access port.

**DHCP**
R1 acts as the DHCP server for both VLANs. Each pool excludes the first 10 addresses for infrastructure use. PC1 and PC2 receive addresses automatically via DORA.

**ACL**
An extended ACL on R1 blocks VLAN 20 from initiating ICMP to VLAN 10, while allowing ICMP replies back so traffic initiated from VLAN 10 still works. The ACL is applied inbound on f0/0.20.

## Addressing

| Device | Interface | IP |
|--------|-----------|-----|
| R1 | f0/0.10 | 192.168.10.1/24 |
| R1 | f0/0.20 | 192.168.20.1/24 |
| R1 | f0/1 | 192.168.1.1/30 |
| R1 | Lo0 | 10.1.1.1/24 |
| R2 | f0/0 | 192.168.1.2/30 |
| R2 | f0/1 | 192.168.1.5/30 |
| R2 | Lo0 | 10.2.2.1/24 |
| R3 | f0/0 | 192.168.1.6/30 |
| R3 | Lo0 | 10.3.3.1/24 |
| PC1 | VLAN 10 | DHCP (192.168.10.x) |
| PC2 | VLAN 20 | DHCP (192.168.20.x) |

## Verification

R1 has a FULL adjacency with R2:

![show ip ospf neighbor on R1](screenshots/r1-ospf-neighbor.png)

Both subinterfaces and the uplink to R2 are up:

![show ip interface brief on R1](screenshots/r1-ip-int-brief.png)

PC1 and PC2 both got leases from R1:

![show ip dhcp binding on R1](screenshots/r1-dhcp-bindings.png)

PC1 (VLAN 10) can ping PC2, because the ACL lets echo replies back:

![PC1 pinging PC2 successfully](screenshots/pc1-to-pc2-ping.png)

PC2 (VLAN 20) is blocked from pinging PC1, and R1 answers with administratively prohibited:

![PC2 ping to PC1 blocked by the ACL](screenshots/pc2-to-pc1-blocked.png)

The ACL counters show both the permitted replies and the denied requests:

![show ip access-lists on R1](screenshots/r1-acl-counters.png)

## Lab Environment

- GNS3 server running on Ubuntu (Acer Aspire)
- GNS3 client on macOS, connected remotely over Tailscale
- Cisco IOS image: c2691-adventerprisek9-mz.124-15.T14
