# Networking Labs

A collection of Cisco IOS networking lab configurations and topology exports, covering BGP, OSPF, MPLS, DHCP, and RPVST+.

## Labs

| Lab | Folder | Description |
|-----|--------|-------------|
| BGP | [`BGP/`](BGP/) | Inter-AS eBGP (AS 99 ↔ AS 999) with iBGP over an OSPF/MPLS core (7 routers) |
| IPv4/IPv6 DHCP & RPVST+ | [`ipv4andipv6(dhcp,rpvst+)/`](ipv4andipv6(dhcp,rpvst+)/) | DHCP pools and Rapid PVST+ switching lab with UnetLab export |

## Repository Structure

```
networking_labs/
├── BGP/                          # BGP lab: show run configs for r1–r7 + topology image
│   ├── r1.txt
│   ├── r2.txt
│   ├── r3.txt
│   ├── r4.txt
│   ├── r5.txt
│   ├── r6.txt
│   ├── r7.txt
│   └── Pasted Image.png
├── ipv4andipv6(dhcp,rpvst+)/     # IPv4/IPv6 DHCP + RPVST+ lab
│   ├── csr1.txt
│   ├── csr2.txt
│   ├── switch3.txt
│   ├── switch4.txt
│   ├── switch5.txt
│   ├── switch6.txt
│   ├── Image.png
│   └── unetlab_export-20261223-165322/
│       └── ipv6_all.unl
└── README.md
```

## BGP Lab Overview

The BGP lab (`BGP/`) demonstrates inter-AS routing between two autonomous systems:

- **AS 99**: Edge routers `r1` and `r7`, each advertising a LAN prefix (`192.168.1.0/24`, `192.168.2.0/24`) via eBGP to AS 999.
- **AS 999**: Core routers `r2` and `r6` running iBGP (loopback-sourced, `next-hop-self`) over an OSPF Area 0 / MPLS transit core with `r3`, `r4`, `r5` as pure OSPF/MPLS transit routers.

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

- eBGP sessions use `allowas-in` on both AS 99 edges.
- iBGP sessions between `r2` and `r6` use Loopback0 as update-source with `next-hop-self`.
- OSPF Area 0 provides IGP reachability for loopbacks across `r2`–`r6`; `r3`'s link to `r6` is administratively shutdown.

## Usage

Each `.txt` file is a raw Cisco IOS `show running-config` output. Paste directly into a router's CLI or load into your emulator/simulator (GNS3, EVE-NG, UnetLab, CML, etc.).

The `ipv4andipv6(dhcp,rpvst+)/unetlab_export-20261223-165322/ipv6_all.unl` file is a UnetLab topology export for the DHCP/RPVST+ lab.

## License

This is a personal lab repository for learning and lab practice. Configs are provided as-is.