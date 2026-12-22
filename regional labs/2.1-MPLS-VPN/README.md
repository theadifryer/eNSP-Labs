# Lab 2.1 — MPLS L3VPN (Hub-and-Spoke)

- **Platform:** Huawei eNSP — AR-series routers (**VRP `V200R003C00`**)
- **Domains:** IS-IS Level-2 Underlay, MPLS LDP, MP-IBGP VPNv4 Route Reflection, Hub-and-Spoke MPLS L3VPN (`vpna-in` / `vpna-out` / `vpna`), OSPF & EBGP PE-CE Routing, `substitute-as` & `allow-as-loop`, Per-Instance Label Allocation

## Topology

![Lab 2.1 Topology](./topology.svg)

<details>
<summary>Original eNSP Screenshot (Reference)</summary>

![eNSP Screenshot](./diagram.png)

</details>

## Addressing & MPLS VPN Architecture

| Device | Role / Domain | `LoopBack0` (RID / LSR-ID) | Service Loopback | VPN Instances, RD / RT & Key Features | Config |
|---|---|---|---|---|---|
| **P1** (HQ) | Hub-CE (`AS 65003`) | `10.0.5.5/32` | `Lo1` `10.1.5.5/32` | Dual EBGP to `P2` over `GE0/0/0` (untagged, `.13`) and `GE0/0/0.1` (VLAN 10, `.113`); advertises `10.1.5.5/32` and transits all Spoke ↔ Spoke routes | [p1.cfg](./p1.cfg) |
| **P2** (RR) | Hub-PE & VPNv4 RR (`AS 65100`) | `10.0.6.6/32` | — | IS-IS L2 (`49.0001.0006.0006.0006.00`) + MPLS LDP; VPNv4 RR (`undo policy vpn-target`, `reflect-client` for `PE2`, `PE4`); **`vpna-in`** (`RD 10:60`, Imp `10:26 10:46`, `substitute-as`) & **`vpna-out`** (`RD 10:6060`, Exp `10:624`, `allow-as-loop 2`) | [p2.cfg](./p2.cfg) |
| **PE2** | Spoke 1 PE (`AS 65100`) | `10.0.2.2/32` | — | IS-IS L2 (`49.0001.0002.0002.0002.00`) + MPLS LDP; **`vpna`** (`RD 10:20`, `apply-label per-instance`, Exp `10:26`, Imp `10:624`); OSPF 1 (`vpn-instance vpna`) ↔ BGP mutual redistribution (`o2b` filters to `10.1.1.1/32`; `cost 20 type 2`) | [pe2.cfg](./pe2.cfg) |
| **PE4** | Spoke 2 PE (`AS 65100`) | `10.0.4.4/32` | — | IS-IS L2 (`49.0001.0004.0004.0004.00`) + MPLS LDP; **`vpna`** (`RD 10:40`, Exp `10:46`, Imp `10:624`); EBGP to `PE3` (`AS 65003`) with `substitute-as` | [pe4.cfg](./pe4.cfg) |
| **PE1** | Branch 1 / Spoke 1 CE (OSPF) | `10.0.1.1/32` | `Lo1` `10.1.1.1/32` | OSPF Process 1 Area 0 on `GE0/0/0` (`10.0.0.1/30`) and `LoopBack1` (`10.1.1.1/32`) | [pe1.cfg](./pe1.cfg) |
| **PE3** | Branch 2 / Spoke 2 CE (`AS 65003`) | `10.0.3.3/32` | `Lo1` `10.1.3.3/32` | Shares `AS 65003` with HQ (`P1`); EBGP to `PE4` (`10.0.0.26`) advertising `10.1.3.3/32` | [pe3.cfg](./pe3.cfg) |

---

## What Was Done

1. **MPLS Backbone Underlay (IS-IS Level-2 + MPLS LDP)**
   - Built an IS-IS Process 1 (`is-level level-2`, `cost-style wide`, `isis circuit-type p2p`) underlay across `P2`, `PE2`, and `PE4` advertising core links (`10.0.0.8/30`, `10.0.0.20/30`) and `LoopBack0` `/32` addresses.
   - Enabled `mpls` and `mpls ldp` globally (with `mpls lsr-id` matching `LoopBack0`) and on core interfaces to establish outer LDP LSPs across AS `65100`.
2. **MP-IBGP VPNv4 Control Plane with Route Reflection**
   - Established `LoopBack0`-sourced MP-IBGP VPNv4 sessions between `P2` (Route Reflector) and Spoke-PEs `PE2` and `PE4`.
   - Configured `undo policy vpn-target` and `reflect-client` under `ipv4-family vpnv4` on `P2` while keeping `policy vpn-target` active on `PE2` and `PE4`.
