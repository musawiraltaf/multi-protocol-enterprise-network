# NAT and ACL Summary

## NAT Configuration Summary

| Item | Value |
| --- | --- |
| NAT Router | Router20 |
| Inside Network | 94.240.0.0/16 |
| Inside Interface | Router20 Fa0/0 |
| Outside Interfaces | Router20 Se0/3/0, Se0/3/1, Se0/1/0 |
| Inside Local Example | 94.240.0.21 |
| Inside Global / Public IP | 105.87.240.225 |
| NAT ACL | access-list 10 permit 94.240.0.0 0.0.255.255 |
| NAT Pool | PUBLICPOOL: 105.87.240.225 – 105.87.240.225 |
| NAT Method | NAT Overload |
| Verification Command | show ip nat translations |
| Figure 10: NAT translations | Figure 10: NAT translations |

## ACL Rules

| ACL | Applied On | Direction | Blocked Source | Destination | Service |
| --- | --- | --- | --- | --- | --- |
| BLOCK_A_WEB | Router6 Fa0/0 | Inbound | Host 105.6.0.21 | 105.10.0.10 | HTTP/HTTPS |
| BLOCK_D_WEB | Router10 Fa0/0 | Inbound | 105.2.0.0/15 | 105.10.0.10 | HTTP/HTTPS |
| Figure 11: Network A ACL | Figure 11: Network A ACL | Figure 11: Network A ACL | Figure 11: Network A ACL | Figure 11: Network A ACL | Figure 11: Network A ACL |
| Figure 12: Network D ACL | Figure 12: Network D ACL | Figure 12: Network D ACL | Figure 12: Network D ACL | Figure 12: Network D ACL | Figure 12: Network D ACL |

## Notes

- NAT is implemented on Router20 for Network J.
- Network J uses private/NAT-side addressing in `94.240.0.0/16`.
- ACLs block HTTP/HTTPS access to the Web Server while keeping other traffic permitted.
