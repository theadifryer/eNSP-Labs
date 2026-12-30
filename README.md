# Huawei eNSP Practical Labs

HCIE-level Huawei Datacom practical lab portfolio built and verified in **eNSP** (**AR-series** `VRP V200R003C00`, **NE40E** `VRP V800R011C00`, **CE12800** `VRP V200R005C10`, and **S5700**).

Each lab directory contains:
- Complete eNSP `.topo` project, device `vrpcfg.zip` bundles, and exported `.cfg` files
- Enhanced vector topology diagram (`topology.svg`) and rendered diagram (`diagram.png`)
- Structured lab writeup (`README.md`) covering design, key VRP configurations, troubleshooting log, verification commands, and exam traps

## Completed Labs

### HCIE (`regional labs/HCIE/`)

| Lab | Topic | Key Technologies | Writeup |
|---|---|---|---|
| **1.1** | Advanced IGP Features | Multi-Area OSPF, IS-IS (L1/L2), BFD for OSPF/IS-IS, OSPF IP FRR (LFA), ECMP Control, ABR Type-3 LSA Filtering | [1.1-adv-igp-features/README.md](./regional%20labs/HCIE/1.1-adv-igp-features/README.md) |
| **1.2** | Advanced BGP Features | LoopBack0 EBGP (MD5 + GTSM), IBGP Route Reflection, BGP Communities, AS-Path & Route-Policy Filtering, BGP ORF | [1.2-adv-bgp-features/README.md](./regional%20labs/HCIE/1.2-adv-bgp-features/README.md) |
| **2.1** | MPLS L3VPN (Hub-and-Spoke) | IS-IS L2 Underlay, MPLS LDP, MP-IBGP VPNv4 RR, Hub-and-Spoke Split VRFs (`vpna-in`/`vpna-out`), OSPF & EBGP PE-CE, `substitute-as` & `allow-as-loop`, Per-Instance Label | [2.1-MPLS-VPN/README.md](./regional%20labs/HCIE/2.1-MPLS-VPN/README.md) |
| **3.1** | EVPN L3VPNv4 over MPLS (Hub-and-Spoke) | Hybrid 3 × NE40E + 3 × AR, IS-IS L2 + MPLS LDP, EVPN Type 5 RR (`P2`), Split VRFs (`vpn_in`/`vpn_out` over dot1q VLAN 10), OSPF & EBGP PE-CE, `substitute-as` & `allow-as-loop 2` | [3.1-EVPN-L3VPNv4-over-MPLS/README.md](./regional%20labs/HCIE/3.1-EVPN-L3VPNv4-over-MPLS/README.md) |
| **4.1** | Pure-IPv6 Multi-Protocol Routing | 6 × AR (VRP 5, zero IPv4), OSPFv3 Area 0 (`instance 1`), IPv6-Only IS-IS L2 MT (P2P), Mutual OSPFv3 ↔ IS-IS Redistribution, BGP4+ RR (`next-hop-local`) & Multihop EBGP4+ | [4.1-IPv6-routing/README.md](./regional%20labs/HCIE/4.1-IPv6-routing/README.md) |
| **5.1** | Static L2 VXLAN Campus Fabric | 3 × CE12800 + 2 × S5700 + 2 × PC, OSPF Area 0 Underlay (`Vlanif12`/`23`), VXLAN-Free Spine (`Border`), Direct Static VXLAN (`BD 10` ↔ `VNI 10000`), Tagged Access (`VLAN 100` → `GE1/0/9.100 mode l2`) | [5.1-L2-static-VXLAN/README.md](./regional%20labs/HCIE/5.1-L2-static-VXLAN/README.md) |
| **5.2** | Centralized VXLAN L3 Gateway | 3 × CE12800 + 2 × S5700 + 2 × PC, OSPF Area 0 Underlay, Centralized L3 GW on `Border` (`Vbdif10`/`Vbdif20`), Static VXLAN (`VNI 10000`/`20000`), Tagged Access (`VLAN 100`/`200`) | [5.2-L3-centralized-VXLAN-GW/README.md](./regional%20labs/HCIE/5.2-L3-centralized-VXLAN-GW/README.md) |
| **5.3** | Distributed VXLAN Gateway (BGP EVPN) | 3 × CE12800 + 2 × S5700 + 2 × PC, OSPF Area 0 Underlay, VXLAN/BGP-Free Spine (`Border`), IBGP EVPN (`AS 100`, `advertise irb`), Dynamic VXLAN (`L2VNI 10000`/`20000` + `L3VNI 1020`), Anycast `Vbdif10`/`20` | [5.3-L3-distributed-VXLAN-GW/README.md](./regional%20labs/HCIE/5.3-L3-distributed-VXLAN-GW/README.md) |
| **Inter-AS Opt A** | Inter-AS MPLS L3VPN (Option A) | Multi-AS OSPF + MPLS LDP (BGP-Free Core), MP-IBGP VPNv4, Back-to-Back VRF (`vpna`), Independent RD/RT per AS (`1:1` / `2:2`), PE-CE & ASBR-ASBR EBGP | [inter-as-vpn-optA/README.md](./regional%20labs/HCIE/inter-as-vpn-optA/README.md) |
| **Inter-AS Opt B** | Inter-AS MPLS L3VPN (Option B) | Multi-AS OSPF + MPLS LDP (BGP-Free Core), MP-IBGP & MP-EBGP VPNv4, VRF-Free ASBR Label Swapping (`undo policy vpn-target`, `apply-label per-nexthop`), Matched RT (`1:1`) | [inter-as-vpn-optB/README.md](./regional%20labs/HCIE/inter-as-vpn-optB/README.md) |
| **Inter-AS Opt C (Sol. 1)** | Inter-AS MPLS L3VPN (Option C · Sol. 1) | Multi-AS OSPF + MPLS LDP (BGP-Free Core), RFC 3107 BGP-LU (`label-route-capability`, `policy1`/`policy2`), Direct Multihop MP-EBGP VPNv4 (`PE1` ↔ `PE2`), 3-Label Stack | [inter-as-vpn-optC-solution1/README.md](./regional%20labs/HCIE/inter-as-vpn-optC-solution1/README.md) |
| **Inter-AS Opt C (Sol. 2)** | Inter-AS MPLS L3VPN (Option C · Sol. 2) | Multi-AS OSPF + MPLS LDP, LDP-to-BGP-LU Stitching (`import-route bgp`, `lsp-trigger bgp-label-route`), Inter-AS VPNv4 RRs (`next-hop-invariable`), 2-Label Stack | [inter-as-vpn-optC-solution2/README.md](./regional%20labs/HCIE/inter-as-vpn-optC-solution2/README.md) |
| **L2-EVPN** | BD-Mode EVPN L2VPN (Active-Active) | NE40E + CE12800 (VRP 8), OSPF + MPLS LDP, BD-Mode EVPN (`BD 10`), E-Trunk (`force-master`) + Shared ESI Dual-Homing, Local-Remote MAC FRR, BGP EVPN Types 1–4 | [L2-evpn/README.md](./regional%20labs/HCIE/L2-evpn/README.md) |
| **L3-EVPN** | EVPN L3VPN over MPLS (Type 5) | NE40E + S5700, OSPF + MPLS LDP (BGP-Free Core), EVPN L3VPN (`evpn mpls routing-enable`), EVPN-Scoped RTs (`vpn-target ... evpn`), BGP EVPN Type 5 (`advertise l2vpn evpn`) | [L3-evpn/README.md](./regional%20labs/HCIE/L3-evpn/README.md) |
| **Dual-Stack OSPF** | Dual-Stack Multi-Area OSPF (v2 + v3) | 5 × AR + SW1 (VRP 5), Parallel OSPFv2 & OSPFv3 across Areas 1/0/2, Area 0 Broadcast MA DR/BDR Election, ABR Type-3 & OSPFv3 Types 1/2/3/8/9 LSAs | [DualStack-OSPF-basic-config/README.md](./regional%20labs/HCIE/DualStack-OSPF-basic-config/README.md) |
| **Dual-Stack IS-IS** | Dual-Stack IS-IS Multi-Topology (MT) | 4 × AR (VRP 5), IS-IS Level-2 (`Area 49.0001`), Multi-Topology (`ipv6 enable topology ipv6`, MT-ID 0 & 2), Independent IPv4/IPv6 SPF & Cost Steering (`isis cost` vs. `isis ipv6 cost`) | [DualStack-ISIS-basic-config/README.md](./regional%20labs/HCIE/DualStack-ISIS-basic-config/README.md) |
| **Dual-Stack BGP** | Dual-Stack EBGP (IPv4 + BGP4+ IPv6) | 2 × AR (VRP 5), Inter-AS EBGP (`AS 65001` ↔ `AS 65002`), Native IPv4 & IPv6 `ipv6-family unicast` Peering (`MP_REACH_NLRI`), `/32` & `/128` Loopback Exchange | [DualStack-BGP-basic-config/README.md](./regional%20labs/HCIE/DualStack-BGP-basic-config/README.md) |
| **Static VXLAN (L2)** | Static L2 VXLAN (Same-Subnet BD 10) | 2 × CE12800 (VRP 8) + 3 × PC, L3 Underlay (`undo portswitch`), `BD 10` ↔ `VNI 10000`, `Nve1` Head-End Peer-List Replication, L2 Sub-Interfaces (`mode l2`, `encapsulation untag`) | [Static-VXLAN-basic-config-L2/README.md](./regional%20labs/HCIE/Static-VXLAN-basic-config-L2/README.md) |
| **Static VXLAN (L3 Centralized)** | Static L3 VXLAN (Centralized GW) | 3 × CE12800 (VRP 8) + 2 × PC, OSPF Area 0 Underlay, Centralized L3 GW on `SW3` (`Vbdif100`/`Vbdif200`), Pure L2 Leaf VTEPs (`VNI 10000`/`20000`), Inter-Subnet VXLAN Routing | [Static-VXLAN-basic-config-L3-centralized/README.md](./regional%20labs/HCIE/Static-VXLAN-basic-config-L3-centralized/README.md) |

