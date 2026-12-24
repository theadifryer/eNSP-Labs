# Inter-AS MPLS L3VPN — Option B (MP-EBGP VPNv4)

- **Platform:** Huawei eNSP — AR-series routers (**VRP `V200R003C00`**)
- **Reference:** *HCIE-Datacom V1.0 Training Material* — Inter-AS MPLS L3VPN, Option B Configuration Example (`p. 480–482`)
- **Domains:** Multi-AS OSPF Area 0 Underlay, MPLS LDP (BGP-Free Core), MP-IBGP & MP-EBGP VPNv4, VRF-Free ASBR Label Swapping (`undo policy vpn-target`, `apply-label per-nexthop`), PE-CE EBGP

## Topology

![Inter-AS VPN Option B Topology](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & Inter-AS VPN Architecture

| Device | Role / Domain | `LoopBack0` (RID / LSR-ID) | Interfaces & Subnets | VPN / MP-BGP Configuration | Config |
|---|---|---|---|---|---|
| **CE1** | Site 1 CE (`AS 65000`) | `192.168.1.1/24` *(service)* | `GE0/0/0`: `10.0.0.1/30` | BGP RID `10.0.0.1`; EBGP to `PE1` (`10.0.0.2`, `AS 100`); advertises `192.168.1.0/24` | [ce1.cfg](./ce1.cfg) |
| **PE1** | AS 100 Edge PE (`AS 100`) | `10.0.1.1/32` | `GE0/0/0`: `10.0.0.2/30` (`vpna`)<br>`GE0/0/1`: `10.0.0.5/30` (OSPF/LDP) | **`vpna`** (`RD 100:1`, RT `1:1` both); MP-IBGP VPNv4 ↔ `ASBR-PE1` (`10.0.3.3`, `policy vpn-target` on); EBGP in `vpna` ↔ `CE1` (`10.0.0.1`, `AS 65000`) | [pe1.cfg](./pe1.cfg) |
| **P1** | AS 100 Core P (`AS 100`) | `10.0.2.2/32` | `GE0/0/1`: `10.0.0.6/30` (OSPF/LDP)<br>`GE0/0/0`: `10.0.0.9/30` (OSPF/LDP) | **BGP-free & VRF-free** — runs only OSPF Area 0 + MPLS LDP | [p1.cfg](./p1.cfg) |
| **ASBR-PE1** | AS 100 Border PE (`AS 100`) | `10.0.3.3/32` | `GE0/0/1`: `10.0.0.10/30` (OSPF/LDP)<br>`GE0/0/0`: `10.0.34.1/24` (`mpls` only) | **No VRF**; `undo policy vpn-target`, `apply-label per-nexthop`; MP-IBGP VPNv4 ↔ `PE1` (`10.0.1.1`) & MP-EBGP VPNv4 ↔ `ASBR-PE2` (`10.0.34.2`, `AS 200`) | [asbr-pe1.cfg](./asbr-pe1.cfg) |
| **ASBR-PE2** | AS 200 Border PE (`AS 200`) | `10.0.4.4/32` | `GE0/0/0`: `10.0.34.2/24` (`mpls` only)<br>`GE0/0/1`: `10.0.0.13/30` (OSPF/LDP) | **No VRF**; `undo policy vpn-target`, `apply-label per-nexthop`; MP-IBGP VPNv4 ↔ `PE2` (`10.0.6.6`) & MP-EBGP VPNv4 ↔ `ASBR-PE1` (`10.0.34.1`, `AS 100`) | [asbr-pe2.cfg](./asbr-pe2.cfg) |
| **P2** | AS 200 Core P (`AS 200`) | `10.0.5.5/32` | `GE0/0/0`: `10.0.0.14/30` (OSPF/LDP)<br>`GE0/0/1`: `10.0.0.17/30` (OSPF/LDP) | **BGP-free & VRF-free** — runs only OSPF Area 0 + MPLS LDP | [p2.cfg](./p2.cfg) |
| **PE2** | AS 200 Edge PE (`AS 200`) | `10.0.6.6/32` | `GE0/0/1`: `10.0.0.18/30` (OSPF/LDP)<br>`GE0/0/0`: `10.0.0.21/30` (`vpna`) | **`vpna`** (`RD 200:6`, RT `1:1` both — **matches `PE1`**); MP-IBGP VPNv4 ↔ `ASBR-PE2` (`10.0.4.4`, `policy vpn-target` on); EBGP in `vpna` ↔ `CE2` (`10.0.0.22`, `AS 65001`) | [pe2.cfg](./pe2.cfg) |
| **CE2** | Site 2 CE (`AS 65001`) | `192.168.2.1/24` *(service)* | `GE0/0/0`: `10.0.0.22/30` | BGP RID `10.0.0.22`; EBGP to `PE2` (`10.0.0.21`, `AS 200`); advertises `192.168.2.0/24` | [ce2.cfg](./ce2.cfg) |

---

## What Was Done

1. **Intra-AS MPLS Backbones (OSPF Area 0 + MPLS LDP, BGP-Free Core)**
   - Built OSPF Process 1 Area 0 underlays in **AS 100** (`PE1`–`P1`–`ASBR-PE1`) and **AS 200** (`ASBR-PE2`–`P2`–`PE2`) with matching `/32` `LoopBack0` / `mpls lsr-id` addresses and LDP LSPs on all core `/30` links.
   - Kept **`P1` and `P2` completely BGP-free and VRF-free**.
2. **Intra-AS MP-IBGP VPNv4 Control Plane**
   - Established `LoopBack0`-sourced MP-IBGP `ipv4-family vpnv4` sessions directly between **`PE1` (`10.0.1.1`) ↔ `ASBR-PE1` (`10.0.3.3`)** and **`ASBR-PE2` (`10.0.4.4`) ↔ `PE2` (`10.0.6.6`)**, disabling unnecessary `ipv4-family unicast` activation on those IBGP peers.
3. **PE-CE VPN Instances & Matched RT (`1:1`)**
   - Created `ip vpn-instance vpna` **only on edge PEs** (`PE1`: `RD 100:1`, `RT 1:1` both; `PE2`: `RD 200:6`, **`RT 1:1` both** so both PEs accept each other's VPNv4 routes across the AS boundary), bound `GE0/0/0` to `vpna`, and established PE-CE EBGP with `CE1` (`AS 65000`) and `CE2` (`AS 65001`).
4. **Inter-AS Option B MP-EBGP VPNv4 & MPLS Label Swapping (`ASBR-PE1` ↔ `ASBR-PE2`)**
   - Enabled **`mpls` only (no `mpls ldp`, no VRF)** on `GE0/0/0` (`10.0.34.1/24` ↔ `10.0.34.2/24`) of both ASBR-PEs so single-label MPLS packets can traverse the inter-AS link.
   - Configured MP-EBGP `ipv4-family vpnv4` between `ASBR-PE1` and `ASBR-PE2` with **`undo policy vpn-target`** (so VRF-less ASBRs retain and advertise all VPNv4 routes) and **`apply-label per-nexthop`** (allocating one label per next-hop/outgoing-label pair instead of per prefix).

---

## Key Configurations

### VRF-Free ASBR MP-EBGP VPNv4 (`ASBR-PE1`; `ASBR-PE2` mirrors in AS 200)
```vrp
mpls lsr-id 10.0.3.3
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 10.0.34.1 255.255.255.0
 mpls
#
interface GigabitEthernet0/0/1
 ip address 10.0.0.10 255.255.255.252
 ospf enable 1 area 0.0.0.0
 mpls
 mpls ldp
#
bgp 100
 router-id 10.0.3.3
 peer 10.0.1.1 as-number 100
 peer 10.0.1.1 connect-interface LoopBack0
 peer 10.0.34.2 as-number 200
 #
 ipv4-family unicast
  undo synchronization
  undo peer 10.0.1.1 enable
  peer 10.0.34.2 enable
 #
 ipv4-family vpnv4
  undo policy vpn-target
  apply-label per-nexthop
  peer 10.0.1.1 enable
  peer 10.0.34.2 enable
```

### Edge PE Configuration (`PE2`; `PE1` mirrors in AS 100 with RD `100:1`, RT `1:1`)
```vrp
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 200:6
  vpn-target 1:1 export-extcommunity
  vpn-target 1:1 import-extcommunity
#
interface GigabitEthernet0/0/0
 ip binding vpn-instance vpna
 ip address 10.0.0.21 255.255.255.252
#
interface GigabitEthernet0/0/1
 ip address 10.0.0.18 255.255.255.252
 ospf enable 1 area 0.0.0.0
 mpls
 mpls ldp
#
bgp 200
 router-id 10.0.6.6
 peer 10.0.4.4 as-number 200
 peer 10.0.4.4 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  undo peer 10.0.4.4 enable
 #
 ipv4-family vpnv4
  policy vpn-target
  peer 10.0.4.4 enable
 #
 ipv4-family vpn-instance vpna
  peer 10.0.0.22 as-number 65001
```

### Customer Edge (`CE2`; `CE1` mirrors in AS 65000 with `192.168.1.0/24`)
```vrp
interface GigabitEthernet0/0/0
 ip address 10.0.0.22 255.255.255.252
#
interface LoopBack0
 ip address 192.168.2.1 255.255.255.0
#
bgp 65001
 router-id 10.0.0.22
 peer 10.0.0.21 as-number 200
 peer 10.0.0.21 connect-interface GigabitEthernet0/0/0
 #
 ipv4-family unicast
  undo synchronization
  network 192.168.2.0
  peer 10.0.0.21 enable
```

---

## Errors Encountered & Fixes

1. **`mpls ldp` enabled on the inter-AS link (`ASBR-PE1` & `ASBR-PE2` `GE0/0/0`):**
   - **Cause:** Option B exchanges inter-AS labels via MP-EBGP VPNv4 (single-label forwarding), not LDP. Leaving `mpls ldp` on `GE0/0/0` attempts LDP sessions toward an unreachable remote LSR-ID.
   - **Fix:** Removed `mpls ldp` and kept **`mpls` only** on `GE0/0/0` of both ASBR-PEs.
2. **`PE1` disabled `10.0.3.3` in `ipv4-family unicast` without activating `ipv4-family vpnv4` (plus missing `CE2` peer during initial build):**
   - **Fix:** Enabled `peer 10.0.3.3 enable` under `ipv4-family vpnv4` on `PE1` (and matching `vpnv4` peers on `ASBR-PE1`, `ASBR-PE2`, `PE2`) and added `peer 10.0.0.21 as-number 200` on `CE2`.
3. **`undo policy vpn-target` accidentally applied on edge PEs (`PE1`, `PE2`):**
   - **Cause:** Only VRF-free ASBRs (and VPNv4 RRs) should disable RT filtering; edge PEs hosting VRFs should keep `policy vpn-target` enabled.
   - **Fix:** Restored `policy vpn-target` under `ipv4-family vpnv4` on both `PE1` and `PE2`.
4. **Leftover `2:2` RT alongside `1:1` on `PE2` `vpna`:**
   - **Fix:** Removed `2:2` (`undo vpn-target 2:2 both`) so `PE2` cleanly matches `PE1`'s `RT 1:1` per the Option B data plan.

---

## Verification & HCIE Exam Traps

```vrp
display mpls ldp session                             # Operational LDP sessions inside AS 100 and AS 200 (none across GE0/0/0)
display mpls lsp                                     # Verify /32 LDP LSPs + BGP LSP entries on ASBR-PE1 & ASBR-PE2
display bgp vpnv4 all peer                           # Confirm MP-IBGP and MP-EBGP VPNv4 peers Established
display bgp vpnv4 all routing-table 192.168.1.0      # On ASBR-PE1/ASBR-PE2: verify Received/Applied labels & next-hop swap
display ip routing-table vpn-instance vpna           # On PE1/PE2: confirm remote CE prefix 192.168.2.0 / 192.168.1.0
ping -a 192.168.1.1 192.168.2.1                      # On CE1: end-to-end Option B VPN reachability
tracert -a 192.168.1.1 192.168.2.1                   # Hops 1(PE1), 2(P1), 3(*), 4(*), 5(P2), 6(PE2), 7(CE2)
```

- **Why `tracert` shows `* * *` at Hops 3 (`ASBR-PE1`) and 4 (`ASBR-PE2`) while `P1` and `P2` reply:**
  - At **`P1` (Hop 2)** and **`P2` (Hop 5)**, packets arrive with **2 labels** (`[LDP | VPN]`). When the outer LDP label TTL hits `0`, VRP forwards the ICMP Time Exceeded **along the LSP to `PE2`**, which routes it back to `CE1` via VRF `vpna` (notice `P1`'s RTT is ~50 ms, nearly equal to `PE2`).
  - At **`ASBR-PE1` (Hop 3, after `P1` PHP)** and **`ASBR-PE2` (Hop 4, over the LDP-free inter-AS link)**, packets arrive with **1 label** (`[VPN]`). By default (`ttl expiration pop`), VRP pops a single-label TTL-expired packet and looks up `192.168.1.1` in the **global IP routing table**—which has no route on a VRF-free ASBR, so the ICMP reply is dropped.
- **RT matching is mandatory across ASs:** Unlike Option A, ASBRs in Option B do not rewrite RTs by default—`PE1` and `PE2` must use matching export/import RTs (`1:1`).
- **`undo policy vpn-target` on ASBRs only:** Without it, VRF-free ASBRs silently discard every VPNv4 route received from their local PE or peer ASBR.
- **MPLS required on inter-AS link (without LDP):** Omitting `mpls` on `ASBR-PE1`/`ASBR-PE2` `GE0/0/0` breaks data-plane forwarding of single-label VPNv4 packets even though MP-EBGP control plane looks completely healthy.
