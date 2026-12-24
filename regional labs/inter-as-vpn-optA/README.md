# Inter-AS MPLS L3VPN — Option A (Back-to-Back VRF)

- **Platform:** Huawei eNSP — AR-series routers (**VRP `V200R003C00`**)
- **Reference:** *HCIE-Datacom V1.0 Training Material* — Inter-AS MPLS L3VPN, Option A Configuration Example (`p. 468–471`)
- **Domains:** Multi-AS OSPF Area 0 Underlay, MPLS LDP (BGP-Free Core), MP-IBGP VPNv4, Inter-AS Option A Back-to-Back VRF (`vpna`), PE-CE & ASBR-ASBR EBGP

## Topology

![Inter-AS VPN Option A Topology](./topology.svg)

<details>
<summary>Original eNSP Screenshot (Reference)</summary>

![eNSP Screenshot](./diagram.png)

</details>

## Addressing & Inter-AS VPN Architecture

| Device | Role / Domain | `LoopBack0` (RID / LSR-ID) | Interfaces & Subnets | VPN Instance (`vpna`) & BGP Peering | Config |
|---|---|---|---|---|---|
| **CE1** | Site 1 CE (`AS 65000`) | `192.168.1.1/24` *(service)* | `GE0/0/0`: `172.16.0.1/30` | BGP RID `172.16.0.1`; EBGP to `PE1` (`172.16.0.2`, `AS 100`); advertises `192.168.1.0/24` | [ce1.cfg](./ce1.cfg) |
| **PE1** | AS 100 Edge PE (`AS 100`) | `10.0.1.1/32` | `GE0/0/0`: `172.16.0.2/30` (`vpna`)<br>`GE0/0/1`: `172.16.1.1/30` (OSPF/LDP) | **`vpna`** (`RD 100:1`, RT `1:1` both); MP-IBGP VPNv4 ↔ `ASBR-PE1` (`10.0.3.3`); EBGP in `vpna` ↔ `CE1` (`172.16.0.1`, `AS 65000`) | [pe1.cfg](./pe1.cfg) |
| **P1** | AS 100 Core P (`AS 100`) | `10.0.2.2/32` | `GE0/0/1`: `172.16.1.2/30` (OSPF/LDP)<br>`GE0/0/0`: `172.16.2.1/30` (OSPF/LDP) | **BGP-free & VRF-free** — runs only OSPF Area 0 + MPLS LDP | [p1.cfg](./p1.cfg) |
| **ASBR-PE1** | AS 100 Border PE (`AS 100`) | `10.0.3.3/32` | `GE0/0/1`: `172.16.2.2/30` (OSPF/LDP)<br>`GE0/0/0`: `10.0.34.1/24` (`vpna`, no MPLS) | **`vpna`** (`RD 100:3`, RT `1:1` both); MP-IBGP VPNv4 ↔ `PE1` (`10.0.1.1`); EBGP in `vpna` ↔ `ASBR-PE2` (`10.0.34.2`, `AS 200`) + `import-route direct` | [asbr-pe1.cfg](./asbr-pe1.cfg) |
| **ASBR-PE2** | AS 200 Border PE (`AS 200`) | `10.0.4.4/32` | `GE0/0/0`: `10.0.34.2/24` (`vpna`, no MPLS)<br>`GE0/0/1`: `172.16.3.1/30` (OSPF/LDP) | **`vpna`** (`RD 200:4`, RT `2:2` both); MP-IBGP VPNv4 ↔ `PE2` (`10.0.6.6`); EBGP in `vpna` ↔ `ASBR-PE1` (`10.0.34.1`, `AS 100`) + `import-route direct` | [asbr-pe2.cfg](./asbr-pe2.cfg) |
| **P2** | AS 200 Core P (`AS 200`) | `10.0.5.5/32` | `GE0/0/0`: `172.16.3.2/30` (OSPF/LDP)<br>`GE0/0/1`: `172.16.4.1/30` (OSPF/LDP) | **BGP-free & VRF-free** — runs only OSPF Area 0 + MPLS LDP | [p2.cfg](./p2.cfg) |
| **PE2** | AS 200 Edge PE (`AS 200`) | `10.0.6.6/32` | `GE0/0/1`: `172.16.4.2/30` (OSPF/LDP)<br>`GE0/0/0`: `172.16.5.2/30` (`vpna`) | **`vpna`** (`RD 200:6`, RT `2:2` both); MP-IBGP VPNv4 ↔ `ASBR-PE2` (`10.0.4.4`); EBGP in `vpna` ↔ `CE2` (`172.16.5.1`, `AS 65001`) | [pe2.cfg](./pe2.cfg) |
| **CE2** | Site 2 CE (`AS 65001`) | `192.168.2.1/24` *(service)* | `GE0/0/0`: `172.16.5.1/30` | BGP RID `172.16.5.1`; EBGP to `PE2` (`172.16.5.2`, `AS 200`); advertises `192.168.2.0/24` | [ce2.cfg](./ce2.cfg) |