## Repository Layout

```text
.
├── .gitignore
├── README.md
└── regional labs/
    └── HCIE/
        ├── 1.1-adv-igp-features/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── 1.1-adv-igp-features.topo
        │   └── p1.cfg .. pe4.cfg (+ eNSP device folders)
        ├── 1.2-adv-bgp-features/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── 1.2-adv-bgp-features.topo
        │   └── p1.cfg .. pe4.cfg (+ eNSP device folders)
        ├── 2.1-MPLS-VPN/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── 2.1-MPLS-VPN.topo
        │   └── p1.cfg .. pe4.cfg (+ eNSP device folders)
        ├── 3.1-EVPN-L3VPNv4-over-MPLS/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── 3.1-EVPN-L3VPNv4-over-MPLS.topo
        │   └── p1.cfg .. pe4.cfg (+ eNSP device folders)
        ├── 4.1-IPv6-routing/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── 4.1-IPv6-routing.topo
        │   └── p1.cfg .. pe4.cfg (+ eNSP device folders)
        ├── 5.1-L2-static-VXLAN/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── 5.1-L2-static-VXLAN.topo
        │   └── acc_1.cfg .. edge_2.cfg (+ eNSP device folders)
        ├── 5.2-L3-centralized-VXLAN-GW/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── 5.2-L3-centralized-VXLAN-GW.topo
        │   └── acc_1.cfg .. edge_2.cfg (+ eNSP device folders)
        ├── 5.3-L3-distributed-VXLAN-GW/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── 5.3-L3-distributed-VXLAN-GW.topo
        │   └── acc_1.cfg .. edge_2.cfg (+ eNSP device folders)
        ├── DualStack-BGP-basic-config/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── DualStack-BGP-basic-config.topo
        │   └── r1.cfg .. r2.cfg (+ eNSP device folders)
        ├── DualStack-ISIS-basic-config/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── DualStack-ISIS-basic-config.topo
        │   └── r1.cfg .. r4.cfg (+ eNSP device folders)
        ├── DualStack-OSPF-basic-config/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── DualStack-OSPF-basic-config.topo
        │   └── r1.cfg .. r5.cfg (+ eNSP device folders)
        ├── inter-as-vpn-optA/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── inter-as-vpn-optA.topo
        │   └── ce1.cfg .. ce2.cfg (+ eNSP device folders)
        ├── inter-as-vpn-optB/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── inter-as-vpn-optB.topo
        │   └── ce1.cfg .. ce2.cfg (+ eNSP device folders)
        ├── inter-as-vpn-optC-solution1/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── inter-as-vpn-optC.topo
        │   └── ce1.cfg .. ce2.cfg (+ eNSP device folders)
        ├── inter-as-vpn-optC-solution2/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── inter-as-vpn-optC-solution2.topo
        │   └── ce1.cfg .. rr2.cfg (+ eNSP device folders)
        ├── L2-evpn/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── L2-evpn.topo
        │   └── ce1.cfg .. pe3.cfg (+ eNSP device folders)
        ├── L3-evpn/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── L3-evpn.topo
        │   └── ce1.cfg .. pe2.cfg (+ eNSP device folders)
        ├── Static-VXLAN-basic-config-L2/
        │   ├── README.md
        │   ├── topology.svg
        │   ├── diagram.png
        │   ├── Static-VXLAN-basic-config-L2.topo
        │   └── sw1.cfg .. sw2.cfg (+ eNSP device folders)
        └── Static-VXLAN-basic-config-L3-centralized/
            ├── README.md
            ├── topology.svg
            ├── diagram.png
            ├── Static-VXLAN-basic-config-L3-centralized.topo
            └── sw1.cfg .. sw3.cfg (+ eNSP device folders)
```

> **Note:** Official Huawei study guide PDFs are kept locally in `PDFs/` and excluded via `.gitignore`.
