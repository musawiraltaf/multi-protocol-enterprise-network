# Routing Domains and Redistribution

## Routing Blocks

| Routing Block | Routers | Purpose |
| --- | --- | --- |
| OSPF Area 1 | Router6, Router3, Router0, Router4, Router5 | Networks A, B, C and first block routing. |
| EIGRP AS 5 | Router5, Router8, Router9, Router10, Router11, Router12, Router13 | Central block routing for Networks D, E, F. |
| OSPF Area 2 | Router13, Router14, Router15, Router16, Router21 | Right-side block routing for Networks G, H, I. |
| RIP v2 | Router21, Router17, Router18, Router19, Router20 | Bottom block routing for Networks J and K. |
| Figure 3: OSPF Area 1 verification | Figure 3: OSPF Area 1 verification | Figure 3: OSPF Area 1 verification |
| Figure 4: EIGRP verification - run show ip eigrp neighbors on Router9. | Figure 4: EIGRP verification - run show ip eigrp neighbors on Router9. | Figure 4: EIGRP verification - run show ip eigrp neighbors on Router9. |
| Figure 5: OSPF Area 2 verification | Figure 5: OSPF Area 2 verification | Figure 5: OSPF Area 2 verification |
| Figure 6: RIP verification | Figure 6: RIP verification | Figure 6: RIP verification |

## Redistribution Boundary Routers

| Boundary Router | Connected Domains | Purpose |
| --- | --- | --- |
| Router5 | OSPF Area 1 <-> EIGRP AS 5 | Allows first block to reach EIGRP block. |
| Router13 | EIGRP AS 5 <-> OSPF Area 2 | Allows EIGRP block to reach OSPF Area 2. |
| Router21 | OSPF Area 2 <-> RIP v2 | Allows right-side block to reach RIP block. |
| Figure 7: End-to-end routing after redistribution | Figure 7: End-to-end routing after redistribution | Figure 7: End-to-end routing after redistribution |

## Design Note

The topology is split into four routing regions: OSPF Area 1, EIGRP AS 5, OSPF Area 2, and RIP v2. Redistribution is configured only on boundary routers so each domain can learn routes from the adjacent domain without flattening the entire network into one protocol.
