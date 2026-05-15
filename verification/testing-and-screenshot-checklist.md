# Testing and Verification Checklist

## Functional Tests

| Test Area | Action/Command | Expected Result |
| --- | --- | --- |
| Direct links | ping peer interface IP | 100% success |
| OSPF Area 1 | show ip ospf neighbor | Neighbors visible |
| EIGRP | show ip eigrp neighbors | Neighbors visible |
| OSPF Area 2 | show ip ospf neighbor on Router14 | Neighbors visible |
| RIP | show ip route rip | Routes marked R |
| Redistribution | Pings between Router6 and Router20 sides | Success |
| DHCP | Client IP Configuration / ipconfig | Correct DHCP IP |
| NAT | show ip nat translations | Translations visible |
| ACL | Blocked browser tests | Web blocked, ping allowed |
| DNS/Web | Browser to http://cnet.com | BlackBird page opens |
| Email | Send/receive email | Message received |
| Figure 17: Final verification (From Laptop 5) | Figure 17: Final verification (From Laptop 5) | Figure 17: Final verification (From Laptop 5) |

## Screenshot Checklist

| Fig. | Screenshot | Where/What to Show |
| --- | --- | --- |
| 1 | Full labelled topology | Logical workspace, zoomed out with coloured routing blocks. |
| 2 | VLSM/interface IPs | Router3: show ip interface brief. |
| 3 | OSPF Area 1 | Router3 or Router4: show ip ospf neighbor. |
| 4 | EIGRP | Router9: show ip eigrp neighbors. |
| 5 | OSPF Area 2 | Router14: show ip ospf neighbor. |
| 6 | RIP | Router18 or Router20: show ip route rip. |
| 7 | Redistribution | Router6 and Router20 cross-block pings. |
| 8 | DHCP pools | DHCP Server > Services > DHCP. |
| 9 | DHCP client | Client IP Configuration or ipconfig. |
| 10 | NAT | Router20: show ip nat translations. |
| 11 | ACL A | Laptop2 browser blocked; ping works. |
| 12 | ACL D | Network D browser blocked; ping works. |
| 13 | HTTP service | Web Server > Services > HTTP. |
| 14 | Website DNS | Laptop5 browser: http://cnet.com / www.cnet.com. |
| 15 | Mail server | Mail Server > Services > EMAIL. |
| 16 | Email test | Email inbox showing received message. |
