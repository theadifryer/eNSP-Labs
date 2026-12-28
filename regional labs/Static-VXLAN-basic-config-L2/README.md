# Static L2 VXLAN — Same-Subnet Bridge-Domain Extension (VNI 10000)

- **Platform:** Huawei eNSP — **2 × CE12800** switches (**VRP `V200R005C10SPC607B607`**) + **3 × PC** hosts
- **Domains:** Static L2 VXLAN Tunnel (`Nve1`, `head-end peer-list`), L3 IP Underlay (`undo portswitch` + Static `/32` Routes), Bridge-Domain to VNI Mapping (`BD 10` ↔ `VNI 10000`), Layer 2 Sub-Interface Access (`mode l2`, `encapsulation untag`), Data-Plane MAC Learning & Head-End Replication

## Topology

![Static L2 VXLAN Topology](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & Static VXLAN Architecture

| Device | Role | `LoopBack0` (VTEP / `Nve1` Source) | Underlay & Access Interfaces | VXLAN / Bridge-Domain Config | Config |
|---|---|---|---|---|---|
| **SW1** | `CE12800` · VTEP 1 | `1.1.1.1/32` | `GE1/0/9` (`undo portswitch`): `10.0.0.1/30`<br>`GE1/0/0.1 mode l2`: `encapsulation untag` (`PC1`)<br>`GE1/0/1.1 mode l2`: `encapsulation untag` (`PC2`) | `BD 10` → `vxlan vni 10000`; `Nve1`: `source 1.1.1.1`, `vni 10000 head-end peer-list 2.2.2.2`; static `2.2.2.2/32 → 10.0.0.2` | [sw1.cfg](./sw1.cfg) |
| **SW2** | `CE12800` · VTEP 2 | `2.2.2.2/32` | `GE1/0/9` (`undo portswitch`): `10.0.0.2/30`<br>`GE1/0/0.1 mode l2`: `encapsulation untag` (`PC3`) | `BD 10` → `vxlan vni 10000`; `Nve1`: `source 2.2.2.2`, `vni 10000 head-end peer-list 1.1.1.1`; static `1.1.1.1/32 → 10.0.0.1` | [sw2.cfg](./sw2.cfg) |
| **PC1** | Site 1 Host (`BD 10`) | — | `Eth0/0/1` → `SW1` `GE1/0/0` | `192.168.1.1/24` *(MAC `5489-981f-246d`)* | — |
| **PC2** | Site 1 Host (`BD 10`) | — | `Eth0/0/1` → `SW1` `GE1/0/1` | `192.168.1.2/24` *(MAC `5489-98e5-7b63`)* | — |
| **PC3** | Site 2 Host (`BD 10`) | — | `Eth0/0/1` → `SW2` `GE1/0/0` | `192.168.1.3/24` *(MAC `5489-9875-47d1`)* | — |

---

## What Was Done

1. **L3 IP Underlay (`SW1` ↔ `SW2`)**
   - Switched `GE1/0/9` on both `CE12800`s from L2 to L3 (`undo portswitch`) with `10.0.0.1/30` and `10.0.0.2/30`, created `LoopBack0` VTEP interfaces (`1.1.1.1/32`, `2.2.2.2/32`), and added static `/32` routes so both VTEPs can reach each other over IP.
2. **Bridge-Domain & Static VXLAN Tunnel (`Nve1`)**
   - Created `bridge-domain 10` mapped 1:1 to `vxlan vni 10000` on both VTEPs.
   - Configured `interface Nve1` with each switch's `LoopBack0` as the VTEP `source` and `vni 10000 head-end peer-list <remote-vtep>` for unicast head-end replication of BUM (ARP/broadcast) frames—no BGP EVPN or multicast underlay required.
3. **Layer 2 Sub-Interface Access & Verification**
   - Bound all host-facing ports (`SW1` `GE1/0/0.1` & `GE1/0/1.1`, `SW2` `GE1/0/0.1`) to `bridge-domain 10` using `mode l2` + `encapsulation untag`, confirming `VNI 10000` state `up`, dynamic data-plane MAC learning across the VXLAN tunnel, and same-subnet L2 reachability (`PC1`/`PC2` ↔ `PC3`).

---

## Key Configurations

### VTEP 1 (`SW1`; `SW2` mirrors with `2.2.2.2`, `10.0.0.2`, peer `1.1.1.1`, and `GE1/0/0.1`)
```vrp
bridge-domain 10
 vxlan vni 10000
#
interface LoopBack0
 ip address 1.1.1.1 255.255.255.255
#
interface GE1/0/9
 undo portswitch
 undo shutdown
 ip address 10.0.0.1 255.255.255.252
#
interface GE1/0/0
 undo shutdown
interface GE1/0/0.1 mode l2
 encapsulation untag
 bridge-domain 10
#
interface GE1/0/1
 undo shutdown
interface GE1/0/1.1 mode l2
 encapsulation untag
 bridge-domain 10
#
interface Nve1
 source 1.1.1.1
 vni 10000 head-end peer-list 2.2.2.2
#
ip route-static 2.2.2.2 255.255.255.255 10.0.0.2
```
*(Remember **`commit`** on VRP 8 `CE12800` switches!)*

---

## Errors Encountered & Fixes

1. **`display vxlan vni 10000` stayed `down`:**
   - **Root Cause:** Neither `SW1` nor `SW2` had an L3 underlay IP or route between VTEP source IPs (`1.1.1.1` ↔ `2.2.2.2`), and `SW2` was missing `LoopBack0` (`2.2.2.2/32`). On `CE12800`, a VNI stays `down` until both the local `Nve1` source IP is `UP` and an active route to the remote VTEP exists.
   - **Fix:** Added `LoopBack0` on `SW2`, switched `GE1/0/9` to L3 (`undo portswitch`, `10.0.0.0/30`), and added static `/32` routes + `commit`. `display vxlan tunnel` and `display vxlan vni 10000` immediately came `up`.
2. **`SW2` learned `SW1`'s PC MAC over VXLAN, but neither switch learned `SW2`'s local `PC3` MAC in `BD 10`:**
   - **Symptom:** `display mac-address` on `SW2` showed `5489-9875-47d1` (`PC3` on `GE1/0/0`) stuck in **`VLAN 1` (`1/-/-`)** while `SW1`'s `PC1` (`5489-981f-246d`) was in **`BD 10` (`-/-/10`)**, and `display bridge-domain 10 brief` listed zero access ports on `SW2`.
   - **Root Cause:** `SW2` used `l2 binding vlan 1` under `bridge-domain 10` on the default system VLAN 1 instead of an L2 sub-interface (`mode l2`).
   - **Fix:** Removed `l2 binding vlan 1` from `SW2` `bridge-domain 10`, configured `interface GE1/0/0.1 mode l2` (`encapsulation untag` + `bridge-domain 10`), and ran `commit`. `PC3`'s MAC immediately appeared in `BD 10` on both VTEPs and pings succeeded.

---

## Verification & HCIE Exam Traps

```vrp
ping -a 1.1.1.1 2.2.2.2                  # Step 1: verify L3 underlay reachability between VTEP LoopBacks
display vxlan tunnel                     # Confirm static tunnel 1.1.1.1 -> 2.2.2.2 State = up
display vxlan vni 10000                  # Confirm VNI 10000 / BD 10 State = up
display vxlan peer                       # Confirm VNI 10000 peer list entry (static, Out Vni 10000)
display bridge-domain 10 brief           # Confirm GE1/0/x.1(U) member ports appear in BD 10
display mac-address bridge-domain 10     # Confirm local PC MACs on GE1/0/x.1 & remote PC MACs via peer VTEP IP
```

- **Never rely on `l2 binding vlan 1` on `CE12800`:** Default VLAN 1 is a system/management VLAN—use `interface GE1/0/x.y mode l2` (`encapsulation untag` or `dot1q vid <v>`) or a non-default customer VLAN (`vlan 10` + `l2 binding vlan 10`).
- **CE12800 ports default to `shutdown` & L2 mode:** Always run `undo shutdown` on physical ports and `undo portswitch` before assigning an L3 IP on underlay links.
- **No gateway needed for L2 VXLAN:** All hosts (`192.168.1.1`–`.3/24`) share one L2 broadcast domain (`BD 10` / `VNI 10000`), so no `Vbdif10` L3 gateway is configured here (inter-subnet routing requires Centralized or Distributed VXLAN L3 gateways).
- **VXLAN MTU overhead:** MAC-in-UDP adds **50 bytes** (Outer Eth + IP + UDP `4789` + VXLAN header)—in production/exam scenarios with jumbo or full-1500B frames, raise underlay interface MTU (e.g., `mtu 1600+` or `jumboframe enable`).