---

## What Was Done

1. **Intra-AS MPLS Backbones (OSPF Area 0 + MPLS LDP, BGP-Free Core)**
   - Built independent OSPF Process 1 Area 0 underlays in **AS 100** (`PE1`–`P1`–`ASBR-PE1`) and **AS 200** (`ASBR-PE2`–`P2`–`PE2`), advertising all core transit `/30` links and `/32` `LoopBack0` interfaces.
   - Enabled `mpls` and `mpls ldp` globally (with `mpls lsr-id` matching `LoopBack0`) and on all intra-AS backbone links to build LDP LSPs across each AS while keeping **`P1` and `P2` completely BGP-free and VRF-free**.
2. **Intra-AS MP-IBGP VPNv4 Control Plane**
   - Established `LoopBack0`-sourced MP-IBGP `ipv4-family vpnv4` sessions directly between **`PE1` (`10.0.1.1`) ↔ `ASBR-PE1` (`10.0.3.3`)** in AS 100 and **`ASBR-PE2` (`10.0.4.4`) ↔ `PE2` (`10.0.6.6`)** in AS 200.
3. **PE-CE VPN Instances & EBGP**
   - Created `ip vpn-instance vpna` on `PE1` (`RD 100:1`, RT `1:1` both) and `PE2` (`RD 200:6`, RT `2:2` both), bound `GE0/0/0` to `vpna` on each PE, and formed PE-CE EBGP sessions with `CE1` (`AS 65000`, `192.168.1.0/24`) and `CE2` (`AS 65001`, `192.168.2.0/24`).
4. **Inter-AS Option A Back-to-Back VRF (`ASBR-PE1` ↔ `ASBR-PE2`)**
   - Created `ip vpn-instance vpna` on `ASBR-PE1` (`RD 100:3`, RT `1:1` both) and `ASBR-PE2` (`RD 200:4`, RT `2:2` both) and bound the inter-AS link `GE0/0/0` (`10.0.34.1/24` ↔ `10.0.34.2/24`) to `vpna` on both ASBR-PEs **without MPLS**.
   - Configured VRF-instance EBGP (`ipv4-family vpn-instance vpna`) between `ASBR-PE1` and `ASBR-PE2` (each ASBR views the peer ASBR as a CE) plus `import-route direct` so VPN routes cross the AS boundary as **plain IPv4 routes** and are re-originated into the remote AS's VPNv4 table with independent RDs/RTs and MPLS labels.

---

## Key Configurations

### Back-to-Back VRF & MP-IBGP (`ASBR-PE1`)
```vrp
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 100:3
  vpn-target 1:1 export-extcommunity
  vpn-target 1:1 import-extcommunity
#
mpls lsr-id 10.0.3.3
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip binding vpn-instance vpna
 ip address 10.0.34.1 255.255.255.0
#
interface GigabitEthernet0/0/1
 ip address 172.16.2.2 255.255.255.252
 ospf enable 1 area 0.0.0.0
 mpls
 mpls ldp
#
bgp 100
 router-id 10.0.3.3
 peer 10.0.1.1 as-number 100
 peer 10.0.1.1 connect-interface LoopBack0
 #
 ipv4-family vpnv4
  policy vpn-target
  peer 10.0.1.1 enable
 #
 ipv4-family vpn-instance vpna
  import-route direct
  peer 10.0.34.2 as-number 200
```

