# Static L3 VXLAN — Centralized Gateway (`Vbdif100` ↔ `Vbdif200`)

- **Platform:** Huawei eNSP — **3 × CE12800** switches (**VRP `V200R005C10SPC607B607`**) + **2 × PC** hosts
- **Domains:** OSPF Area 0 IP Underlay, Centralized VXLAN Layer 3 Gateway (`Vbdif100` / `Vbdif200` on `SW3`), Pure Layer 2 Leaf VTEPs (`SW1` `BD 100`/`VNI 10000`, `SW2` `BD 200`/`VNI 20000`), Static `Nve1` Head-End Peer-List Tunnels, Inter-Subnet VXLAN Routing

## Topology

![Centralized L3 VXLAN Topology](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & Centralized Gateway Architecture

| Device | Role | `LoopBack0` (`Nve1` Source / OSPF RID) | Underlay & Access Interfaces | Bridge-Domain / VNI / L3 Gateway Config | Config |
|---|---|---|---|---|---|
| **SW3** | `CE12800` · **Centralized L3 GW** | `3.3.3.3/32` | `GE1/0/0`: `10.0.0.1/30` (OSPF Area 0 → `SW1`)<br>`GE1/0/1`: `10.0.0.5/30` (OSPF Area 0 → `SW2`) | `BD 100` → `VNI 10000` (`peer 1.1.1.1`) + **`Vbdif100`: `192.168.1.254/24`**;<br>`BD 200` → `VNI 20000` (`peer 2.2.2.2`) + **`Vbdif200`: `192.168.2.254/24`** | [sw3.cfg](./sw3.cfg) |
| **SW1** | `CE12800` · L2 VTEP 1 (Leaf) | `1.1.1.1/32` | `GE1/0/0`: `10.0.0.2/30` (OSPF Area 0 → `SW3`)<br>`GE1/0/1.1 mode l2`: `encapsulation untag` (`PC1`) | `BD 100` → `VNI 10000`; `Nve1` `peer-list 3.3.3.3`; **no `Vbdif`** (pure L2 VTEP) | [sw1.cfg](./sw1.cfg) |
| **SW2** | `CE12800` · L2 VTEP 2 (Leaf) | `2.2.2.2/32` | `GE1/0/0`: `10.0.0.6/30` (OSPF Area 0 → `SW3`)<br>`GE1/0/1.2 mode l2`: `encapsulation untag` (`PC2`) | `BD 200` → `VNI 20000`; `Nve1` `peer-list 3.3.3.3`; **no `Vbdif`** (pure L2 VTEP) | [sw2.cfg](./sw2.cfg) |
| **PC1** | Subnet 1 Host (`BD 100`) | — | `Eth0/0/1` → `SW1` `GE1/0/1` | `192.168.1.10/24` · GW `192.168.1.254` *(MAC `5489-9830-66bf`)* | — |
| **PC2** | Subnet 2 Host (`BD 200`) | — | `Eth0/0/1` → `SW2` `GE1/0/1` | `192.168.2.10/24` · GW `192.168.2.254` *(MAC `5489-988f-3d72`)* | — |

---

## What Was Done

1. **OSPF Area 0 IP Underlay (`SW1` – `SW3` – `SW2`)**
   - Converted all inter-switch links (`SW3` `GE1/0/0`–`GE1/0/1`, `SW1`/`SW2` `GE1/0/0`) to L3 (`undo portswitch`) on `10.0.0.0/30` and `10.0.0.4/30` and advertised all three `/32` `LoopBack0` VTEP addresses (`1.1.1.1`, `2.2.2.2`, `3.3.3.3`) via OSPF Process 1 Area 0.
2. **Pure Layer 2 Leaf VTEPs (`SW1` & `SW2`)**
   - Bound `PC1` (`GE1/0/1.1 mode l2`) into `BD 100` (`VNI 10000`, peering with `SW3` `3.3.3.3`) on `SW1`, and `PC2` (`GE1/0/1.2 mode l2`) into `BD 200` (`VNI 20000`, peering with `SW3` `3.3.3.3`) on `SW2`—neither leaf holds any `Vbdif` gateway or customer IP routes.
3. **Centralized L3 VXLAN Gateway (`SW3`)**
   - Terminated both `VNI 10000` (`BD 100`) and `VNI 20000` (`BD 200`) on `SW3` and created **`Vbdif100` (`192.168.1.254/24`)** and **`Vbdif200` (`192.168.2.254/24`)**.
   - Verified cross-subnet L3 routing (`PC1` `192.168.1.10` ↔ `PC2` `192.168.2.10`): `SW1` bridges `PC1` traffic into `VNI 10000` → `SW3` decapsulates, routes from `Vbdif100` to `Vbdif200`, and re-encapsulates into `VNI 20000` → `SW2` decapsulates and delivers to `PC2`.

---

## Key Configurations

### Centralized L3 Gateway (`SW3` · `CE12800`)
```vrp
bridge-domain 100
 vxlan vni 10000
bridge-domain 200
 vxlan vni 20000
#
interface Vbdif100
 ip address 192.168.1.254 255.255.255.0
interface Vbdif200
 ip address 192.168.2.254 255.255.255.0
#
interface LoopBack0
 ip address 3.3.3.3 255.255.255.255
 ospf enable 1 area 0.0.0.0
#
interface GE1/0/0
 undo portswitch
 undo shutdown
 ip address 10.0.0.1 255.255.255.252
 ospf enable 1 area 0.0.0.0
interface GE1/0/1
 undo portswitch
 undo shutdown
 ip address 10.0.0.5 255.255.255.252
 ospf enable 1 area 0.0.0.0
#
interface Nve1
 source 3.3.3.3
 vni 10000 head-end peer-list 1.1.1.1
 vni 20000 head-end peer-list 2.2.2.2
#
ospf 1 router-id 3.3.3.3
 area 0.0.0.0
```

### Layer 2 Leaf VTEP (`SW1`; `SW2` mirrors with `2.2.2.2`, `10.0.0.6/30`, `BD 200` / `VNI 20000`, `GE1/0/1.2`)
```vrp
bridge-domain 100
 vxlan vni 10000
#
interface LoopBack0
 ip address 1.1.1.1 255.255.255.255
 ospf enable 1 area 0.0.0.0
#
interface GE1/0/0
 undo portswitch
 undo shutdown
 ip address 10.0.0.2 255.255.255.252
 ospf enable 1 area 0.0.0.0
#
interface GE1/0/1
 undo shutdown
interface GE1/0/1.1 mode l2
 encapsulation untag
 bridge-domain 100
#
interface Nve1
 source 1.1.1.1
 vni 10000 head-end peer-list 3.3.3.3
#
ospf 1 router-id 1.1.1.1
 area 0.0.0.0
```

---

## Errors Encountered & Fixes

1. **`SW2` `GE1/0/1` left `shutdown`:**
   - **Symptom:** `GE1/0/1.2 mode l2` was configured for `PC2`, but its parent physical interface `GE1/0/1` remained in default `CE12800` `shutdown` state.
   - **Fix:** Ran `undo shutdown` under `SW2` `GE1/0/1` + `commit`.
2. **Stale configs carried over from cloning the L2 VXLAN lab:**
   - Removed leftover `vni 10000 head-end peer-list 2.2.2.2` and `ip route-static 2.2.2.2 32 10.0.0.2` on `SW1`, plus `ip route-static 1.1.1.1 32 10.0.0.1` on `SW2` (all underlay reachability is now handled by OSPF Area 0).

---

## Verification & HCIE Exam Traps

```vrp
# On SW3 (Centralized L3 Gateway):
display ospf peer brief                  # Confirm SW1 (1.1.1.1) and SW2 (2.2.2.2) Full
display vxlan tunnel                     # Two static tunnels up: 3.3.3.3 -> 1.1.1.1 & 3.3.3.3 -> 2.2.2.2
display vxlan vni                        # VNI 10000 (BD 100) & VNI 20000 (BD 200) both up
display ip interface brief               # Vbdif100 (192.168.1.254) & Vbdif200 (192.168.2.254) UP/UP
display arp                              # Confirm SW3 resolves ARP for both PC1 (Vbdif100) & PC2 (Vbdif200)

# On PC1:
ping 192.168.1.254                       # Reach Vbdif100 gateway on SW3 over VNI 10000
ping 192.168.2.10                        # Cross-subnet reachability to PC2 via SW3 centralized L3 routing
```

- **Centralized Gateway architectural limits (classic HCIE question):**
  1. **Suboptimal forwarding (tromboning):** Even if two hosts in *different* subnets (`BD 100` & `BD 200`) sit on the **same** Leaf (`SW1`), their inter-subnet traffic must still travel up to `SW3` over `VNI 10000`, get routed between `Vbdif100` and `Vbdif200`, and travel back down to `SW1` over `VNI 20000`.
  2. **ARP/ND & routing table bottleneck:** `SW3` holds the ARP entries and gateways for **every** tenant subnet across the entire fabric.
  - Both limitations are solved by **Distributed VXLAN Gateways** (L3 `Vbdif` on every Leaf + BGP EVPN Type 2/3/5).
- **No direct tunnel between `SW1` and `SW2`:** In pure inter-subnet Centralized GW (`BD 100` only on `SW1`, `BD 200` only on `SW2`), `SW1` and `SW2` only peer with `SW3`—a direct `SW1`↔`SW2` tunnel is only needed if both leaves share the *same* L2 VNI.
