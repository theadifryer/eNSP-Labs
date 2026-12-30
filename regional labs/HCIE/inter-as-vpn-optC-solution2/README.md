# Inter-AS MPLS L3VPN — Option C (Solution 2 · RRs + LDP-to-BGP-LU Stitching)

- **Platform:** Huawei eNSP — AR-series routers (**VRP `V200R003C00`**)
- **Reference:** *HCIE-Datacom V1.0 Training Material* — Inter-AS MPLS L3VPN, Option C (Solution 2) Configuration Example (`p. 509–512`)
- **Domains:** Multi-AS OSPF Area 0 Underlay, MPLS LDP, Inter-AS EBGP-LU (`policy1`, `label-route-capability`), LDP-to-BGP-LU LSP Stitching (`import-route bgp` + `lsp-trigger bgp-label-route`), Inter-AS RR Multihop MP-EBGP VPNv4 (`next-hop-invariable`), 2-Label MPLS Stack, PE-CE EBGP

## Topology

![Inter-AS VPN Option C Solution 2 Topology](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & Inter-AS VPN Architecture

| Device | Role / Domain | `LoopBack0` (RID / LSR-ID) | Interfaces & Subnets | VPN / RR / LSP Stitching Configuration | Config |
|---|---|---|---|---|---|
| **CE1** | Site 1 CE (`AS 65000`) | `192.168.1.1/24` *(service)* | `GE0/0/0`: `10.0.0.1/30` | BGP RID `10.0.0.1`; EBGP to `PE1` (`10.0.0.2`, `AS 100`); advertises `192.168.1.0/24` | [ce1.cfg](./ce1.cfg) |
| **PE1** | AS 100 Edge PE (`AS 100`) | `10.0.1.1/32` | `GE0/0/0`: `10.0.0.2/30` (`vpna`)<br>`GE0/0/1`: `10.0.0.5/30` (OSPF/LDP)<br>`GE0/0/2`: `10.0.0.25/30` (to `RR1`) | **`vpna`** (`RD 100:1`, RT `1:1` both); MP-IBGP VPNv4 ↔ `RR1` (`10.0.7.7`); EBGP in `vpna` ↔ `CE1`; reaches `PE2` via OSPF-triggered LDP LSP | [pe1.cfg](./pe1.cfg) |
| **RR1** | AS 100 VPNv4 RR (`AS 100`) | `10.0.7.7/32` | `GE0/0/0`: `10.0.0.26/30` (OSPF/LDP) | Control-plane only; `undo policy vpn-target`; MP-IBGP VPNv4 ↔ `PE1` (`next-hop-invariable`) & Multihop MP-EBGP VPNv4 ↔ `RR2` (`10.0.8.8`, `ebgp-max-hop 100`, `next-hop-invariable`) | [rr1.cfg](./rr1.cfg) |
| **P1** | AS 100 Core P (`AS 100`) | `10.0.2.2/32` | `GE0/0/1`: `10.0.0.6/30` (OSPF/LDP)<br>`GE0/0/0`: `10.0.0.9/30` (OSPF/LDP) | **BGP-free & VRF-free** — runs OSPF Area 0 + MPLS LDP (learns `10.0.6.6/32` & `10.0.8.8/32` via OSPF) | [p1.cfg](./p1.cfg) |
| **ASBR-PE1** | AS 100 Border LSR (`AS 100`) | `10.0.3.3/32` | `GE0/0/1`: `10.0.0.10/30` (OSPF/LDP)<br>`GE0/0/0`: `10.0.34.1/24` (`mpls` only) | **No VRF & No VPNv4**; `network 10.0.1.1/32` & `10.0.7.7/32`; EBGP-LU ↔ `ASBR-PE2` (`policy1` + `label-route-capability`); `ospf 1`: `import-route bgp`; `mpls`: `lsp-trigger bgp-label-route` | [asbr-pe1.cfg](./asbr-pe1.cfg) |
| **ASBR-PE2** | AS 200 Border LSR (`AS 200`) | `10.0.4.4/32` | `GE0/0/0`: `10.0.34.2/24` (`mpls` only)<br>`GE0/0/1`: `10.0.0.13/30` (OSPF/LDP) | **No VRF & No VPNv4**; `network 10.0.6.6/32` & `10.0.8.8/32`; EBGP-LU ↔ `ASBR-PE1` (`policy1` + `label-route-capability`); `ospf 1`: `import-route bgp`; `mpls`: `lsp-trigger bgp-label-route` | [asbr-pe2.cfg](./asbr-pe2.cfg) |
| **P2** | AS 200 Core P (`AS 200`) | `10.0.5.5/32` | `GE0/0/0`: `10.0.0.14/30` (OSPF/LDP)<br>`GE0/0/1`: `10.0.0.17/30` (OSPF/LDP) | **BGP-free & VRF-free** — runs OSPF Area 0 + MPLS LDP (learns `10.0.1.1/32` & `10.0.7.7/32` via OSPF) | [p2.cfg](./p2.cfg) |
| **RR2** | AS 200 VPNv4 RR (`AS 200`) | `10.0.8.8/32` | `GE0/0/0`: `10.0.0.30/30` (OSPF/LDP) | Control-plane only; `undo policy vpn-target`; MP-IBGP VPNv4 ↔ `PE2` (`next-hop-invariable`) & Multihop MP-EBGP VPNv4 ↔ `RR1` (`10.0.7.7`, `ebgp-max-hop 100`, `next-hop-invariable`) | [rr2.cfg](./rr2.cfg) |
| **PE2** | AS 200 Edge PE (`AS 200`) | `10.0.6.6/32` | `GE0/0/1`: `10.0.0.18/30` (OSPF/LDP)<br>`GE0/0/2`: `10.0.0.29/30` (to `RR2`)<br>`GE0/0/0`: `10.0.0.21/30` (`vpna`) | **`vpna`** (`RD 200:6`, RT `1:1` both — **matches `PE1`**); MP-IBGP VPNv4 ↔ `RR2` (`10.0.8.8`); EBGP in `vpna` ↔ `CE2`; reaches `PE1` via OSPF-triggered LDP LSP | [pe2.cfg](./pe2.cfg) |
| **CE2** | Site 2 CE (`AS 65001`) | `192.168.2.1/24` *(service)* | `GE0/0/0`: `10.0.0.22/30` | BGP RID `10.0.0.22`; EBGP to `PE2` (`10.0.0.21`, `AS 200`); advertises `192.168.2.0/24` | [ce2.cfg](./ce2.cfg) |

---

## What Was Done

1. **Intra-AS MPLS Backbones & PE-CE VPN (`vpna`)**
   - Configured OSPF Area 0 and MPLS LDP across **AS 100** (`PE1`, `RR1`, `P1`, `ASBR-PE1`) and **AS 200** (`ASBR-PE2`, `P2`, `PE2`, `RR2`), keeping `P1` and `P2` BGP-free.
   - Created `ip vpn-instance vpna` on `PE1` (`RD 100:1`, `RT 1:1` both) and `PE2` (`RD 200:6`, `RT 1:1` both), bound `GE0/0/0` to `vpna`, and established PE-CE EBGP with `CE1` (`AS 65000`) and `CE2` (`AS 65001`).
2. **Inter-AS EBGP-LU + LDP-to-BGP-LU Stitching (`ASBR-PE1` ↔ `ASBR-PE2`)**
   - Enabled **`mpls` only (no `mpls ldp`)** on `ASBR-PE1`/`ASBR-PE2` `GE0/0/0` (`10.0.34.1/24` ↔ `10.0.34.2/24`).
   - Originated both the local **PE** and **RR** `/32` LoopBacks into BGP on each ASBR (`10.0.1.1/32` & `10.0.7.7/32` on `ASBR-PE1`; `10.0.6.6/32` & `10.0.8.8/32` on `ASBR-PE2`) and advertised them across the inter-AS link with `route-policy policy1 export` (`apply mpls-label`) + `label-route-capability`.
   - Configured **`ospf 1` → `import-route bgp`** and **`mpls` → `lsp-trigger bgp-label-route`** on both ASBR-PEs so each AS's OSPF/LDP builds intra-AS LDP LSPs for the remote PE/RR `/32`s and the ASBR-PEs **stitch** incoming LDP labels directly to outgoing EBGP-LU labels—eliminating IBGP-LU on PEs and cutting the data-plane stack from 3 labels (Solution 1) down to **2 labels (`[LDP/BGP-LU | VPN]`)**.
3. **Inter-AS Route Reflector Control Plane (`PE1` ↔ `RR1` ↔ `RR2` ↔ `PE2`)**
   - Configured `RR1` (`10.0.7.7`) and `RR2` (`10.0.8.8`) as control-plane-only VPNv4 Route Reflectors (`undo policy vpn-target`), peering via multihop MP-EBGP (`ebgp-max-hop 100`) with **`next-hop-invariable`** on **both** the EBGP (`RR1` ↔ `RR2`) and IBGP (`RR1` ↔ `PE1`, `RR2` ↔ `PE2`) VPNv4 peers.
   - Because Next-Hop remains `PE1` (`10.0.1.1`) / `PE2` (`10.0.6.6`) end-to-end, all VPN data traffic travels directly along the stitched LSP `PE1` ↔ `P1` ↔ `ASBR-PE1` ↔ `ASBR-PE2` ↔ `P2` ↔ `PE2`, completely bypassing `RR1` and `RR2`.

---

## Key Configurations

### LDP-to-BGP-LU Stitching (`ASBR-PE1`; `ASBR-PE2` mirrors with `10.0.6.6/32` & `10.0.8.8/32`)
```vrp
mpls lsr-id 10.0.3.3
mpls
 lsp-trigger bgp-label-route
#
mpls ldp
#
interface GigabitEthernet0/0/0
 ip address 10.0.34.1 255.255.255.0
 mpls
#
bgp 100
 router-id 10.0.3.3
 peer 10.0.34.2 as-number 200
 #
 ipv4-family unicast
  undo synchronization
  network 10.0.1.1 255.255.255.255
  network 10.0.7.7 255.255.255.255
  peer 10.0.34.2 enable
  peer 10.0.34.2 route-policy policy1 export
  peer 10.0.34.2 label-route-capability
#
ospf 1 router-id 10.0.3.3
 import-route bgp
 area 0.0.0.0
#
route-policy policy1 permit node 1
 apply mpls-label
```

### Control-Plane-Only VPNv4 RR (`RR1`; `RR2` mirrors in AS 200)
```vrp
bgp 100
 peer 10.0.1.1 as-number 100
 peer 10.0.1.1 connect-interface LoopBack0
 peer 10.0.8.8 as-number 200
 peer 10.0.8.8 ebgp-max-hop 100
 peer 10.0.8.8 connect-interface LoopBack0
 #
 ipv4-family vpnv4
  undo policy vpn-target
  peer 10.0.1.1 enable
  peer 10.0.1.1 next-hop-invariable
  peer 10.0.8.8 enable
  peer 10.0.8.8 next-hop-invariable
```

### Edge PE Configuration (`PE1`; `PE2` mirrors in AS 200 with RD `200:6`, RT `1:1`)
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
 peer 10.0.7.7 as-number 100
 peer 10.0.7.7 connect-interface LoopBack0
 #
 ipv4-family vpnv4
  policy vpn-target
  peer 10.0.7.7 enable
 #
 ipv4-family vpn-instance vpna
  peer 10.0.0.1 as-number 65000
```

---

## Errors Encountered & Fixes

1. **`PE1` and `PE2` missing `ipv4-family vpnv4` activation toward `RR1` / `RR2`:**
   - **Symptom:** No VPNv4 peerings or VPN routes existed between `PE1` ↔ `RR1` or `PE2` ↔ `RR2` despite IBGP being configured under `ipv4-family unicast`.
   - **Fix:** Added `ipv4-family vpnv4` with `peer 10.0.7.7 enable` on `PE1` and `peer 10.0.8.8 enable` on `PE2`.
2. **`RR2` configured with `peer 10.0.6.6 next-hop-local` instead of `next-hop-invariable`:**
   - **Symptom / Risk:** `RR2` overwrote `PE1`'s `192.168.1.0/24` Next-Hop from `10.0.1.1` to `10.0.8.8` (`RR2`), pulling `PE2` → `CE1` data traffic onto the control-plane-only RR and blackholing it.
   - **Fix:** Replaced `peer 10.0.6.6 next-hop-local` with `peer 10.0.6.6 next-hop-invariable` on `RR2`.
3. **Minor Config Notes (non-breaking):**
   - `asbr-pe1.cfg` contains an unused `route-policy policy2` and `asbr-pe2.cfg` contains an unused `route-policy poliy2` (leftover from Solution 1; Solution 2 uses only `policy1`).
   - `rr1.cfg` and `rr2.cfg` rely on implicit BGP Router IDs (`10.0.7.7` / `10.0.8.8`).

---

## Verification & HCIE Exam Traps

```vrp
display mpls lsp                                     # On ASBR-PE1: confirm LDP InLabel swaps to EBGP-LU OutLabel for 10.0.6.6 & 10.0.8.8
display mpls lsp fec 10.0.6.6 32 verbose             # Confirm stitched LSP OutInterface = GE0/0/0, NextHop = 10.0.34.2
display bgp vpnv4 all peer                           # On RR1/RR2/PE1/PE2: confirm PE-RR and RR1-RR2 VPNv4 Established
display ip routing-table vpn-instance vpna 192.168.1.0 verbose  # On PE2: NextHop MUST be 10.0.1.1 (PE1), Neighbour = 10.0.8.8 (RR2), TunnelID != 0x0
ping -a 192.168.1.1 192.168.2.1                      # On CE1: end-to-end Option C Solution 2 reachability
tracert -a 192.168.1.1 192.168.2.1                   # Verify data path bypasses RR1 (10.0.0.26) & RR2 (10.0.0.30) completely
```

- **No `mpls ldp` between ASBRs:** `lsp-trigger bgp-label-route` builds **intra-AS** LDP LSPs on the ASBR-PEs toward `P1`/`P2` for remote EBGP-LU prefixes—the inter-AS `GE0/0/0` link itself still uses `mpls` only (no LDP).
- **Both `next-hop-invariable` directions matter on RRs:** Without `next-hop-invariable` on `RR1` ↔ `RR2` (EBGP) **and** `RR` ↔ `PE` (IBGP), the RR rewrites the VPNv4 Next-Hop to itself and pulls customer traffic onto a VRF-free control-plane RR.
- **Don't forget to advertise RR LoopBacks too:** `ASBR-PE1` must advertise **both** `10.0.1.1/32` (`PE1`, for data forwarding) **and** `10.0.7.7/32` (`RR1`, so `RR1` ↔ `RR2` multihop MP-EBGP can reach each other).
- **Scaling to multiple PEs per AS:** With 1 PE per AS, `RR1`/`RR2` only relay `IBGP ↔ EBGP`, so `reflect-client` is optional. If you add a second PE in the same AS, add `peer <PE> reflect-client` on the local RR.
