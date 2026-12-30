# Inter-AS MPLS L3VPN — Option C (Solution 1 · Multihop MP-EBGP VPNv4 + BGP-LU)

- **Platform:** Huawei eNSP — AR-series routers (**VRP `V200R003C00`**)
- **Reference:** *HCIE-Datacom V1.0 Training Material* — Inter-AS MPLS L3VPN, Option C (Solution 1) Configuration Example (`p. 501–505`)
- **Domains:** Multi-AS OSPF Area 0 Underlay, MPLS LDP (BGP-Free Core), RFC 3107 BGP-LU (`label-route-capability`, `policy1`/`policy2`), End-to-End Multihop MP-EBGP VPNv4 (`PE1` ↔ `PE2`), 3-Label MPLS Stack, PE-CE EBGP

## Topology

![Inter-AS VPN Option C Topology](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & Inter-AS VPN Architecture

| Device | Role / Domain | `LoopBack0` (RID / LSR-ID) | Interfaces & Subnets | VPN / BGP-LU / MP-EBGP Configuration | Config |
|---|---|---|---|---|---|
| **CE1** | Site 1 CE (`AS 65000`) | `192.168.1.1/24` *(service)* | `GE0/0/0`: `10.0.0.1/30` | BGP RID `10.0.0.1`; EBGP to `PE1` (`10.0.0.2`, `AS 100`); advertises `192.168.1.0/24` | [ce1.cfg](./ce1.cfg) |
| **PE1** | AS 100 Edge PE (`AS 100`) | `10.0.1.1/32` | `GE0/0/0`: `10.0.0.2/30` (`vpna`)<br>`GE0/0/1`: `10.0.0.5/30` (OSPF/LDP) | **`vpna`** (`RD 100:1`, RT `1:1` both); IBGP-LU ↔ `ASBR-PE1` (`10.0.3.3`, `label-route-capability`); **Multihop MP-EBGP VPNv4** ↔ `PE2` (`10.0.6.6`, `ebgp-max-hop 10`); EBGP in `vpna` ↔ `CE1` | [pe1.cfg](./pe1.cfg) |
| **P1** | AS 100 Core P (`AS 100`) | `10.0.2.2/32` | `GE0/0/1`: `10.0.0.6/30` (OSPF/LDP)<br>`GE0/0/0`: `10.0.0.9/30` (OSPF/LDP) | **BGP-free & VRF-free** — runs only OSPF Area 0 + MPLS LDP | [p1.cfg](./p1.cfg) |
| **ASBR-PE1** | AS 100 Border LSR (`AS 100`) | `10.0.3.3/32` | `GE0/0/1`: `10.0.0.10/30` (OSPF/LDP)<br>`GE0/0/0`: `10.0.34.1/24` (`mpls` only) | **No VRF & No VPNv4**; `network 10.0.1.1/32`; EBGP-LU → `ASBR-PE2` (`policy1` + `label-route-capability`); IBGP-LU → `PE1` (`policy2` + `label-route-capability`) | [asbr-pe1.cfg](./asbr-pe1.cfg) |
| **ASBR-PE2** | AS 200 Border LSR (`AS 200`) | `10.0.4.4/32` | `GE0/0/0`: `10.0.34.2/24` (`mpls` only)<br>`GE0/0/1`: `10.0.0.13/30` (OSPF/LDP) | **No VRF & No VPNv4**; `network 10.0.6.6/32`; EBGP-LU → `ASBR-PE1` (`policy1` + `label-route-capability`); IBGP-LU → `PE2` (`policy2` + `label-route-capability`) | [asbr-pe2.cfg](./asbr-pe2.cfg) |
| **P2** | AS 200 Core P (`AS 200`) | `10.0.5.5/32` | `GE0/0/0`: `10.0.0.14/30` (OSPF/LDP)<br>`GE0/0/1`: `10.0.0.17/30` (OSPF/LDP) | **BGP-free & VRF-free** — runs only OSPF Area 0 + MPLS LDP | [p2.cfg](./p2.cfg) |
| **PE2** | AS 200 Edge PE (`AS 200`) | `10.0.6.6/32` | `GE0/0/1`: `10.0.0.18/30` (OSPF/LDP)<br>`GE0/0/0`: `10.0.0.21/30` (`vpna`) | **`vpna`** (`RD 200:6`, RT `1:1` both — **matches `PE1`**); IBGP-LU ↔ `ASBR-PE2` (`10.0.4.4`, `label-route-capability`); **Multihop MP-EBGP VPNv4** ↔ `PE1` (`10.0.1.1`, `ebgp-max-hop 10`); EBGP in `vpna` ↔ `CE2` | [pe2.cfg](./pe2.cfg) |
| **CE2** | Site 2 CE (`AS 65001`) | `192.168.2.1/24` *(service)* | `GE0/0/0`: `10.0.0.22/30` | BGP RID `10.0.0.22`; EBGP to `PE2` (`10.0.0.21`, `AS 200`); advertises `192.168.2.0/24` | [ce2.cfg](./ce2.cfg) |

---

## What Was Done

1. **Intra-AS MPLS Backbones (OSPF Area 0 + MPLS LDP, BGP-Free Core)**
   - Built independent OSPF Process 1 Area 0 underlays and LDP LSPs in **AS 100** (`PE1`–`P1`–`ASBR-PE1`) and **AS 200** (`ASBR-PE2`–`P2`–`PE2`), keeping `P1` and `P2` BGP-free and VRF-free.
2. **PE-CE VPN Instances (`vpna`) & EBGP**
   - Configured `ip vpn-instance vpna` on `PE1` (`RD 100:1`, `RT 1:1` both) and `PE2` (`RD 200:6`, `RT 1:1` both — matching `PE1`), bound `GE0/0/0` to `vpna`, and established PE-CE EBGP with `CE1` (`AS 65000`, `192.168.1.0/24`) and `CE2` (`AS 65001`, `192.168.2.0/24`).
3. **End-to-End Public BGP-LU LSP (`PE1` `10.0.1.1/32` ↔ `PE2` `10.0.6.6/32`)**
   - Enabled **`mpls` only (no LDP)** on the inter-AS link `GE0/0/0` (`10.0.34.1/24` ↔ `10.0.34.2/24`) of `ASBR-PE1` and `ASBR-PE2`.
   - Originated local PE LoopBacks into BGP on each ASBR (`network 10.0.1.1/32` on `ASBR-PE1`, `network 10.0.6.6/32` on `ASBR-PE2`) and created two label-allocation route-policies on both ASBR-PEs:
     - **`policy1` (`apply mpls-label`):** Applied `export` toward the **peer ASBR** to allocate a BGP-LU label for the unlabeled local PE LoopBack route.
     - **`policy2` (`if-match mpls-label` + `apply mpls-label`):** Applied `export` toward the **local PE** to swap/re-allocate a local BGP-LU label (which also rewrites NextHop to the local ASBR) for labeled remote PE LoopBack routes.
   - Enabled **`peer ... label-route-capability`** on all four BGP-LU links (`PE1` ↔ `ASBR-PE1`, `ASBR-PE1` ↔ `ASBR-PE2`, `ASBR-PE2` ↔ `PE2`), building an end-to-end labeled BGP LSP that recurses onto each AS's intra-AS LDP LSP.
4. **Direct Multihop MP-EBGP VPNv4 (`PE1` ↔ `PE2`)**
   - Configured `LoopBack0`-sourced multihop MP-EBGP `ipv4-family vpnv4` directly between `PE1` (`10.0.1.1`) and `PE2` (`10.0.6.6`) with `ebgp-max-hop 10`, completely offloading VPNv4 state from `ASBR-PE1` and `ASBR-PE2`.

---

## Key Configurations

### BGP-LU Label Allocation & Swapping (`ASBR-PE1`; `ASBR-PE2` mirrors with `10.0.6.6/32`)
```vrp
interface GigabitEthernet0/0/0
 ip address 10.0.34.1 255.255.255.0
 mpls
#
bgp 100
 router-id 10.0.3.3
 peer 10.0.1.1 as-number 100
 peer 10.0.1.1 connect-interface LoopBack0
 peer 10.0.34.2 as-number 200
 peer 10.0.34.2 connect-interface GigabitEthernet0/0/0
 #
 ipv4-family unicast
  undo synchronization
  network 10.0.1.1 255.255.255.255
  peer 10.0.1.1 enable
  peer 10.0.1.1 route-policy policy2 export
  peer 10.0.1.1 label-route-capability
  peer 10.0.34.2 enable
  peer 10.0.34.2 route-policy policy1 export
  peer 10.0.34.2 label-route-capability
#
route-policy policy1 permit node 1
 apply mpls-label
#
route-policy policy2 permit node 1
 if-match mpls-label
 apply mpls-label
```

### Edge PE — IBGP-LU + Direct Multihop MP-EBGP VPNv4 (`PE1`; `PE2` mirrors in AS 200)
```vrp
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 100:1
  vpn-target 1:1 export-extcommunity
  vpn-target 1:1 import-extcommunity
#
interface GigabitEthernet0/0/0
 ip binding vpn-instance vpna
 ip address 10.0.0.2 255.255.255.252
#
bgp 100
 router-id 10.0.1.1
 peer 10.0.3.3 as-number 100
 peer 10.0.3.3 connect-interface LoopBack0
 peer 10.0.6.6 as-number 200
 peer 10.0.6.6 ebgp-max-hop 10
 peer 10.0.6.6 connect-interface LoopBack0
 #
 ipv4-family unicast
  undo synchronization
  peer 10.0.3.3 enable
  peer 10.0.3.3 label-route-capability
  peer 10.0.6.6 enable
 #
 ipv4-family vpnv4
  policy vpn-target
  peer 10.0.6.6 enable
 #
 ipv4-family vpn-instance vpna
  peer 10.0.0.1 as-number 65000
```

### Customer Edge (`CE1`; `CE2` mirrors in AS 65001 with `192.168.2.0/24`)
```vrp
interface GigabitEthernet0/0/0
 ip address 10.0.0.1 255.255.255.252
#
interface LoopBack0
 ip address 192.168.1.1 255.255.255.0
#
bgp 65000
 router-id 10.0.0.1
 peer 10.0.0.2 as-number 100
 peer 10.0.0.2 connect-interface GigabitEthernet0/0/0
 #
 ipv4-family unicast
  undo synchronization
  network 192.168.1.0
  peer 10.0.0.2 enable
```

---

## Errors Encountered & Fixes

1. **`ASBR-PE2` applied `policy2` toward `ASBR-PE1` instead of `policy1`, and omitted `policy2` toward `PE2`:**
   - **Symptom:** `PE1` ↔ `PE2` multihop MP-EBGP could not establish; `ASBR-PE1` never received `10.0.6.6/32`.
   - **Root Cause:** `10.0.6.6/32` originated via `network 10.0.6.6 255.255.255.255` has **no MPLS label**, so `policy2` (`if-match mpls-label`) failed to match and implicitly dropped it on export to `ASBR-PE1`. Meanwhile, missing `policy2` toward `PE2` prevented `ASBR-PE2` from allocating a local BGP-LU label (and rewriting NextHop to `10.0.4.4`) for `10.0.1.1/32`.
   - **Fix:** Swapped `ASBR-PE2` `peer 10.0.34.1` to `route-policy policy1 export` and added `peer 10.0.6.6 route-policy policy2 export`.
2. **`PE1` and `PE2` missing `label-route-capability` toward their local ASBR-PEs:**
   - **Symptom:** `PE1` and `PE2` had no BGP-LU LSPs across BGP-free `P1`/`P2`, preventing `10.0.1.1` ↔ `10.0.6.6` TCP 179 reachability.
   - **Fix:** Added `peer 10.0.3.3 label-route-capability` on `PE1` and `peer 10.0.4.4 label-route-capability` on `PE2` under `ipv4-family unicast`.
3. **`CE1` configured with wrong remote AS (`200` instead of `100`):**
   - **Symptom:** `CE1` ↔ `PE1` EBGP failed to establish.
   - **Fix:** Replaced `peer 10.0.0.2 as-number 200` with `peer 10.0.0.2 as-number 100` on `CE1`.

---

## Verification & HCIE Exam Traps

```vrp
display bgp routing-table label                      # On PE1/PE2/ASBRs: verify BGP-LU labels for 10.0.1.1/32 & 10.0.6.6/32
display mpls lsp                                     # Verify both intra-AS LDP LSPs and end-to-end BGP LSPs
ping -a 10.0.1.1 10.0.6.6                            # On PE1: verify public BGP-LU LSP reachability to PE2 LoopBack0
display bgp vpnv4 all peer                           # On PE1/PE2: confirm direct multihop MP-EBGP VPNv4 Established
display bgp vpnv4 all routing-table 192.168.1.0      # On PE2: verify NextHop = 10.0.1.1 (PE1) + VPN label recursing to BGP LSP
display bgp routing-table 10.0.1.1                   # On PE2: verify BGP-LU label from 10.0.4.4 recursing to LDP tunnel
ping -a 192.168.1.1 192.168.2.1                      # On CE1: end-to-end Option C VPN reachability to CE2
```

- **Why `policy1` vs. `policy2` cannot be swapped:** `policy1` (`apply mpls-label` only) is for routes **without** an incoming MPLS label (local PE LoopBack going out to the peer ASBR); `policy2` (`if-match mpls-label` + `apply mpls-label`) is for routes **already carrying** a BGP-LU label from the remote ASBR going into the local PE. Putting `policy2` on the EBGP export silently drops the local PE's `/32` route.
- **Why `next-hop-local` isn't required on ASBR-PEs in Option C Solution 1:** Applying `apply mpls-label` via `policy2` on export to the local IBGP PE automatically changes the BGP Next-Hop to the advertising ASBR-PE (a router cannot advertise a locally allocated label unless it is the next hop).
- **3-Label MPLS Stack (MTU & recursion):** Inside each AS, VPN traffic carries **3 labels** (`[Outer LDP | Middle BGP-LU | Inner VPN]`)—and **2 labels** (`[BGP-LU | VPN]`) between the ASBRs after PHP on `P1`. Both `PE1` and `PE2` perform two-level tunnel recursion: `VPNv4 NextHop (remote PE)` → `BGP-LU LSP (local ASBR)` → `LDP LSP (P router)`.
- **Multihop EBGP TTL:** Direct `PE1` ↔ `PE2` MP-EBGP requires both `connect-interface LoopBack0` and `ebgp-max-hop` (≥ 5 hops here; configured as `10`).