3. **Hub-and-Spoke RT Design (Split VRFs on Hub-PE `P2`)**
   - Enforced that **all Spoke ↔ Spoke traffic transits HQ (`P1`)** by separating import and export VRFs on `P2` over a single physical link using a physical interface + dot1q sub-interface:
     - **Spokes → Hub:** `PE2` exports RT `10:26` and `PE4` exports RT `10:46`. Neither spoke imports the other's RT. `P2` imports both (`10:26`, `10:46`) into **`vpna-in`** (`GE0/0/0.1`, VLAN 10, `10.0.0.114/30`) and advertises them via EBGP to Hub-CE `P1`.
     - **Hub → Spokes:** `P1` advertises its own `10.1.5.5/32` plus the spoke routes learned from `vpna-in` back to `P2` over `GE0/0/0` (untagged, `10.0.0.13/30` ↔ `.14/30`) into **`vpna-out`**. `P2` exports RT `10:624`, which both `PE2` and `PE4` import into `vpna`.
4. **PE-CE Routing & Same-AS (`AS 65003`) Loop-Handling**
   - **Branch 1 (`PE2` ↔ `PE1`, OSPF):** Bound `GE0/0/0` to `vpna` and ran `ospf 1 vpn-instance vpna` Area 0. Used `route-policy o2b` (`ip-prefix loop1`) when importing OSPF into BGP so only `10.1.1.1/32` enters VPNv4, and imported BGP back into OSPF with `cost 20 type 2`. Configured **`apply-label per-instance`** on `PE2`'s `vpna`.
   - **Branch 2 (`PE4` ↔ `PE3`, EBGP, `AS 65003`):** Because Branch 2 (`PE3`) and HQ (`P1`) share **`AS 65003`**:
     - Configured `substitute-as` on `P2` (`vpna-in` → `P1`) and `PE4` (`vpna` → `PE3`) so neither `AS 65003` CE drops routes originating from or transiting the other `AS 65003` site.
     - Configured `allow-as-loop 2` on `P2` (`vpna-out` ← `P1`) so `P2` accepts spoke routes looped back by `P1` containing `AS 65100` up to twice (`65003 65100 65100` for `PE3`'s `10.1.3.3/32` after `substitute-as` + normal EBGP prepend).

---

## Key Configurations

### Hub-PE Split VRFs, LDP & VPNv4 RR (`P2`)
```vrp
ip vpn-instance vpna-in
 ipv4-family
  route-distinguisher 10:60
  vpn-target 10:46 10:26 import-extcommunity
#
ip vpn-instance vpna-out
 ipv4-family
  route-distinguisher 10:6060
  vpn-target 10:624 export-extcommunity
#
mpls lsr-id 10.0.6.6
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip binding vpn-instance vpna-out
 ip address 10.0.0.14 255.255.255.252
#
interface GigabitEthernet0/0/0.1
 dot1q termination vid 10
 ip binding vpn-instance vpna-in
 ip address 10.0.0.114 255.255.255.252
 arp broadcast enable
#
bgp 65100
 peer 10.0.2.2 as-number 65100
 peer 10.0.2.2 connect-interface LoopBack0
 peer 10.0.4.4 as-number 65100
 peer 10.0.4.4 connect-interface LoopBack0
 #
 ipv4-family vpnv4
  undo policy vpn-target
  peer 10.0.2.2 enable
  peer 10.0.2.2 reflect-client
  peer 10.0.4.4 enable
  peer 10.0.4.4 reflect-client
 #
 ipv4-family vpn-instance vpna-in
  peer 10.0.0.113 as-number 65003
  peer 10.0.0.113 substitute-as
 #
 ipv4-family vpn-instance vpna-out
  peer 10.0.0.13 as-number 65003
  peer 10.0.0.13 allow-as-loop 2
```

### Hub-CE Dual-Interface EBGP (`P1`)
```vrp
interface GigabitEthernet0/0/0
 ip address 10.0.0.13 255.255.255.252
#
interface GigabitEthernet0/0/0.1
 dot1q termination vid 10
 ip address 10.0.0.113 255.255.255.252
 arp broadcast enable
#
bgp 65003
 router-id 10.0.5.5
 peer 10.0.0.14 as-number 65100
 peer 10.0.0.114 as-number 65100
 #
 ipv4-family unicast
  undo synchronization
  network 10.1.5.5 255.255.255.255
  peer 10.0.0.14 enable
  peer 10.0.0.114 enable
```

### Spoke 1 PE — Per-Instance Label & OSPF PE-CE (`PE2`)
```vrp
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 10:20
  apply-label per-instance
  vpn-target 10:26 export-extcommunity
  vpn-target 10:624 import-extcommunity
#
interface GigabitEthernet0/0/0
 ip binding vpn-instance vpna
 ip address 10.0.0.2 255.255.255.252
 ospf enable 1 area 0.0.0.0
#
bgp 65100
 router-id 10.0.2.2
 peer 10.0.6.6 as-number 65100
 peer 10.0.6.6 connect-interface LoopBack0
 #
 ipv4-family vpnv4
  policy vpn-target
  peer 10.0.6.6 enable
 #
 ipv4-family vpn-instance vpna
  import-route ospf 1 route-policy o2b
#
ospf 1 router-id 10.0.2.2 vpn-instance vpna
 import-route bgp cost 20 type 2
 area 0.0.0.0
#
route-policy o2b permit node 10
 if-match ip-prefix loop1
#
ip ip-prefix loop1 index 10 permit 10.1.1.1 32
```

### Spoke 2 PE — EBGP PE-CE with `substitute-as` (`PE4`)
```vrp
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 10:40
  vpn-target 10:46 export-extcommunity
  vpn-target 10:624 import-extcommunity
#
bgp 65100
 router-id 10.0.4.4
 peer 10.0.6.6 as-number 65100
 peer 10.0.6.6 connect-interface LoopBack0
 #
 ipv4-family vpnv4
  policy vpn-target
  peer 10.0.6.6 enable
 #
 ipv4-family vpn-instance vpna
  peer 10.0.0.25 as-number 65003
  peer 10.0.0.25 substitute-as
```

---

## Errors Encountered & Config Notes

- **Errors Consulted:** None logged during this lab.
- **Minor Config Notes (from exported `.cfg` files):**
  1. **`pe3.cfg` self-IP BGP peer leftover:** `bgp 65003` contains `peer 10.0.0.25 as-number 65100` (`PE3`'s own `GE0/0/0` IP) alongside the working `peer 10.0.0.26 as-number 65100` toward `PE4`. Harmless (stays `Idle`), can be cleaned up with `undo peer 10.0.0.25`.
  2. **`p2.cfg` implicit BGP Router ID:** `bgp 65100` omits an explicit `router-id 10.0.6.6` (VRP auto-selects `LoopBack0` / global router ID; setting it explicitly is good exam practice).

---

## Verification & HCIE Exam Traps

```vrp
display isis peer                                    # Confirm P2-PE2 and P2-PE4 Level-2 P2P adjacencies Up
display mpls ldp session                             # Confirm Operational LDP sessions across AS 65100
display mpls lsp                                     # Verify /32 FEC LSPs to 10.0.2.2, 10.0.4.4, 10.0.6.6
display bgp vpnv4 all peer                           # Confirm VPNv4 sessions Established on P2, PE2, PE4
display bgp vpnv4 all routing-table label            # Check VPN labels (single per-instance label on PE2)
display ip routing-table vpn-instance vpna           # On PE2/PE4: confirm 10.1.5.5 and peer branch Lo1 via P2
display ip routing-table vpn-instance vpna-in        # On P2: confirm 10.1.1.1 & 10.1.3.3 imported from spokes
display ip routing-table vpn-instance vpna-out       # On P2: confirm 10.1.5.5, 10.1.1.1, 10.1.3.3 from P1
ping -a 10.1.1.1 10.1.3.3                            # On PE1: end-to-end Spoke 1 <-> Spoke 2 reachability
tracert -a 10.1.1.1 10.1.3.3                         # Verify traffic detours through Hub-CE P1 (.113 -> .14)
```

- **Why `allow-as-loop 2` (not `1`) on `P2` `vpna-out`:** When `PE3` (`AS 65003`) advertises `10.1.3.3/32`, `P2` (`vpna-in`) runs `substitute-as` — replacing `65003` with `65100` — and then prepends its own `65100` on EBGP export to `P1`, resulting in AS-Path `65100 65100`. When `P1` sends it back into `vpna-out`, the AS-Path is `65003 65100 65100`. With `allow-as-loop 1`, `P2` would silently drop Branch 2's route while accepting Branch 1's (`65003 65100`).
- **Dot1q sub-interface ARP trap:** On Huawei AR routers, dot1q termination sub-interfaces (`GE0/0/0.1`) drop ARP broadcasts by default; omitting `arp broadcast enable` on either `P1` or `P2` prevents the `10.0.0.112/30` EBGP session from coming up.
- **Bind VRF before IP address:** Running `ip binding vpn-instance` clears any IP address already configured on the interface — always bind the VPN instance first.
- **`undo policy vpn-target` on VPNv4 RRs:** By default, VRP discards received VPNv4 routes whose RTs match no local VPN instance's import RT. Always disable VPN-target filtering on a VPNv4 Route Reflector so it can retain and reflect all client VPNv4 routes.
