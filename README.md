# Neoterix Labs — Progressive CCNA, CCNP & CCIE EVE-NG Topologies

**Neoterix Labs** ([neoterixlabs.com](https://neoterixlabs.com)) publishes cumulative, continuous multi-region EVE-NG network architecture workbooks and ready-to-import `.UNL` topologies covering **CCNA, CCNP Enterprise, CCIE Enterprise Infrastructure (EI), and CCIE Service Provider (SP)**.

Unlike isolated 3-router mini-labs, every phase builds cumulatively on the same living backbone—running smoothly on standard **16–32 GB RAM** EVE-NG Community or Pro workstations.

## Free Test Topologies Included in This Repository

Import either empty `.UNL` file directly into your EVE-NG Community/Pro server to verify node layout, cabling, and Cisco IOL/vIOS image boot compatibility before downloading full workbooks:

| File | Series | Nodes | Scope | RAM Requirement |
| :--- | :--- | :---: | :--- | :---: |
| `Series-01-Enterprise-39-Node-Sample-Empty.unl` | **Series 01: The Living Enterprise Backbone** (51 Phases) | 39 Nodes (27R + 6SW + 6VPC) | 8 Regions (VAN, TOR, TYO, YYC, SEA, ORD, YUL, SIN), Multi-Area OSPF, EIGRP, Full-Mesh iBGP, Multi-AS eBGP, MPLS LDP, MP-BGP VPNv4, Dual-Hub AES-256 DMVPN Phase 3, IPv6, PIM-SM Multicast | 16 GB min (24–32 GB ideal) |
| `Series-02-Carrier-SP-24-Node-Sample-Empty.unl` | **Series 02: Transatlantic Carrier Backbone & MPLS-TE** (40 Phases) | 24 Nodes (22R + 2 Linux) | AS 100 Toronto ↔ AS 200 Frankfurt, Multi-Area IS-IS, MPLS LDP, RSVP-TE Sub-50ms FRR, SR-MPLS & TI-LFA, Inter-AS Option A/B/C + BGP-LU, Carrier Supporting Carrier (CSC) | 8–12 GB min (16 GB ideal) |

## Quick Import Guide (EVE-NG)

1. Download either `.unl` file from this repository.
2. Open your EVE-NG web UI → **Import external labs** → select the `.unl` file.
3. Verify all nodes and interconnects render on the canvas and test booting your Cisco IOL/vIOS images.

## Official Resources & Full Workbooks

- **All 91 Interactive Lab Walkthroughs & Architecture Guides:** [https://neoterixlabs.com](https://neoterixlabs.com)
- **Master Workbooks, Sample PDFs & Complete EVE-NG Kits:** [https://neoterixlabs.com](https://neoterixlabs.com)
- **Author & Principal Network Architect:** Alper Apaydin (`info@neoterixlabs.com`)