### Back-to-Back VRF & MP-IBGP (`ASBR-PE2`)
```vrp
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 200:4
  vpn-target 2:2 export-extcommunity
  vpn-target 2:2 import-extcommunity
#
interface GigabitEthernet0/0/0
 ip binding vpn-instance vpna
 ip address 10.0.34.2 255.255.255.0
#
bgp 200
 router-id 10.0.4.4
 peer 10.0.6.6 as-number 200
 peer 10.0.6.6 connect-interface LoopBack0
 #
 ipv4-family vpnv4
  policy vpn-target
  peer 10.0.6.6 enable
 #
 ipv4-family vpn-instance vpna
  import-route direct
  peer 10.0.34.1 as-number 100
```

### Edge PE Configuration (`PE1`; `PE2` mirrors in AS 200 with RD `200:6`, RT `2:2`)
```vrp
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 100:1
  vpn-target 1:1 export-extcommunity
  vpn-target 1:1 import-extcommunity
#
mpls lsr-id 10.0.1.1
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip binding vpn-instance vpna
 ip address 172.16.0.2 255.255.255.252
#
interface GigabitEthernet0/0/1
 ip address 172.16.1.1 255.255.255.252
 ospf enable 1 area 0.0.0.0
 mpls
 mpls ldp
#
bgp 100
 router-id 10.0.1.1
 peer 10.0.3.3 as-number 100
 peer 10.0.3.3 connect-interface LoopBack0
 #
 ipv4-family vpnv4
  policy vpn-target
  peer 10.0.3.3 enable
 #
 ipv4-family vpn-instance vpna
  peer 172.16.0.1 as-number 65000
```

### BGP-Free Core P Router (`P1`; `P2` mirrors in AS 200)
```vrp
mpls lsr-id 10.0.2.2
mpls
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 172.16.2.1 255.255.255.252
 ospf enable 1 area 0.0.0.0
 mpls
 mpls ldp
#
interface GigabitEthernet0/0/1
 ip address 172.16.1.2 255.255.255.252
 ospf enable 1 area 0.0.0.0
 mpls
 mpls ldp
#
interface LoopBack0
 ip address 10.0.2.2 255.255.255.255
 ospf enable 1 area 0.0.0.0
```

### Customer Edge (`CE1`; `CE2` mirrors in AS 65001 with `192.168.2.0/24`)
```vrp
interface GigabitEthernet0/0/0
 ip address 172.16.0.1 255.255.255.252
#
interface LoopBack0
 ip address 192.168.1.1 255.255.255.0
#
bgp 65000
 router-id 172.16.0.1
 peer 172.16.0.2 as-number 100
 peer 172.16.0.2 connect-interface GigabitEthernet0/0/0
 #
 ipv4-family unicast
  undo synchronization
  network 192.168.1.0
  peer 172.16.0.2 enable
```

---

## Errors Encountered & Fixes

1. **`PE1` ↔ `P1` IBGP session failed to establish (missing LoopBack0 in OSPF):**
   - **Symptom:** BGP neighbor between `PE1` (`10.0.1.1`) and `P1` (`10.0.2.2`) stayed stuck and never reached `Established`.
   - **Root Cause:** `PE1`'s `LoopBack0` (`10.0.1.1/32`) was missing `ospf enable 1 area 0.0.0.0`, so `P1` had no route to `10.0.1.1/32` to complete the `LoopBack0`-sourced TCP 179 handshake.
   - **Fix:** Added `ospf enable 1 area 0.0.0.0` under `PE1` `interface LoopBack0`.
