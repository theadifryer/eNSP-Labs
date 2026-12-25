# BD-Mode EVPN L2VPN — Active-Active Dual-Homing (E-Trunk + ESI)

- **Platform:** Huawei eNSP — **NE40E** routers (**VRP `V800R011C00SPC607B607`**) & **CE12800** switches (**VRP `V200R005C10SPC607B607`**)
- **Reference:** *HCIE-Datacom V1.0 Training Material* — EVPN Fundamentals and Configuration, Example for Configuring Eth-Trunk Sub-interfaces to Access a BD EVPN (`p. 610–618`)
- **Domains:** OSPF Area 0 + MPLS LDP Underlay, BD-Mode EVPN (`BD 10` / `vpna`), Dual-Homed Active-Active via E-Trunk (`force-master`) & Shared ESI, Local-Remote MAC FRR (`vlan-extend private/redirect`), Full-Mesh BGP EVPN (`l2vpn-family evpn`), Symmetric `rewrite pop single`

## Topology

![BD-Mode EVPN Topology](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & EVPN Architecture

| Device | Model / Role | `LoopBack0` (RID / LSR-ID / EVPN Src) | Interfaces & Subnets | EVPN / E-Trunk / L2 Configuration | Config |
|---|---|---|---|---|---|
| **CE1** | `CE12800` · Site 1 (Dual-Homed) | `Vlanif2`: `192.168.1.1/24` *(MAC `707b-e8c5-5546`)* | `GE1/0/0` → `PE1` `Eth1/0/0`<br>`GE1/0/1` → `PE2` `Eth1/0/0` | `Eth-Trunk10` (`mode lacp-static`, trunk allowing `VLAN 2`); both `GE1/0/0` & `GE1/0/1` `Selected` via shared E-Trunk LACP System-ID `00e0-fc00-0000` | [ce1.cfg](./ce1.cfg) |
| **PE1** | `NE40E` · Dual-Homed PE (`AS 100`) | `10.0.1.1/32` | `Eth1/0/0`: `Eth-Trunk10` (L2)<br>`Eth1/0/1`: `10.0.0.1/30` (OSPF/LDP) | `vpna` (`bd-mode`, `RD 100:1`, `RT 1:1`); `BD 10`; `Eth-Trunk10.1 mode l2` (`dot1q vid 2`, `rewrite pop single`); **`E-Trunk 1`** (`peer 10.0.2.2`, `force-master`); **ESI `0000.1111.2222.1111.1111`**; local-remote FRR | [pe1.cfg](./pe1.cfg) |
| **PE2** | `NE40E` · Dual-Homed PE (`AS 100`) | `10.0.2.2/32` | `Eth1/0/0`: `Eth-Trunk10` (L2)<br>`Eth1/0/1`: `10.0.0.5/30` (OSPF/LDP) | `vpna` (`bd-mode`, `RD 200:1`, `RT 1:1`); `BD 10`; `Eth-Trunk10.1 mode l2` (`dot1q vid 2`, `rewrite pop single`); **`E-Trunk 1`** (`peer 10.0.1.1`, `force-master`); **ESI `0000.1111.2222.1111.1111`**; local-remote FRR | [pe2.cfg](./pe2.cfg) |
| **PE3** | `NE40E` · Remote Single-Homed PE (`AS 100`) | `10.0.3.3/32` | `Eth1/0/1`: `10.0.0.2/30` (OSPF/LDP)<br>`Eth1/0/2`: `10.0.0.6/30` (OSPF/LDP)<br>`Eth1/0/0`: `Eth-Trunk10` (L2) | `vpna` (`bd-mode`, `RD 300:1`, `RT 1:1`); `BD 10`; `Eth-Trunk10.1 mode l2` (`dot1q vid 2`, `rewrite pop single`); **No ESI & No E-Trunk** (single-homed to `CE2`) | [pe3.cfg](./pe3.cfg) |
| **CE2** | `CE12800` · Site 2 (Single-Homed) | `Vlanif2`: `192.168.1.2/24` *(MAC `707b-e876-6f93`)* | `GE1/0/0` → `PE3` `Eth1/0/0` | `Eth-Trunk10` (`mode lacp-static`, trunk allowing `VLAN 2`); `GE1/0/0` `Selected` | [ce2.cfg](./ce2.cfg) |

---

## What Was Done

1. **MPLS Backbone Underlay (`PE1` – `PE3` – `PE2`)**
   - Disabled default DCN (`undo dcn`) on all three `NE40E` routers, configured `/32` `LoopBack0` interfaces (`10.0.1.1`, `10.0.2.2`, `10.0.3.3`), enabled OSPF Process 1 Area 0 and MPLS LDP on `10.0.0.0/30` (`PE1`–`PE3`) and `10.0.0.4/30` (`PE2`–`PE3`) to establish full-mesh `/32` LDP LSPs.
2. **BD-Mode EVPN Instance & Local-Remote MAC FRR**
   - Created `evpn vpn-instance vpna bd-mode` on all three PEs (`RD 100:1` / `200:1` / `300:1`, shared `RT 1:1` both), bound `bridge-domain 10` to `vpna`, set `evpn source-address` to each PE's `LoopBack0`, and enabled `vlan-extend private enable`, `vlan-extend redirect enable`, and `local-remote frr enable` under `evpn`.
3. **Dual-Homed Active-Active Access (`CE1` ↔ `PE1` & `PE2`)**
   - Configured identical `lacp e-trunk system-id 00e0-fc00-0000` and `lacp e-trunk priority 1` on `PE1` and `PE2` so `CE1` sees both PEs as a single LACP partner.
   - Configured `e-trunk 1` between `10.0.1.1` and `10.0.2.2`, bound `Eth-Trunk10` (`mode lacp-static`, `e-trunk mode force-master`) on both PEs, and assigned the **shared ESI `0000.1111.2222.1111.1111`** on both `PE1` and `PE2` (NOT on `PE3`).
   - Created L2 sub-interfaces `Eth-Trunk10.1 mode l2` (`encapsulation dot1q vid 2`, `rewrite pop single`, `bridge-domain 10`) on all three PEs—**no IP addresses on PE-to-CE interfaces**.
4. **Full-Mesh BGP EVPN Control Plane & CE Switching**
   - Established full-mesh IBGP (`AS 100`) `l2vpn-family evpn` peerings between `10.0.1.1`, `10.0.2.2`, and `10.0.3.3` exchanging Type 1 (A-D), Type 2 (MAC/IP), Type 3 (IMET), and Type 4 (ES) routes.
   - Configured `CE1` (`192.168.1.1/24`) and `CE2` (`192.168.1.2/24`) with `Vlanif2` and LACP `Eth-Trunk10` trunks allowing `VLAN 2`, verifying end-to-end L2 reachability (`ping 192.168.1.2` across the EVPN backbone).

---

## Key Configurations

### Dual-Homed PE (`PE1`; `PE2` mirrors with `10.0.2.2` & `RD 200:1`)
```vrp
lacp e-trunk system-id 00e0-fc00-0000
lacp e-trunk priority 1
#
evpn
 vlan-extend private enable
 vlan-extend redirect enable
 local-remote frr enable
#
evpn vpn-instance vpna bd-mode
 route-distinguisher 100:1
 vpn-target 1:1 export-extcommunity
 vpn-target 1:1 import-extcommunity
#
bridge-domain 10
 evpn binding vpn-instance vpna
#
e-trunk 1
 peer-address 10.0.2.2 source-address 10.0.1.1
#
interface Eth-Trunk10
 mode lacp-static
 e-trunk 1
 e-trunk mode force-master
 esi 0000.1111.2222.1111.1111
#
interface Eth-Trunk10.1 mode l2
 encapsulation dot1q vid 2
 rewrite pop single
 bridge-domain 10
#
interface Ethernet1/0/0
 undo shutdown
 eth-trunk 10
#
bgp 100
 peer 10.0.2.2 as-number 100
 peer 10.0.2.2 connect-interface LoopBack0
 peer 10.0.3.3 as-number 100
 peer 10.0.3.3 connect-interface LoopBack0
 #
 l2vpn-family evpn
  undo policy vpn-target
  peer 10.0.2.2 enable
  peer 10.0.3.3 enable
#
evpn source-address 10.0.1.1
```

### Single-Homed Remote PE (`PE3` — No ESI, No E-Trunk)
```vrp
evpn vpn-instance vpna bd-mode
 route-distinguisher 300:1
 vpn-target 1:1 export-extcommunity
 vpn-target 1:1 import-extcommunity
#
bridge-domain 10
 evpn binding vpn-instance vpna
#
interface Eth-Trunk10
 mode lacp-static
#
interface Eth-Trunk10.1 mode l2
 encapsulation dot1q vid 2
 rewrite pop single
 bridge-domain 10
#
evpn source-address 10.0.3.3
```

### Dual-Homed Customer Switch (`CE1`; `CE2` mirrors with `192.168.1.2/24` & `GE1/0/0`)
```vrp
vlan batch 2
#
interface Vlanif2
 ip address 192.168.1.1 255.255.255.0
#
interface Eth-Trunk10
 port link-type trunk
 port trunk allow-pass vlan 2
 mode lacp-static
#
interface GE1/0/0
 undo shutdown
 eth-trunk 10
#
interface GE1/0/1
 undo shutdown
 eth-trunk 10
```

---

## Errors Encountered & Fixes

1. **eNSP `NE40E` infinite `####` boot loop when bulk-starting VMs:**
   - **Symptom:** Starting all 5 VRP 8 VirtualBox devices (`3 × NE40E + 2 × CE12800`) simultaneously caused consoles to hang indefinitely at `####`.
   - **Fix:** Start VRP 8 devices sequentially (1–2 at a time) and wait for boot completion before starting the next.
2. **`PE1` ↔ `PE3` failed to form MPLS LDP session / LSP:**
   - **Root Cause:** `PE1`'s `LoopBack0` had `ospf enable 1 area 0.0.0.0` but was missing `ip address 10.0.1.1 255.255.255.255`, leaving LDP without an active transport IP or `/32` FEC.
   - **Fix:** Added `ip address 10.0.1.1 32` under `PE1` `LoopBack0` + `commit`.
3. **Official Training Material slide typos (`p. 610–613`):**
   - **Cause:** The Huawei slide deck inconsistently uses `1.1.1.1`/`2.2.2.2` and `Loopback1` in command snippets while the topology uses `LoopBack0` (`10.0.1.1`–`10.0.3.3`).
   - **Fix:** Standardized all `evpn source-address`, `e-trunk 1`, and `bgp` `connect-interface` commands to `LoopBack0` (`10.0.1.1`, `10.0.2.2`, `10.0.3.3`).
4. **`PE3` `Eth-Trunk10.1` missing `rewrite pop single` & orphaned `e-trunk 1`:**
   - **Symptom:** EVPN control plane was up, yet `CE1` could not ping `CE2` (`CE1` ARP stayed empty).
   - **Root Cause:** Because `rewrite pop single` is symmetric (pop on ingress, push VLAN 2 on egress), omitting it on `PE3` sent `PE1`'s EVPN frames out to `CE2` **untagged** (landing in VLAN 1 instead of VLAN 2) and double-tagged (`2|2`) frames returning toward `CE1`. `PE3` also had an unpeered `e-trunk 1` bound to single-homed `Eth-Trunk10`.
   - **Fix:** Added `rewrite pop single` under `PE3` `Eth-Trunk10.1 mode l2`, removed `e-trunk 1` from `PE3`, and ran `commit`.
5. **`CE1` and `CE2` `GE1/0/x` ports administratively `shutdown`:**
   - **Root Cause:** On Huawei `CE12800` (`V200R005C10`), all physical `GE1/0/x` ports default to `shutdown`.
   - **Fix:** Ran `undo shutdown` + `commit` on `CE1` `GE1/0/0`–`GE1/0/1` and `CE2` `GE1/0/0`.
6. **Delayed convergence (~30–60 s) after final fix before `ping` worked:**
   - **Root Cause:** Removing `e-trunk 1` on `PE3` flapped LACP (`Slow` = 30 s) with `CE2`, causing `CE2`'s default RSTP/MSTP to hold `Eth-Trunk10` in `DISCARDING`/`LEARNING` for **2 × 15 s = 30 s** (because `NE40E` drops link-local STP BPDUs by default). Once STP entered `FORWARDING`, `PE3` learned `CE2`'s MAC (`707b-e876-6f93`), advertised Type 2 to `PE1`/`PE2`, and `ping` immediately succeeded.

---

## Verification & HCIE Exam Traps

```vrp
display mpls ldp session                             # Confirm Operational LDP sessions across PE1-PE3-PE2
display mpls lsp                                     # Verify /32 LDP LSPs for 10.0.1.1, 10.0.2.2, 10.0.3.3
display e-trunk 1                                    # On PE1/PE2: Eth-Trunk10 State = Master (FORCE_MASTER) on both
display eth-trunk 10                                 # On CE1: both GE1/0/0 & GE1/0/1 Selected (Partner 00e0-fc00-0000)
display bgp evpn peer                                # Confirm full-mesh EVPN sessions Established
display bgp evpn all routing-table inclusive-route   # Confirm 3 Type 3 IMET routes (10.0.1.1, 10.0.2.2, 10.0.3.3)
display bgp evpn all routing-table es-route          # Confirm ONLY PE1 & PE2 advertise ESI 0000.1111.2222.1111.1111
display bgp evpn all routing-table ad-route          # Confirm Type 1 A-D routes from PE1 & PE2 (split horizon & aliasing)
display bgp evpn all routing-table mac-route         # Confirm both CE1 (707b-e8c5-5546) & CE2 (707b-e876-6f93) MAC routes
display mac-address bridge-domain 10                 # Confirm local dynamic MAC learning in BD 10
ping 192.168.1.2                                     # On CE1: verify L2 EVPN reachability to CE2
```

- **Never put `CE1`'s ESI on `PE3`:** ESI identifies a customer Ethernet Segment. Giving `PE3` the same ESI (`0000.1111.2222.1111.1111`) tricks EVPN split horizon into thinking `CE2` is the same site as `CE1` and silently drops all BUM/ARP traffic between them.
- **VRP 8 two-stage `commit`:** Both `NE40E` and `CE12800` require **`commit`** (unless you enter `system-view immediately`)—uncommitted changes show `*` in the prompt (`[*PE3]`) and do not take effect.
- **L2VPN + STP trade-off:** Because PEs drop link-local STP BPDUs by default, CE uplinks take 30 s to converge after flaps unless `stp edged-port enable` is used—but only use `edged-port` when there is **no backdoor L2 path** between CEs (otherwise use BPDU tunneling or EVPN loop protection).
- **Minor naming / hygiene notes:** Instance is named `vpna` consistently across all 3 PEs (slide prompt uses `evpna`); `PE3` retains an unused `lacp e-trunk system-id` line and `CE2` has unused `GE1/0/1` in `Eth-Trunk10` (both harmless).
