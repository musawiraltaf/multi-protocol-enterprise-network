# Verification Commands

Use these commands in Cisco Packet Tracer to verify the topology.

## Interface and Addressing

```bash
show ip interface brief
show running-config
```

## OSPF

```bash
show ip ospf neighbor
show ip route ospf
show ip protocols
```

## EIGRP

```bash
show ip eigrp neighbors
show ip eigrp topology
show ip route eigrp
show ip protocols
```

## RIP

```bash
show ip route rip
show ip protocols
```

## Redistribution

```bash
show ip route
ping <remote-network-host>
traceroute <remote-network-host>
```

## DHCP

On clients:

```bash
ipconfig /all
```

On routers connected to remote LANs:

```bash
show running-config | include helper-address
```

## NAT

On Router20:

```bash
show ip nat translations
show ip nat statistics
show access-lists
```

## ACLs

```bash
show access-lists
show running-config | section access-list
```

## Web/DNS/Mail

- Browse to `http://cnet.com` from allowed clients.
- Confirm blocked clients cannot open the Web Server page.
- Send and receive mail between first-block hosts.
