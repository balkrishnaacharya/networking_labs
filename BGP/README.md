# BGP Lab — Inter-AS eBGP with iBGP Core

Cisco IOS `show running-config` outputs for a 7-router BGP lab demonstrating inter-AS routing between AS 99 and AS 999.

## Topology

```
        AS 99                    AS 999                    AS 99
   +-------+                  +-------+              +-------+
   |  r1   |---172.16.1.0/30---|  r2   |      +-------|  r6   |---172.16.2.0/30---|  r7   |
   +-------+                  +-------+      |       +-------+              +-------+
  Lo0: n/a                   Lo0: 10.10.10.10|      | Lo0: 10.20.10.10      Lo0: n/a
       |              OSPF Area 0 + MPLS      |              |
       |    E0/1: 192.168.1.1/24              |    E0/1: 192.168.2.1/24
       +--------------------------------------+----------------+
```

## Routers

| Router | AS | Role | Loopback | Key Interfaces |
|--------|----|------|----------|----------------|
| r1 | 99 | eBGP edge | — | E0/0 → r2 (172.16.1.1/30), E0/1 LAN (192.168.1.1/24) |
| r2 | 999 | iBGP + eBGP edge | 10.10.10.10 | E0/0 → r1, E0/1–E0/3 → r3/r4/r5 (OSPF+MPLS) |
| r3 | — | OSPF/MPLS transit | 3.3.3.3 | E0/0 → r2, E0/1 → r6 (shutdown) |
| r4 | — | OSPF/MPLS transit | 4.4.4.4 | E0/0 → r2, E0/1 → r6 |
| r5 | — | OSPF/MPLS transit | 5.5.5.5 | E0/0 → r2, E0/1 → r6 |
| r6 | 999 | iBGP + eBGP edge | 10.20.10.10 | E0/0–E0/2 → r3/r4/r5, E0/3 → r7 (172.16.2.1/30) |
| r7 | 99 | eBGP edge | — | E0/0 → r6 (172.16.2.2/30), E0/1 LAN (192.168.2.1/24) |

## Routing Design

- **eBGP (AS 99 ↔ AS 999):** `r1` peers with `r2`, `r6` peers with `r7`. Both AS 99 edge routers advertise their LAN prefix and use `allowas-in`.
- **iBGP (AS 999):** `r2` and `r6` peer via Loopback0 (`update-source Loopback0`, `next-hop-self`).
- **IGP:** OSPF Area 0 runs on `r2`–`r6` to advertise loopbacks; MPLS is enabled on all core links. `r3`'s link to `r6` is administratively shutdown.

## Files

- `r1.txt` … `r7.txt` — Full `show running-config` output for each router
- `Pasted Image.png` — Lab topology diagram

## Usage

Paste each `.txt` file into the corresponding router's CLI, or load into your emulator (GNS3, EVE-NG, UnetLab, CML).