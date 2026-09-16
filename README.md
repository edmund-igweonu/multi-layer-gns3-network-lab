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

R1 connects to SW1 using a router-on-a-stick setup with two subinterfaces. R1 also connects to R2, which connects to R3. All three routers run OSPF in Area 0.

## What Was Built

**OSPF**
R1, R2 and R3 form OSPF adjacencies across point-to-point /30 links. Each router has a loopback interface to simulate a LAN. Routes are redistributed across all three routers so end-to-end reachability works from PC1 all the way to R3's loopback.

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

## Lab Environment

- GNS3 server running on Ubuntu (Acer Aspire)
- GNS3 client on macOS, connected remotely over Tailscale
- Cisco IOS image: c2691-adventerprisek9-mz.124-15.T14
