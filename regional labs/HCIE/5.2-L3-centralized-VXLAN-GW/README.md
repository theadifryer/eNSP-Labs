# Lab 5.2 — Centralized VXLAN L3 Gateway Campus Fabric (`Vbdif10` ↔ `Vbdif20`)

- **Platform:** Huawei eNSP — **3 × CE12800** switches (**VRP `V200R005C10SPC607B607`**) + **2 × S5700** access switches + **2 × PC** hosts
- **Reference:** *HCIE-Datacom V1.0 Lab Guide (VRP)* — Section 5.2 *Centralized VXLAN Gateway* (`p. 122–132`)
- **Domains:** OSPF Area 0 Underlay (`Vlanif12`/`Vlanif23`), Centralized VXLAN L3 Gateway on `Border` (`Vbdif10` / `Vbdif20`), Separate L2 Leaf VTEPs (`Edge_1` `BD 10`/`VNI 10000`, `Edge_2` `BD 20`/`VNI 20000`), Tagged Access (`ACC_1` VLAN `100`, `ACC_2` VLAN `200`), Inter-Subnet VXLAN Routing

## Topology

![Lab 5.2 Centralized VXLAN Gateway](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & Centralized Gateway Architecture

| Device | Model / Role | `LoopBack0` (RID / `Nve1` Src) | Underlay & Access Interfaces | VXLAN / L3 Gateway Config | Config |
|---|---|---|---|---|---|
| **Border** | `CE12800` · **Centralized L3 GW** | `10.0.2.2/32` | `GE1/0/9` (V12) / `Vlanif12`: `10.0.12.2/24`<br>`GE1/0/8` (V23) / `Vlanif23`: `10.0.23.2/24` | `BD 10` ↔ `VNI 10000` (`peer 10.0.1.1`) + **`Vbdif10`: `192.168.100.254/24`**;<br>`BD 20` ↔ `VNI 20000` (`peer 10.0.3.3`) + **`Vbdif20`: `192.168.200.254/24`** | [border.cfg](./border.cfg) |
| **Edge_1** | `CE12800` · L2 VTEP 1 (Leaf) | `10.0.1.1/32` | `GE1/0/0` (V12) / `Vlanif12`: `10.0.12.1/24`<br>`GE1/0/9.100 mode l2`: `dot1q vid 100` (`BD 10`) | `BD 10` ↔ `VNI 10000`; `Nve1` `source 10.0.1.1`, `peer-list 10.0.2.2` (no `Vbdif`) | [edge_1.cfg](./edge_1.cfg) |
| **Edge_2** | `CE12800` · L2 VTEP 2 (Leaf) | `10.0.3.3/32` | `GE1/0/0` (V23) / `Vlanif23`: `10.0.23.1/24`<br>`GE1/0/9.200 mode l2`: `dot1q vid 200` (`BD 20`) | `BD 20` ↔ `VNI 20000`; `Nve1` `source 10.0.3.3`, `peer-list 10.0.2.2` (no `Vbdif`) | [edge_2.cfg](./edge_2.cfg) |
| **ACC_1** | `S5700` · Pod 1 Access | — | `GE0/0/1`: trunk VLAN `100` (→ `Edge_1`)<br>`GE0/0/24`: access VLAN `100` (→ `PC1`) | Tags `PC1` (`192.168.100.1/24`) with VLAN `100` | [acc_1.cfg](./acc_1.cfg) |
| **ACC_2** | `S5700` · Pod 2 Access | — | `GE0/0/1`: trunk VLAN `200` (→ `Edge_2`)<br>`GE0/0/24`: access VLAN `200` (→ `PC2`) | Tags `PC2` (`192.168.200.2/24`) with VLAN `200` | [acc_2.cfg](./acc_2.cfg) |
| **PC1** | Pod 1 Host (`BD 10`) | — | `Eth0/0/1` → `ACC_1` `GE0/0/24` | `192.168.100.1/24` · GW `192.168.100.254` *(MAC `5489-98c9-5d4c`)* | — |
| **PC2** | Pod 2 Host (`BD 20`) | — | `Eth0/0/1` → `ACC_2` `GE0/0/24` | `192.168.200.2/24` · GW `192.168.200.254` *(MAC `5489-9855-5436`)* | — |

---

## What Was Done

1. **Reused Lab 5.1 OSPF Underlay & Upgraded Pod 2 to VLAN 200 / BD 20**
   - Retained the working OSPF Area 0 SVI underlay (`Vlanif12`, `Vlanif23`, `LoopBack0` `10.0.1.1`/`10.0.2.2`/`10.0.3.3`) and `ACC_1` (`VLAN 100`) from Lab 5.1.
   - Migrated `ACC_2` to `VLAN 200` and `Edge_2` to `GE1/0/9.200 mode l2` (`encapsulation dot1q vid 200`, `bridge-domain 20`, `vxlan vni 20000`).
2. **Configured Centralized L3 VXLAN Gateway on `Border`**
   - Created both `BD 10` (`VNI 10000`) and `BD 20` (`VNI 20000`) on `Border`, configured `Nve1` (`source 10.0.2.2`) peering `VNI 10000` with `Edge_1` (`10.0.1.1`) and `VNI 20000` with `Edge_2` (`10.0.3.3`), and created **`Vbdif10` (`192.168.100.254/24`)** and **`Vbdif20` (`192.168.200.254/24`)** as centralized L3 gateways.
   - Verified inter-subnet L3 reachability (`PC1` `192.168.100.1` ↔ `PC2` `192.168.200.2`) routed via `Border`.

---

## Key Configurations

### Centralized L3 Gateway (`Border` · `CE12800`)
```vrp
bridge-domain 10
 vxlan vni 10000
bridge-domain 20
 vxlan vni 20000
#
interface Vbdif10
 ip address 192.168.100.254 255.255.255.0
interface Vbdif20
 ip address 192.168.200.254 255.255.255.0
#
interface Nve1
 source 10.0.2.2
 vni 10000 head-end peer-list 10.0.1.1
 vni 20000 head-end peer-list 10.0.3.3
```

### L2 Leaf VTEPs (`Edge_1` & `Edge_2`)
```vrp
# Edge_1 (BD 10 / VNI 10000):
bridge-domain 10
 vxlan vni 10000
interface GE1/0/9.100 mode l2
 encapsulation dot1q vid 100
 bridge-domain 10
interface Nve1
 source 10.0.1.1
 vni 10000 head-end peer-list 10.0.2.2

# Edge_2 (BD 20 / VNI 20000):
bridge-domain 20
 vxlan vni 20000
interface GE1/0/9.200 mode l2
 encapsulation dot1q vid 200
 bridge-domain 20
interface Nve1
 source 10.0.3.3
 vni 20000 head-end peer-list 10.0.2.2
```

---

## Errors Encountered & Fixes

1. **Both `VNI 10000` and `VNI 20000` showed `down` on `Border` (while `Edge_1` & `Edge_2` showed `up`):**
   - **Root Cause:** `Border`'s `interface Nve1` had both `head-end peer-list` entries configured but was missing **`source 10.0.2.2`**. Without a local VTEP source IP, `Nve1` cannot bring up any VXLAN tunnel.
   - **Fix:** Added `source 10.0.2.2` under `Border` `interface Nve1` + `commit`. Both VNIs and static tunnels immediately came `up`, and `PC1` ↔ `PC2` cross-subnet ping succeeded.

---

## Verification & HCIE Exam Traps

```vrp
# On Border (Centralized L3 Gateway):
display ospf peer brief                  # Confirm Edge_1 (10.0.1.1) & Edge_2 (10.0.3.3) Full
display vxlan tunnel                     # Two static tunnels up: 10.0.2.2 -> 10.0.1.1 & 10.0.3.3
display vxlan vni                        # Both 10000 (BD 10) and 20000 (BD 20) State = up
display arp                              # Confirm Border resolves PC1 on Vbdif10 & PC2 on Vbdif20

# On PC1:
ping 192.168.100.254                     # Reach Vbdif10 on Border
ping 192.168.200.2                       # Cross-subnet routing via Border Vbdif10 -> Vbdif20 -> Edge_2 -> PC2
```

- **Always verify `source <loopback>` under `Nve1`:** `Edge_1`/`Edge_2` can show `VNI = up` purely because they have an OSPF route to `10.0.2.2`, even while `Border` itself is missing `source 10.0.2.2` and shows `down`!
- **VNI numbering note:** This build uses `10000`/`20000` consistently across `Edge_1`/`Border`/`Edge_2` (Lab Guide text uses `1000`/`2000`—either works identically as long as both tunnel endpoints match).
- **Why Lab 5.3 replaces this with Distributed Gateways:** Centralizing all `Vbdif`s on `Border` forces tromboning for inter-subnet traffic even within the same leaf and concentrates all tenant ARP entries on `Border`.
