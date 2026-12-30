# Lab 3.1 — EVPN L3VPNv4 over MPLS (Hub-and-Spoke Split VRF)

- **Platform:** Huawei eNSP — **3 × NE40E** (**VRP `V800R011C00SPC607B607`** for EVPN PEs `PE2`, `P2`, `PE4`) + **3 × AR** (**VRP `V200R003C00`** for CEs `PE1`, `P1`, `PE3`)
- **Reference:** *HCIE-Datacom V1.0 Lab Guide (VRP)* — Section 3.1 *EVPN L3VPNv4 over MPLS* (`p. 71–91`)
- **Domains:** IS-IS Level-2 + MPLS LDP Underlay, EVPN L3VPNv4 (`evpn mpls routing-enable`, `vpn-target ... evpn`, `advertise l2vpn evpn`), EVPN Type 5 Route Reflection (`P2`), Hub-and-Spoke Split VRFs (`vpn_in` / `vpn_out` over dot1q VLAN 10 sub-interface), Mixed PE-CE Routing (OSPF + EBGP), `substitute-as` & `allow-as-loop 2`

## Topology

![Lab 3.1 EVPN L3VPNv4 Topology](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & EVPN Hub-and-Spoke Architecture

*(Note: `PE1`, `P1`, and `PE3` are named `PE*`/`P*` to match the shared 6-router rack in the HCIE Lab Guide, but functionally act as the 3 customer edge routers—allowing lightweight VRP 5 ARs instead of 6 `NE40E` VMs.)*

| Device | Model / Role | `LoopBack0` / `LoopBack1` | Interfaces & Subnets | VRF / EVPN / Routing Configuration | Config |
|---|---|---|---|---|---|
| **PE1** | `AR` · Branch 1 CE | `Lo0`: `10.0.1.1/32`<br>`Lo1`: `10.1.1.1/32` *(Service)* | `GE0/0/0`: `10.0.0.1/30` | Plain OSPF Process 1 Area 0 (`GE0/0/0`, `Lo0`, `Lo1`); no MPLS/VRF/EVPN | [pe1.cfg](./pe1.cfg) |
| **PE2** | `NE40E` · Branch 1 Spoke PE (`AS 65100`) | `Lo0`: `10.0.2.2/32` *(LSR-ID / RID)* | `Eth1/0/0`: `10.0.0.2/30` (`vpna`, OSPF)<br>`Eth1/0/1`: `10.0.0.9/30` (IS-IS L2 / LDP) | `vpna` (`RD 10:20`, **ERT `10:26`**, **IRT `10:624`** `evpn`, `evpn mpls routing-enable`); `import-route ospf 1 route-policy o2b` (`10.1.1.1/32`); `advertise l2vpn evpn`; OSPF `import-route bgp cost 20 type 2` | [pe2.cfg](./pe2.cfg) |
| **P2** | `NE40E` · HQ Hub PE & EVPN RR (`AS 65100`) | `Lo0`: `10.0.6.6/32` *(LSR-ID / RID)* | `Eth1/0/0`: `10.0.0.14/30` (`vpn_out`)<br>`Eth1/0/0.1` (`dot1q 10`): `10.0.0.114/30` (`vpn_in`)<br>`Eth1/0/1`: `10.0.0.10/30` (IS-IS / LDP)<br>`Eth1/0/2`: `10.0.0.21/30` (IS-IS / LDP) | **`vpn_in`** (`RD 10:60`, **IRT `10:26, 10:46`** `evpn`, `peer .113 substitute-as`);<br>**`vpn_out`** (`RD 10:6060`, **ERT `10:624`** `evpn`, `peer .13 allow-as-loop 2`);<br>`l2vpn-family evpn`: `undo policy vpn-target`, `reflect-client` for `PE2` & `PE4` | [p2.cfg](./p2.cfg) |
| **P1** | `AR` · HQ Hub CE (`AS 65003`) | `Lo0`: `10.0.5.5/32`<br>`Lo1`: `10.1.5.5/32` *(Service)* | `GE0/0/0`: `10.0.0.13/30`<br>`GE0/0/0.1` (`dot1q 10`): `10.0.0.113/30` (`arp broadcast enable`) | `bgp 65003` peering with `10.0.0.14` (`vpn_out`) & `10.0.0.114` (`vpn_in`); `network 10.1.5.5/32`; hairpins Branch 1 ↔ Branch 2 traffic through HQ | [p1.cfg](./p1.cfg) |
| **PE4** | `NE40E` · Branch 2 Spoke PE (`AS 65100`) | `Lo0`: `10.0.4.4/32` *(LSR-ID / RID)* | `Eth1/0/0`: `10.0.0.26/30` (`vpna`)<br>`Eth1/0/1`: `10.0.0.22/30` (IS-IS L2 / LDP) | `vpna` (`RD 10:40`, **ERT `10:46`**, **IRT `10:624`** `evpn`, `evpn mpls routing-enable`); EBGP `peer 10.0.0.25 as-number 65003` + **`substitute-as`**; `advertise l2vpn evpn` | [pe4.cfg](./pe4.cfg) |
| **PE3** | `AR` · Branch 2 CE (`AS 65003`) | `Lo0`: `10.0.3.3/32`<br>`Lo1`: `10.1.3.3/32` *(Service)* | `GE0/0/0`: `10.0.0.25/30` | `bgp 65003` peering with `10.0.0.26`; `network 10.1.3.3/32`; no MPLS/VRF/EVPN | [pe3.cfg](./pe3.cfg) |

---

## What Was Done

1. **IS-IS Level-2 & MPLS LDP Backbone (`PE2` – `P2` – `PE4`)**
   - Built an IS-IS Level-2 wide-metric P2P backbone across `10.0.0.8/30` and `10.0.0.20/30` with `/32` `LoopBack0` interfaces and MPLS LDP LSPs (`PE2` ↔ `P2` ↔ `PE4`), minimizing VM overhead by running only the 3 EVPN PEs as `NE40E` and the 3 CEs as `AR`.
2. **EVPN Type 5 Control Plane & Route Reflection (`l2vpn-family evpn`)**
   - Configured `P2` (`10.0.6.6`) as the BGP `AS 65100` `l2vpn-family evpn` Route Reflector (`undo policy vpn-target`, `reflect-client` for `PE2` and `PE4`).
   - Replaced Lab 2.1's `ipv4-family vpnv4` with EVPN Type 5 IP Prefix routing by adding **`evpn`** to every `vpn-target`, **`evpn mpls routing-enable`** inside every VRF, and **`advertise l2vpn evpn`** under every BGP VPN instance.
3. **Hub-and-Spoke Split VRFs & Same-AS Loop Control**
   - Isolated spoke imports and hub re-injection on `P2` using **`vpn_in`** (`Eth1/0/0.1`, `vlan-type dot1q 10`, importing `10:26` & `10:46`) and **`vpn_out`** (`Eth1/0/0`, exporting `10:624`).
   - Solved the dual same-AS loop problem (`P1` and `PE3` share `AS 65003`; traffic also re-enters `AS 65100` at `P2` `vpn_out`) with `substitute-as` on `P2` `vpn_in` and `PE4` `vpna`, plus **`allow-as-loop 2`** on `P2` `vpn_out`.
4. **Branch 1 OSPF ↔ EVPN Filtering & Verification**
   - Filtered OSPF-to-BGP redistribution on `PE2` via `ip ip-prefix Loop1` (`10.1.1.1/32`) and `route-policy o2b`, and redistributed EVPN-learned routes back into OSPF (`cost 20 type 2`). Verified full Hub-and-Spoke connectivity and 6-hop transit through `P1` (`PE3` → `PE4` → `P2` → `P1` → `P2` → `PE2` → `PE1`).

---

## Key Configurations

### Hub PE & EVPN RR (`P2` · `NE40E` VRP 8)
```vrp
ip vpn-instance vpn_in
 ipv4-family
  route-distinguisher 10:60
  vpn-target 10:46 import-extcommunity evpn
  vpn-target 10:26 import-extcommunity evpn
  evpn mpls routing-enable
#
ip vpn-instance vpn_out
 ipv4-family
  route-distinguisher 10:6060
  vpn-target 10:624 export-extcommunity evpn
  evpn mpls routing-enable
#
interface Ethernet1/0/0
 undo shutdown
 ip binding vpn-instance vpn_out
 ip address 10.0.0.14 255.255.255.252
#
interface Ethernet1/0/0.1
 vlan-type dot1q 10
 ip binding vpn-instance vpn_in
 ip address 10.0.0.114 255.255.255.252
#
bgp 65100
 router-id 10.0.6.6
 peer 10.0.2.2 as-number 65100
 peer 10.0.2.2 connect-interface LoopBack0
 peer 10.0.4.4 as-number 65100
 peer 10.0.4.4 connect-interface LoopBack0
 #
 ipv4-family vpn-instance vpn_in
  advertise l2vpn evpn
  peer 10.0.0.113 as-number 65003
  peer 10.0.0.113 substitute-as
 #
 ipv4-family vpn-instance vpn_out
  advertise l2vpn evpn
  peer 10.0.0.13 as-number 65003
  peer 10.0.0.13 allow-as-loop 2
 #
 l2vpn-family evpn
  undo policy vpn-target
  peer 10.0.2.2 enable
  peer 10.0.2.2 reflect-client
  peer 10.0.4.4 enable
  peer 10.0.4.4 reflect-client
```

### Spoke PE (`PE2` · `NE40E`; `PE4` mirrors with `RD 10:40`, ERT `10:46`, EBGP `substitute-as`)
```vrp
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 10:20
  vpn-target 10:26 export-extcommunity evpn
  vpn-target 10:624 import-extcommunity evpn
  evpn mpls routing-enable
#
bgp 65100
 router-id 10.0.2.2
 peer 10.0.6.6 as-number 65100
 peer 10.0.6.6 connect-interface LoopBack0
 #
 ipv4-family vpn-instance vpna
  import-route ospf 1 route-policy o2b
  advertise l2vpn evpn
 #
 l2vpn-family evpn
  policy vpn-target
  peer 10.0.6.6 enable
#
ospf 1 router-id 10.0.2.2 vpn-instance vpna
 import-route bgp cost 20 type 2
 area 0.0.0.0
#
route-policy o2b permit node 10
 if-match ip-prefix Loop1
ip ip-prefix Loop1 index 10 permit 10.1.1.1 32
```

### HQ Hub CE (`P1` · `AR` VRP 5 — Key Sub-Interface Difference)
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
 ipv4-family unicast
  network 10.1.5.5 255.255.255.255
  peer 10.0.0.14 enable
  peer 10.0.0.114 enable
```

---

## Errors Encountered & Fixes

1. **`P1` (`AR`, VRP 5) `GigabitEthernet0/0/0.1` missing `arp broadcast enable`:**
   - **Symptom:** `P1` ↔ `P2` `vpn_in` EBGP session (`10.0.0.113` ↔ `10.0.0.114`) failed to come up, preventing all branch routes from reaching HQ (`P1`).
   - **Root Cause:** Unlike `NE40E` VRP 8 (`vlan-type dot1q 10`), Huawei AR VRP 5 dot1q termination sub-interfaces drop ARP broadcasts until `arp broadcast enable` is explicitly added.
   - **Fix:** Added `arp broadcast enable` under `P1` `GE0/0/0.1`.
2. **`P2` `Ethernet1/0/1` (facing `PE2`) missing `mpls` and `mpls ldp`:**
   - **Symptom:** No LDP session/LSP formed between `P2` (`10.0.6.6`) and `PE2` (`10.0.2.2`), breaking tunnel recursion for Branch 1 EVPN routes.
   - **Fix:** Added `mpls` and `mpls ldp` under `P2` `Ethernet1/0/1` + `commit`.
3. **`P2` `vpn_out` configured with default `allow-as-loop` (= `1`) instead of `allow-as-loop 2`:**
   - **Symptom:** `10.1.1.1/32` (`AS-Path: 65003 65100`) was accepted on `P2` `vpn_out`, but `10.1.3.3/32` (`AS-Path: 65003 65100 65100` — two `65100` entries after `vpn_in`'s `substitute-as` replaced `65003` and prepended `65100`) was silently dropped.
   - **Fix:** Changed to `peer 10.0.0.13 allow-as-loop 2` (and removed unnecessary `substitute-as` on `vpn_out`, plus corrected duplicate `isis 1` `is-name PE2` → `is-name P2`).
4. **VRP 8 display note — `NextHop = 0.0.0.0` in `P2`'s `display bgp evpn all routing-table`:**
   - **Observation:** On eNSP `NE40E V800R011C00SPC607B607`, locally originated EVPN Type 5 routes (`vpn_in` / `vpn_out`) display `NextHop = 0.0.0.0` (rather than `10.0.0.13`/`10.0.0.113` as shown in the Lab Guide's newer VRP 8 image). Confirmed normal—the real CE next hops remain in `display bgp vpnv4 vpn-instance vpn_out routing-table` and `P2` advertises `10.0.6.6` to `PE2`/`PE4`.

---

## Verification & HCIE Exam Traps

```vrp
# Backbone underlay (on P2):
display isis peer                                        # PE2 & PE4 Up (Level-2, P2P)
display mpls ldp session                                 # Both 10.0.2.2 & 10.0.4.4 Operational

# EVPN Type 5 & Hub-and-Spoke routing (on P2):
display bgp evpn peer                                    # PE2 & PE4 Established
display bgp evpn all routing-table                       # 6 Type 5 routes across RDs 10:20, 10:40, 10:60, 10:6060
display bgp vpnv4 vpn-instance vpn_out routing-table     # 10.1.1.1/32 (65003 65100?), 10.1.3.3/32 (65003 65100 65100i), 10.1.5.5/32

# Spoke & End-to-End validation:
display bgp routing-table                                # On PE3: 10.1.1.1/32 (65100 65100 65100?) & 10.1.5.5/32 (65100 65100i)
display ospf routing                                     # On PE1: ASE Type-2 cost 20 routes for 10.1.3.3/32 & 10.1.5.5/32
ping -a 10.1.3.3 10.1.1.1                                # On PE3: verify cross-branch reachability
tracert -a 10.1.3.3 10.1.1.1                             # Must show 6 hops transiting HQ P1 (10.0.0.13 -> 10.0.0.114)
```

- **Why `allow-as-loop 2` (not `1`) is mandatory on Hub `vpn_out`:** Whenever a spoke CE shares the same AS as the Hub CE (`AS 65003`), `vpn_in`'s `substitute-as` turns `65003` into `65100` *and* EBGP prepends `65100` again—producing **two** occurrences of `65100` when the Hub CE reflects it back into `vpn_out`.
- **Hybrid `NE40E` + `AR` syntax trap:** `NE40E` uses `vlan-type dot1q <vid>` on L3 sub-interfaces with ARP working out of the box; VRP 5 `AR` uses `dot1q termination vid <vid>` and **requires `arp broadcast enable`**.
- **Lab Guide errata (p. 72 Step 4):** Says *"Create VPN instances on P1"*—the split VRFs (`vpn_in` / `vpn_out`) actually belong on **`P2`**.
