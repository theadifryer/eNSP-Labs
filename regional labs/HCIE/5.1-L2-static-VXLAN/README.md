# Lab 5.1 — Static L2 VXLAN Campus Fabric (Intra-Subnet via VLAN 100)

- **Platform:** Huawei eNSP — **3 × CE12800** switches (**VRP `V200R005C10SPC607B607`**) + **2 × S5700** access switches + **2 × PC** hosts
- **Reference:** *HCIE-Datacom V1.0 Lab Guide (VRP)* — Section 5.1 *Intra-Subnet Communication Using Static VXLAN* (`p. 113–121`)
- **Domains:** Spine-Leaf Campus Underlay (OSPF Area 0 over `Vlanif12`/`Vlanif23` Trunks), VXLAN-Free Transit Spine (`Border`), Direct Edge-to-Edge Static VXLAN Tunnel (`Nve1`, `BD 10` ↔ `VNI 10000`), Tagged Access (`ACC_1`/`ACC_2` VLAN `100` → `GE1/0/9.100 mode l2` `encapsulation dot1q vid 100`)

## Topology

![Lab 5.1 Static L2 VXLAN Campus Fabric](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & Campus Fabric Architecture

| Device | Model / Role | `LoopBack0` (RID / `Nve1` Src) | Underlay & Access Interfaces | VXLAN / Switching Config | Config |
|---|---|---|---|---|---|
| **Border** | `CE12800` · **IP Transit Spine** *(VXLAN-Free)* | `10.0.2.2/32` | `GE1/0/9` (trunk V12) / `Vlanif12`: `10.0.12.2/24`<br>`GE1/0/8` (trunk V23) / `Vlanif23`: `10.0.23.2/24` | Pure OSPF Area 0 underlay routing; **no BD, no Nve1, no VXLAN state** | [border.cfg](./border.cfg) |
| **Edge_1** | `CE12800` · VTEP 1 (Leaf) | `10.0.1.1/32` | `GE1/0/0` (trunk V12) / `Vlanif12`: `10.0.12.1/24`<br>`GE1/0/9.100 mode l2`: `dot1q vid 100` (`BD 10`) | `BD 10` ↔ `VNI 10000`; `Nve1` `source 10.0.1.1`, `peer-list 10.0.3.3` | [edge_1.cfg](./edge_1.cfg) |
| **Edge_2** | `CE12800` · VTEP 2 (Leaf) | `10.0.3.3/32` | `GE1/0/0` (trunk V23) / `Vlanif23`: `10.0.23.1/24`<br>`GE1/0/9.100 mode l2`: `dot1q vid 100` (`BD 10`) | `BD 10` ↔ `VNI 10000`; `Nve1` `source 10.0.3.3`, `peer-list 10.0.1.1` | [edge_2.cfg](./edge_2.cfg) |
| **ACC_1** | `S5700` · Pod 1 Access | — | `GE0/0/1`: trunk VLAN `100` (→ `Edge_1`)<br>`GE0/0/24`: access VLAN `100` (→ `PC1`) | Tags `PC1` frames with VLAN `100` toward `Edge_1` | [acc_1.cfg](./acc_1.cfg) |
| **ACC_2** | `S5700` · Pod 2 Access | — | `GE0/0/1`: trunk VLAN `100` (→ `Edge_2`)<br>`GE0/0/24`: access VLAN `100` (→ `PC2`) | Tags `PC2` frames with VLAN `100` toward `Edge_2` | [acc_2.cfg](./acc_2.cfg) |
| **PC1** | Pod 1 Host | — | `Eth0/0/1` → `ACC_1` `GE0/0/24` | `192.168.100.1/24` · GW `.254` *(MAC `5489-98c9-5d4c`)* | — |
| **PC2** | Pod 2 Host | — | `Eth0/0/1` → `ACC_2` `GE0/0/24` | `192.168.100.2/24` · GW `.254` *(MAC `5489-9855-5436`)* | — |

---

## What Was Done

1. **OSPF Area 0 Spine-Leaf Underlay (`Edge_1` – `Border` – `Edge_2`)**
   - Built an SVI-based L3 underlay (`Vlanif12` `10.0.12.0/24` and `Vlanif23` `10.0.23.0/24` over L2 trunk ports) with OSPF Process 1 Area 0 advertising `/32` `LoopBack0` addresses (`10.0.1.1`, `10.0.2.2`, `10.0.3.3`), keeping `Border` completely VXLAN-unaware.
2. **Direct Edge-to-Edge Static VXLAN Tunnel (`Nve1`)**
   - Mapped `bridge-domain 10` to `vxlan vni 10000` on `Edge_1` and `Edge_2` and configured static unicast head-end replication directly between `10.0.1.1` and `10.0.3.3`.
3. **Tagged Access Integration (`ACC_1` / `ACC_2`) & Verification**
   - Configured `ACC_1` and `ACC_2` (`S5700`) with access VLAN `100` on host ports (`GE0/0/24`) and trunk VLAN `100` on uplinks (`GE0/0/1`), matched by `GE1/0/9.100 mode l2` (`encapsulation dot1q vid 100`, `bridge-domain 10`) on `Edge_1` and `Edge_2`.
   - Verified `VNI 10000` `up`, direct `10.0.1.1` ↔ `10.0.3.3` VXLAN tunnel across `Border`, dynamic MAC learning in `BD 10`, and same-subnet reachability (`PC1` `192.168.100.1` ↔ `PC2` `192.168.100.2`).

---

## Key Configurations

### Edge VTEP (`Edge_1`; `Edge_2` mirrors with `10.0.3.3`, `Vlanif23` `10.0.23.1/24`, peer `10.0.1.1`)
```vrp
vlan batch 12
#
bridge-domain 10
 vxlan vni 10000
#
interface Vlanif12
 ip address 10.0.12.1 255.255.255.0
 ospf enable 1 area 0.0.0.0
#
interface LoopBack0
 ip address 10.0.1.1 255.255.255.255
 ospf enable 1 area 0.0.0.0
#
interface GE1/0/0
 undo shutdown
 port link-type trunk
 port trunk allow-pass vlan 12
#
interface GE1/0/9
 undo shutdown
 port link-type trunk
interface GE1/0/9.100 mode l2
 encapsulation dot1q vid 100
 bridge-domain 10
#
interface Nve1
 source 10.0.1.1
 vni 10000 head-end peer-list 10.0.3.3
#
ospf 1 router-id 10.0.1.1
 area 0.0.0.0
```

### IP Transit Spine (`Border` — VXLAN-Free)
```vrp
vlan batch 12 23
#
interface Vlanif12
 ip address 10.0.12.2 255.255.255.0
 ospf enable 1 area 0.0.0.0
interface Vlanif23
 ip address 10.0.23.2 255.255.255.0
 ospf enable 1 area 0.0.0.0
#
interface GE1/0/9
 undo shutdown
 port link-type trunk
 port trunk allow-pass vlan 12
interface GE1/0/8
 undo shutdown
 port link-type trunk
 port trunk allow-pass vlan 23
#
interface LoopBack0
 ip address 10.0.2.2 255.255.255.255
 ospf enable 1 area 0.0.0.0
#
ospf 1 router-id 10.0.2.2
 area 0.0.0.0
```

### Access Switch (`ACC_1` & `ACC_2` · `S5700`)
```vrp
vlan batch 100
#
interface GigabitEthernet0/0/1
 port link-type trunk
 port trunk allow-pass vlan 100
#
interface GigabitEthernet0/0/24
 port link-type access
 port default vlan 100
```

---

## Errors Encountered & Notes

- Clean build—no configuration errors encountered.
- **Reuse base for Lab 5.2 & 5.3:** This exact 5-switch topology and OSPF underlay (`Edge_1` `10.0.1.1` – `Border` `10.0.2.2` – `Edge_2` `10.0.3.3`) serves directly as the foundation for Lab 5.2 (Centralized/Inter-Subnet Static VXLAN) and Lab 5.3 (Distributed BGP EVPN VXLAN).

---

## Verification & HCIE Exam Traps

```vrp
# On Edge_1 / Edge_2:
display ospf peer brief                  # Confirm Full adjacency with Border (10.0.2.2)
ping -a 10.0.1.1 10.0.3.3                # Confirm underlay reachability between VTEPs across Border
display vxlan tunnel                     # Confirm 1 static tunnel up (10.0.1.1 -> 10.0.3.3)
display vxlan vni 10000                  # Confirm VNI 10000 / BD 10 State = up
display mac-address bridge-domain 10     # Confirm PC1 local on GE1/0/9.100 & PC2 remote via 10.0.3.3

# On PC1:
ping 192.168.100.2                       # Verify same-subnet L2 VXLAN communication across VXLAN-free spine
```

- **Do NOT add `port trunk allow-pass vlan 100` on `Edge_1`/`Edge_2` `GE1/0/9` when using `GE1/0/9.100 mode l2`:** On `CE12800`, allowing VLAN 100 on the physical trunk interface conflicts with `encapsulation dot1q vid 100` on the L2 sub-interface (VRP rejects the overlap). Leaving `GE1/0/9` as bare `port link-type trunk` and matching VLAN `100` solely on `GE1/0/9.100 mode l2` is the exact right pattern!
- **Default dot1q tag handling on `CE12800` VXLAN vs. `NE40E` BD-EVPN:** On `CE12800` VXLAN, `encapsulation dot1q vid 100` strips VLAN `100` before VXLAN encapsulation and re-pushes it on egress by default—unlike `NE40E` BD-EVPN where `rewrite pop single` must be configured explicitly.
- **Spine stays VXLAN-unaware:** `Border` only sees outer IP packets (`10.0.1.1` ↔ `10.0.3.3`, UDP `4789`), keeping spine MAC/ARP tables completely free of tenant host entries.
