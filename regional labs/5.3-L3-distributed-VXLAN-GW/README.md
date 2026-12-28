# Lab 5.3 — Distributed VXLAN Gateway with BGP EVPN (Symmetric IRB)

- **Platform:** Huawei eNSP — **3 × CE12800** switches (**VRP `V200R005C10SPC607B607`**) + **2 × S5700** access switches + **2 × PC** hosts
- **Reference:** *HCIE-Datacom V1.0 Lab Guide (VRP)* — Section 5.3 *Distributed VXLAN Gateway* (`p. 133–155`)
- **Domains:** OSPF Area 0 Underlay (`Vlanif12`/`Vlanif23`), VXLAN-Free/BGP-Free Spine (`Border`), Direct IBGP EVPN (`AS 100`, `evpn-overlay enable`, `advertise irb`), Dynamic VXLAN Tunnels (`head-end peer-list protocol bgp`), Distributed Anycast Gateways (`Vbdif10`/`Vbdif20` on both Leafs), Symmetric IRB (`L2VNI 10000`/`20000` + `L3VNI 1020`)

## Topology

![Lab 5.3 Distributed VXLAN Gateway](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & Distributed EVPN Gateway Architecture

| Device | Model / Role | `LoopBack0` (RID / `Nve1` Src) | Underlay & Access Interfaces | VXLAN / BGP EVPN / L3VNI Config | Config |
|---|---|---|---|---|---|
| **Border** | `CE12800` · **VXLAN/BGP-Free Spine** | `10.0.2.2/32` | `GE1/0/9` (V12) / `Vlanif12`: `10.0.12.2/24`<br>`GE1/0/8` (V23) / `Vlanif23`: `10.0.23.2/24` | Pure OSPF Area 0 IP transit spine (zero VXLAN, zero BGP) | [border.cfg](./border.cfg) |
| **Edge_1** | `CE12800` · **Distributed GW 1** | `10.0.1.1/32` | `GE1/0/0` (V12) / `Vlanif12`: `10.0.12.1/24`<br>`GE1/0/9.100 mode l2`: `dot1q vid 100` (`BD 10`) | VRF `Edge_1_VPN_10_20` (**L3VNI `1020`**, RD `31:12`, RT `313:12 evpn`);<br>`BD 10` (`VNI 10000`, RD `21:10`) & `BD 20` (`VNI 20000`, RD `21:20`);<br>`Vbdif10` (`.100.254`, MAC `0200-0000-0010`) & `Vbdif20` (`.200.254`, MAC `0200-0000-0020`);<br>IBGP EVPN `AS 100` ↔ `10.0.3.3` (`advertise irb`) | [edge_1.cfg](./edge_1.cfg) |
| **Edge_2** | `CE12800` · **Distributed GW 2** | `10.0.3.3/32` | `GE1/0/0` (V23) / `Vlanif23`: `10.0.23.1/24`<br>`GE1/0/9.100 mode l2`: `dot1q vid 100` (`BD 10`)<br>`GE1/0/9.200 mode l2`: `dot1q vid 200` (`BD 20`) | VRF `Edge_2_VPN_10_20` (**L3VNI `1020`**, RD `33:12`, RT `313:12 evpn`);<br>`BD 10` (`VNI 10000`, RD `23:10`) & `BD 20` (`VNI 20000`, RD `23:20`);<br>`Vbdif10` (`.100.254`, MAC `0200-0000-0010`) & `Vbdif20` (`.200.254`, MAC `0200-0000-0020`);<br>IBGP EVPN `AS 100` ↔ `10.0.1.1` (`advertise irb`) | [edge_2.cfg](./edge_2.cfg) |
| **ACC_1** | `S5700` · Pod 1 Access | — | `GE0/0/1`: trunk VLAN `100, 200`<br>`GE0/0/24`: access VLAN `100` (→ `PC1`) | Tags `PC1` (`192.168.100.1/24`) with VLAN `100` | [acc_1.cfg](./acc_1.cfg) |
| **ACC_2** | `S5700` · Pod 2 Access + Sim Host | — | `GE0/0/1`: trunk VLAN `100, 200`<br>`GE0/0/24`: access VLAN `200` (→ `PC2`) | **`Vlanif100`: `192.168.100.2/24`** + default route `0.0.0.0/0` → `192.168.100.254` (simulates a VLAN 100 host behind `Edge_2`) | [acc_2.cfg](./acc_2.cfg) |
| **PC1** | Pod 1 Host (`BD 10`) | — | `Eth0/0/1` → `ACC_1` `GE0/0/24` | `192.168.100.1/24` · GW `192.168.100.254` *(MAC `5489-98c9-5d4c`)* | — |
| **PC2** | Pod 2 Host (`BD 20`) | — | `Eth0/0/1` → `ACC_2` `GE0/0/24` | `192.168.200.2/24` · GW `192.168.200.254` *(MAC `5489-9855-5436`)* | — |

### EVPN & IP VPN RT/RD Plan

| Instance | Device | Scope | VNI | RD | Export RT | Import RT |
|---|---|---|---|---|---|---|
| `BD 10` (`evpn`) | `Edge_1` / `Edge_2` | L2 Broadcast Domain | L2VNI `10000` | `21:10` / `23:10` | `213:10`, `313:12` | `213:10` |
| `BD 20` (`evpn`) | `Edge_1` / `Edge_2` | L2 Broadcast Domain | L2VNI `20000` | `21:20` / `23:20` | `213:20`, `313:12` | `213:20` |
| `Edge_x_VPN_10_20` | `Edge_1` / `Edge_2` | L3 Tenant VRF | **L3VNI `1020`** | `31:12` / `33:12` | `313:12 evpn` | `313:12 evpn` |

---

## What Was Done

1. **Returned `Border` to a VXLAN-Free & BGP-Free OSPF Transit Spine**
   - Removed Lab 5.2's `Nve1`, `Vbdif10`/`20`, and `BD 10`/`20` from `Border` while preserving the OSPF Area 0 SVI underlay (`Vlanif12`, `Vlanif23`, `LoopBack0`).
2. **Deployed Distributed Anycast Gateways & Symmetric IRB on `Edge_1` and `Edge_2`**
   - Enabled `evpn-overlay enable` globally on both Leafs, configured inline `evpn` inside `BD 10` (`VNI 10000`) and `BD 20` (`VNI 20000`), and created tenant IP VPN instances bound to **L3VNI `1020`**.
   - Created identical anycast gateways (`Vbdif10` `192.168.100.254/24` MAC `0200-0000-0010`, `Vbdif20` `192.168.200.254/24` MAC `0200-0000-0020`) with `arp collect host enable` on both Leafs.
   - Switched `Nve1` to dynamic BGP EVPN ingress replication (`head-end peer-list protocol bgp`) and established direct LoopBack0 IBGP EVPN (`AS 100`, `advertise irb` + `advertise l2vpn evpn`).
3. **Simulated Dual-Subnet Access on Pod 2 & Verified All 3 Forwarding Paths**
   - Configured `Vlanif100` (`192.168.100.2/24`) on `ACC_2` and terminated both `GE1/0/9.100` (`BD 10`) and `GE1/0/9.200` (`BD 20`) on `Edge_2`.
   - Verified:
     - **Intra-subnet L2 VXLAN:** `PC1` (`192.168.100.1`) ↔ `ACC_2` (`192.168.100.2`) bridged directly across **L2VNI `10000`**
     - **Inter-subnet L3 VXLAN (Symmetric IRB):** `PC1` (`192.168.100.1`) ↔ `PC2` (`192.168.200.2`) routed via `Edge_1` → **L3VNI `1020`** → `Edge_2`
     - **Local inter-subnet routing:** `ACC_2` (`192.168.100.2`) ↔ `PC2` (`192.168.200.2`) routed locally on `Edge_2` without crossing the spine

---

## Key Configurations

### Distributed EVPN Gateway (`Edge_1` · `CE12800` VRP8)
```vrp
evpn-overlay enable
#
ip vpn-instance Edge_1_VPN_10_20
 ipv4-family
  route-distinguisher 31:12
  vpn-target 313:12 export-extcommunity evpn
  vpn-target 313:12 import-extcommunity evpn
 vxlan vni 1020
#
bridge-domain 10
 vxlan vni 10000
 evpn
  route-distinguisher 21:10
  vpn-target 213:10 export-extcommunity
  vpn-target 313:12 export-extcommunity
  vpn-target 213:10 import-extcommunity
#
bridge-domain 20
 vxlan vni 20000
 evpn
  route-distinguisher 21:20
  vpn-target 213:20 export-extcommunity
  vpn-target 313:12 export-extcommunity
  vpn-target 213:20 import-extcommunity
#
interface Vbdif10
 ip binding vpn-instance Edge_1_VPN_10_20
 ip address 192.168.100.254 255.255.255.0
 mac-address 0200-0000-0010
 arp collect host enable
interface Vbdif20
 ip binding vpn-instance Edge_1_VPN_10_20
 ip address 192.168.200.254 255.255.255.0
 mac-address 0200-0000-0020
 arp collect host enable
#
interface Nve1
 source 10.0.1.1
 vni 10000 head-end peer-list protocol bgp
 vni 20000 head-end peer-list protocol bgp
#
bgp 100
 router-id 10.0.1.1
 peer 10.0.3.3 as-number 100
 peer 10.0.3.3 connect-interface LoopBack0
 ipv4-family vpn-instance Edge_1_VPN_10_20
  advertise l2vpn evpn
 l2vpn-family evpn
  policy vpn-target
  peer 10.0.3.3 enable
  peer 10.0.3.3 advertise irb
```

### Dual-VLAN Service Access & Simulated Host (`Edge_2` & `ACC_2`)
```vrp
# Edge_2 (terminates both VLAN 100 -> BD 10 and VLAN 200 -> BD 20):
interface GE1/0/9.100 mode l2
 encapsulation dot1q vid 100
 bridge-domain 10
interface GE1/0/9.200 mode l2
 encapsulation dot1q vid 200
 bridge-domain 20

# ACC_2 (simulates a VLAN 100 host behind Edge_2):
vlan batch 100 200
interface GigabitEthernet0/0/1
 port link-type trunk
 port trunk allow-pass vlan 100 200
interface Vlanif100
 ip address 192.168.100.2 255.255.255.0
ip route-static 0.0.0.0 0.0.0.0 192.168.100.254
```

---

## Errors Encountered & Fixes

1. **`mac-address 0000-5e00-0110` rejected on CE12800 `Vbdif10` (`Error: The specified MAC address is a VRRP virtual MAC address`):**
   - **Root Cause:** Lab Guide Section 5.3 uses S-series (VRP5) examples that permit `0000-5e00-01xx`, whereas CE12800 (VRP8) strictly blocks RFC 5798 VRRP virtual MAC blocks (`0000-5e00-01xx` IPv4 / `0000-5e00-02xx` IPv6).
   - **Fix:** Configured locally administered unicast MACs **`0200-0000-0010`** (`Vbdif10`) and **`0200-0000-0020`** (`Vbdif20`) identically on both `Edge_1` and `Edge_2`.
2. **CE12800 lacks S-series `evpn vpn-instance <name> bd-mode` syntax:**
   - **Root Cause:** Attempting to replace `evpn vpn-instance ... bd-mode` with `ip vpn-instance` fails because `ip vpn-instance` is an L3 VRF and cannot bind to a `bridge-domain` for L2 MAC/VNI forwarding.
   - **Fix:** Enabled `evpn-overlay enable` globally and configured **`evpn` directly inside `bridge-domain 10` and `bridge-domain 20`** (`route-distinguisher` + `vpn-target` without trailing `evpn`), keeping only one `ip vpn-instance` (`Edge_x_VPN_10_20`, `vxlan vni 1020`, `vpn-target ... evpn`) for `Vbdif10`/`Vbdif20`.
3. **Missing `GE1/0/9.100 mode l2` on `Edge_2`:**
   - **Root Cause:** `Edge_2` initially had `interface Vlanif100` (`192.168.100.2`) directly on `Edge_2` without `GE1/0/9.100 mode l2`, preventing `ACC_2`'s `Vlanif100` from entering `BD 10`.
   - **Fix:** Cleared the IP on `Edge_2` `Vlanif100` and created `interface GE1/0/9.100 mode l2` (`encapsulation dot1q vid 100`, `bridge-domain 10`). Intra-subnet (`PC1` ↔ `ACC_2`) and inter-subnet (`PC1` ↔ `PC2`) pings immediately succeeded.

---

## Verification & HCIE Exam Traps

```vrp
# On Edge_1 / Edge_2:
display bgp evpn peer                                     # Peer 10.0.3.3 / 10.0.1.1 Established
display vxlan tunnel                                      # Dynamic BGP tunnel up: 10.0.1.1 <-> 10.0.3.3
display vxlan peer                                        # VNI 10000 & 20000 peers Type = bgp
display bgp evpn all routing-table mac-route              # Type 2 MAC + IRB (/32) host routes
display ip routing-table vpn-instance Edge_1_VPN_10_20    # Remote /32 host routes (192.168.200.2/32) via EVPN/L3VNI 1020

# Trigger local ARP first (Step 6), then verify end-to-end:
# PC1: ping 192.168.100.254 -> ping 192.168.100.2 (L2VNI 10000) -> ping 192.168.200.2 (L3VNI 1020)
# PC2: ping 192.168.200.254 -> ping 192.168.100.2 (local L3 on Edge_2)
```

- **Why `Vbdif` RT export from `BD` + `advertise irb` are both mandatory:** `arp collect host enable` turns local ARP entries into EVPN Type 2 MAC/IP routes inside the BD; `peer ... advertise irb` tells BGP EVPN to attach the L3VNI (`1020`) and Router's MAC extended community; and exporting `313:12` from the BD lets the remote tenant VRF (`import-extcommunity evpn 313:12`) install the `/32` host route.
- **Always check `ip binding vpn-instance` order:** Binding an `ip vpn-instance` to an existing `Vbdif` wipes its IP address—always re-apply `ip address` immediately after `ip binding vpn-instance`.
- **Clean up unused `Vlanif100` / `vlan 100` on `Edge_2`:** Leaving an unaddressed `Vlanif100` shell doesn't break forwarding here, but in production/exam environments keep `vlan 100` off the Leaf whenever `GE1/0/9.100 mode l2` terminates VLAN 100 directly into a BD.