2. **`PE2` `LoopBack0` configured with `/30` mask instead of `/32`:**
   - **Symptom / Risk:** `pe2.cfg` initially had `ip address 10.0.6.6 255.255.255.252`. Because OSPF advertises LoopBack interfaces as `/32` stub hosts by default and LDP's default `lsp-trigger host` requires matching `/32` FECs, LDP LSPs to `10.0.6.6/32` would silently fail.
   - **Fix:** Changed `PE2` `LoopBack0` to `ip address 10.0.6.6 255.255.255.255`.
3. **Public OSPF enabled on CE2-facing interface (`PE2` `GE0/0/0`):**
   - **Symptom / Risk:** `PE2` `GE0/0/0` initially had `ospf enable 1 area 0.0.0.0` in the public backbone process.
   - **Fix:** Binding `GE0/0/0` to `vpn-instance vpna` stripped the public OSPF config; re-applied only `ip address 172.16.5.2 255.255.255.252`.
4. **Hop-by-hop IBGP through `P1`/`P2` & global ASBR EBGP:**
   - **Symptom / Risk:** Initial build ran IBGP hop-by-hop (`PE1` ↔ `P1` ↔ `ASBR-PE1` and `PE2` ↔ `P2` ↔ `ASBR-PE2`), which hits IBGP split horizon without Route Reflectors, and peered `ASBR-PE1` ↔ `ASBR-PE2` in the global unicast BGP table.
   - **Fix:** Removed BGP entirely from `P1` and `P2` (BGP-free MPLS core), established direct `LoopBack0` MP-IBGP VPNv4 sessions between `PE` ↔ `ASBR-PE`, and moved `ASBR-PE1` ↔ `ASBR-PE2` EBGP into `ipv4-family vpn-instance vpna`.

---

## Verification & HCIE Exam Traps

```vrp
display mpls ldp session                             # Confirm Operational LDP sessions in AS 100 and AS 200
display mpls lsp                                     # Verify /32 LDP LSPs (PE1 <-> ASBR-PE1, ASBR-PE2 <-> PE2)
display bgp vpnv4 all peer                           # Confirm MP-IBGP VPNv4 sessions Established on PEs & ASBR-PEs
display bgp vpnv4 vpn-instance vpna peer             # Confirm PE-CE and ASBR-PE1 <-> ASBR-PE2 EBGP Established
display bgp vpnv4 all routing-table 192.168.1.0      # On ASBR-PE2: Label Received/Applied = NULL/<label> (plain IPv4 from ASBR-PE1)
display ip routing-table vpn-instance vpna           # Confirm 192.168.1.0/24 & 192.168.2.0/24 on all PEs/ASBR-PEs
display bgp routing-table                            # On CE2: 192.168.1.0/24 with AS-Path "200 100 65000"
ping -a 192.168.2.1 192.168.1.1                      # On CE2: end-to-end inter-AS VPN reachability to CE1
```

- **No MPLS on the inter-AS link:** Option A sends plain IPv4 packets between `ASBR-PE1` and `ASBR-PE2`. Do **not** enable `mpls` or `mpls ldp` on `ASBR-PE1`/`ASBR-PE2` `GE0/0/0`.
- **Independent RDs/RTs per AS:** Unlike Option B (where `PE1` and `PE2` must match RTs), Option A terminates the VPN at each ASBR-PE—so AS 100 (`RT 1:1`) and AS 200 (`RT 2:2`) can use completely independent RT schemes.
- **Scalability trade-off:** Every VPN requires a dedicated VRF and physical interface (or dot1q sub-interface) on both ASBR-PEs. Use Option B or Option C when scaling to many VPNs.
- **Bind VRF before setting IP:** Always run `ip binding vpn-instance vpna` **before** `ip address` on `PE1`/`PE2`/`ASBR-PE1`/`ASBR-PE2` `GE0/0/0`, as binding clears all existing L3 interface config.
- **Note on `ipv4-family unicast` IBGP peers:** In VRP `V200R003C00`, creating `peer <LoopBack0> as-number <AS>` in global BGP view auto-activates the peer in `ipv4-family unicast` too (harmless here since no public prefixes are advertised, and matches the Huawei Training Material).
