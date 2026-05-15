# DHCP, Web, DNS, and Mail Services

## Server IPs and DHCP Pools

| Server | Static IP | Mask | Gateway | DNS |
| --- | --- | --- | --- | --- |
| DHCP Server | 105.8.0.10 | 255.254.0.0 | 105.8.0.1 | 105.10.0.10 |
| Web/DNS Server | 105.10.0.10 | 255.254.0.0 | 105.10.0.1 | 105.10.0.10 |
| Mail Server | 105.12.0.10 | 255.255.0.0 | 105.12.0.1 | 105.10.0.10 |
| Pool | Default Gateway | Start IP | Subnet Mask | DNS |
| A | 105.6.0.1 | 105.6.0.20 | 255.254.0.0 | 105.10.0.10 |
| B | 105.14.128.1 | 105.14.128.20 | 255.255.192.0 | 105.10.0.10 |
| C | 105.12.0.1 | 105.12.0.20 | 255.255.0.0 | 105.10.0.10 |
| D | 105.2.0.1 | 105.2.0.20 | 255.254.0.0 | 105.10.0.10 |
| E | 105.13.0.1 | 105.13.0.20 | 255.255.0.0 | 105.10.0.10 |
| F | 105.4.0.1 | 105.4.0.20 | 255.254.0.0 | 105.10.0.10 |
| J | 94.240.0.1 | 94.240.0.20 | 255.255.0.0 | 105.10.0.10 |
| K | 105.8.0.1 | 105.8.0.20 | 255.254.0.0 | 105.10.0.10 |
| G | 105.14.0.1 | 105.14.0.20 | 255.255.128.0 | 105.10.0.10 |
| I | 105.0.0.1 | 105.0.0.20 | 255.254.0.0 | 105.10.0.10 |

## Web, DNS, and Mail Records

| Service/Record | Value |
| --- | --- |
| Web Server IP | 105.10.0.10 |
| DNS Record | cnet.com -> 105.10.0.10 |
| Mail Domain | cnet.com |
| Email Accounts | laptop0, laptop1, laptop2, laptop3, pc0, pc1 |

## Notes

- DHCP Server: `105.8.0.10`
- Web/DNS Server: `105.10.0.10`
- Mail Server: `105.12.0.10`
- DNS record used for web testing: `cnet.com -> 105.10.0.10`
- Mail domain: `cnet.com`
