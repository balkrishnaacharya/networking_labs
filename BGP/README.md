# BGP Lab: Two AS 99 Sites Across an AS 999 Core

A seven-router Cisco IOS lab for learning eBGP, iBGP, OSPF reachability, and BGP loop prevention when two remote sites use the same autonomous system number.

## Goals

- Form eBGP sessions between each AS 99 edge and the AS 999 core.
- Form an iBGP session between R2 and R6 using loopback addresses.
- Use OSPF to make the iBGP loopbacks reachable through the core.
- Advertise each site LAN with BGP and verify end-to-end connectivity.
- Explain why `allowas-in` is needed when both remote sites use AS 99.

## Topology

![BGP lab topology](Pasted%20Image.png)

| Router | AS | Role | Interfaces and addresses |
|---|---:|---|---|
| R1 | 99 | Site A edge | E0/0 `172.16.1.1/30` to R2; E0/1 `192.168.1.1/24` LAN |
| R2 | 999 | Core edge and iBGP peer | Lo0 `10.10.10.10/32`; E0/0 to R1; E0/1–E0/3 to R3–R5 |
| R3 | — | OSPF/MPLS transit | E0/0 to R2; E0/1 to R6 (`10.1.1.0/30`, enabled) |
| R4 | — | OSPF/MPLS transit | E0/0 to R2; E0/1 to R6 |
| R5 | — | OSPF/MPLS transit | E0/0 to R2; E0/1 to R6 |
| R6 | 999 | Core edge and iBGP peer | Lo0 `10.20.10.10/32`; E0/3 `172.16.2.1/30` to R7 |
| R7 | 99 | Site B edge | E0/0 `172.16.2.2/30` to R6; E0/1 `192.168.2.1/24` LAN |

The LAN hosts use `192.168.1.0/24` and `192.168.2.0/24`. The edge routers provide DHCP for their local LANs.
The R3–R6 core link (`10.1.1.0/30`) is enabled and participates in OSPF Area 0.

## Routing design

- **eBGP:** R1 peers with R2. R7 peers with R6.
- **iBGP:** R2 and R6 peer through Lo0 addresses. OSPF Area 0 provides loopback reachability. `next-hop-self` keeps advertised routes reachable across the core.
- **Same-AS sites:** Both site routers use AS 99. A route from the other site crosses AS 999 and returns with AS 99 in its AS path. BGP normally rejects that path at the receiving AS 99 router. `allowas-in` permits this intended route.
- **MPLS:** `mpls ip` is enabled on core links. This lab demonstrates IP routing with BGP; it does not configure an MPLS L3VPN.

## Files

- `r1.txt` through `r7.txt`: router running configurations.
- `Pasted Image.png`: topology diagram.
- `Pasted Image (Copy 1).png`: VPC10 successful ping to VPC11.
- `Pasted Image (Copy 2).png`: R2 BGP summary and route verification.
- `Pasted Image (Copy 3).png`: R6 BGP summary and route verification.
- `r2_showipbgp_showiproutebgp.txt`: R2 BGP neighbor and route output.
- `r6_showipbgp_showiproutebgp.txt`: R6 BGP route output.
- `unetlab_export-20261230-181350.zip`: exported lab topology.

## Load the lab

Use the configs with the matching router nodes in EVE-NG, GNS3, or a compatible Cisco IOS environment. Confirm interface names match your node image before pasting. Connect VPC10 to R1's LAN and VPC11 to R7's LAN.

## Verify

On R1, R2, R6, and R7, check BGP sessions:

```text
show ip bgp summary
```

The configured neighbors should show an established session and a prefix count, rather than `Idle`, `Active`, or a connection state.

Check learned BGP routes on R2 and R6:

```text
show ip route bgp
show ip bgp
```

From each VPC, ping the other site's host. Example from VPC10:

```text
ping 192.168.2.2
```

The included capture shows five successful replies from VPC11.

## Learning checks

1. Identify the eBGP and iBGP neighbors. What makes each session eBGP or iBGP?
2. Why do R2 and R6 need OSPF reachability to each other's loopback?
3. Trace the AS path for `192.168.1.0/24` as R7 receives it. Why does `allowas-in` matter?
4. Shut one core path and observe whether the BGP session and host ping remain up.
