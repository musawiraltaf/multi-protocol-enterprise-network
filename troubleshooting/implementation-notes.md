# Implementation and Troubleshooting Notes

## DHCP Relay

Remote LANs do not reach the DHCP Server through broadcasts by default. Client-facing router interfaces use `ip helper-address 105.8.0.10` so DHCP requests are relayed to the centralized DHCP Server in Network K.

## Route Redistribution

Redistribution is configured at three boundary routers:

- Router5: OSPF Area 1 <-> EIGRP AS 5
- Router13: EIGRP AS 5 <-> OSPF Area 2
- Router21: OSPF Area 2 <-> RIP v2

Each routing block should be verified internally before redistribution is enabled.

## NAT

Router20 performs NAT overload for Network J. The LAN-facing interface is marked as NAT inside and the serial links are marked as NAT outside.

## ACL Placement

The web-blocking ACLs are applied inbound on source-side LAN interfaces. This blocks unwanted HTTP/HTTPS traffic close to the source while allowing other permitted traffic.
