# Lab 4.1 — Pure-IPv6 Multi-Protocol Routing (OSPFv3 + IPv6 IS-IS + BGP4+)

- **Platform:** Huawei eNSP — **6 × AR** routers (**VRP `V200R003C00`**, zero `NE40E` VMs needed)
- **Reference:** *HCIE-Datacom V1.0 Lab Guide (VRP)* — Section 4.1 *IPv6 Routing* (`p. 92–112`)
- **Domains:** Pure-IPv6 Network (Zero IPv4 Interface Addresses), OSPFv3 Area 0 (`instance 1`), IPv6-Only IS-IS Level-2 Multi-Topology (`ipv6 enable topology ipv6`, P2P), Mutual OSPFv3 ↔ IS-IS Redistribution, BGP4+ (`ipv6-family unicast`) Route Reflection (`next-hop-local`) & Multihop LoopBack0 EBGP, BGP-to-IS-IS Redistribution for BGP-Free Transit

## Topology

![Lab 4.1 IPv6 Routing Topology](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & Pure-IPv6 Architecture

| Device | Role / AS | `LoopBack0` / `LoopBack1` | 32-Bit Router-ID | Interfaces (`/126`) | Protocols & Redistribution | Config |
|---|---|---|---|---|---|---|
| **PE1** | Branch 1 Edge (`AS 65100`) | `Lo0`: `2001::1:1/128` | `10.0.1.1` | `GE0/0/0`: `2001::1/126` | OSPFv3 Area 0 (`instance 1`); IBGP4+ client to `P2` (`2001::6:6`) | [pe1.cfg](./pe1.cfg) |
| **PE2** | Branch 1 IGP Border *(BGP-Free)* | `Lo0`: `2001::2:2/128` *(OSPFv3)* | `10.0.2.2` | `GE0/0/0`: `2001::2/126` (OSPFv3)<br>`GE0/0/1`: `2001::9/126` (IS-IS P2P) | OSPFv3 Area 0 (`instance 1`) ↔ IPv6 IS-IS L2 (`49.0001.0002...`) **mutual redistribution**; no BGP | [pe2.cfg](./pe2.cfg) |
| **P2** | Backbone Core RR & ASBR (`AS 65100`) | `Lo0`: `2001::6:6/128` *(IS-IS)* | `10.0.6.6` | `GE0/0/0`: `2001::E/126` (Static)<br>`GE0/0/1`: `2001::A/126` (IS-IS P2P)<br>`GE0/0/2`: `2001::15/126` (IS-IS P2P) | IPv6 IS-IS L2 (`ipv6 import-route bgp`); BGP4+ (`import-route isis 1`, RR `reflect-client` + `next-hop-local` for `PE1`/`PE3`, multihop EBGP4+ to `P1` `2001::5:5`); static `2001::5:5/128 → 2001::D` | [p2.cfg](./p2.cfg) |
| **P1** | HQ Edge (`AS 65003`) | `Lo0`: `2001::5:5/128`<br>`Lo1`: `2001::1:5:5/128` *(Service)* | `10.0.5.5` | `GE0/0/0`: `2001::D/126` (Static) | Multihop EBGP4+ (`ebgp-max-hop 255`, `Lo0`) to `P2` (`2001::6:6`); advertises `2001::1:5:5/128`; static `2001::6:6/128 → 2001::E` | [p1.cfg](./p1.cfg) |
| **PE4** | Branch 2 IGP Border *(BGP-Free)* | `Lo0`: `2001::4:4/128` *(OSPFv3)* | `10.0.4.4` | `GE0/0/0`: `2001::1A/126` (OSPFv3)<br>`GE0/0/1`: `2001::16/126` (IS-IS P2P) | OSPFv3 Area 0 (`instance 1`) ↔ IPv6 IS-IS L2 (`49.0001.0004...`) **mutual redistribution**; no BGP | [pe4.cfg](./pe4.cfg) |
| **PE3** | Branch 2 Edge (`AS 65100`) | `Lo0`: `2001::3:3/128` | `10.0.3.3` | `GE0/0/0`: `2001::19/126` | OSPFv3 Area 0 (`instance 1`); IBGP4+ client to `P2` (`2001::6:6`) | [pe3.cfg](./pe3.cfg) |

---

## What Was Done

1. **Pure-IPv6 Underlay & Branch OSPFv3 (`instance 1`)**
   - Enabled IPv6 globally (`ipv6`) and per-interface (`ipv6 enable`) on all 6 AR routers using `/126` point-to-point links and `/128` loopbacks—with **zero IPv4 interface addresses** anywhere in the topology.
   - Configured OSPFv3 Process 1 Area 0 **`instance 1`** with explicit 32-bit Router-IDs (`10.0.x.x`) in Branch 1 (`PE1`–`PE2`) and Branch 2 (`PE4`–`PE3`).
2. **IPv6-Only IS-IS Level-2 Core & Mutual IGP Redistribution**
   - Built an IPv6-only IS-IS Level-2 wide-metric P2P core (`ipv6 enable topology ipv6`, `isis ipv6 enable 1`, `isis circuit-type p2p`) across `PE2`–`P2`–`PE4`.
   - Configured mutual redistribution between OSPFv3 and IPv6 IS-IS on `PE2` and `PE4` (`isis 1` `ipv6 import-route ospfv3 1` and `ospfv3 1` `import-route isis 1`) so `PE1` (`2001::1:1/128`) and `PE3` (`2001::3:3/128`) can reach `P2` (`2001::6:6/128`).
3. **BGP4+ Route Reflection, Multihop EBGP & Blackhole Prevention**
   - Configured static `/128` routes between `P1` and `P2` to bring up multihop LoopBack0 EBGP4+ (`ebgp-max-hop 255`), advertising HQ service prefix `2001::1:5:5/128` into `AS 65100`.
   - Configured `P2` as a BGP4+ Route Reflector (`reflect-client`, `next-hop-local`) for `PE1` and `PE3`, imported IS-IS into BGP4+ (`import-route isis 1`) so HQ learns all branch routes, and imported BGP into IS-IS (`ipv6 import-route bgp`) so BGP-free transit routers `PE2` and `PE4` do not blackhole traffic toward `2001::1:5:5/128`.

---

## Key Configurations

### Core RR & ASBR (`P2`)
```vrp
ipv6
#
isis 1
 is-level level-2
 cost-style wide
 network-entity 49.0001.0006.0006.0006.00
 is-name P2
 ipv6 enable topology ipv6
 ipv6 import-route bgp
#
interface GigabitEthernet0/0/0
 ipv6 enable
 ipv6 address 2001::E/126
interface GigabitEthernet0/0/1
 ipv6 enable
 ipv6 address 2001::A/126
 isis ipv6 enable 1
 isis circuit-type p2p
interface GigabitEthernet0/0/2
 ipv6 enable
 ipv6 address 2001::15/126
 isis ipv6 enable 1
 isis circuit-type p2p
interface LoopBack0
 ipv6 enable
 ipv6 address 2001::6:6/128
 isis ipv6 enable 1
#
bgp 65100
 router-id 10.0.6.6
 peer 2001::1:1 as-number 65100
 peer 2001::1:1 connect-interface LoopBack0
 peer 2001::3:3 as-number 65100
 peer 2001::3:3 connect-interface LoopBack0
 peer 2001::5:5 as-number 65003
 peer 2001::5:5 ebgp-max-hop 255
 peer 2001::5:5 connect-interface LoopBack0
 ipv6-family unicast
  import-route isis 1
  peer 2001::1:1 enable
  peer 2001::1:1 reflect-client
  peer 2001::1:1 next-hop-local
  peer 2001::3:3 enable
  peer 2001::3:3 reflect-client
  peer 2001::3:3 next-hop-local
  peer 2001::5:5 enable
#
ipv6 route-static 2001::5:5 128 2001::D
```

### IGP Redistribution Border (`PE2`; `PE4` mirrors with `2001::4:4`, `::1A`, `::16`)
```vrp
isis 1
 is-level level-2
 cost-style wide
 network-entity 49.0001.0002.0002.0002.00
 is-name PE2
 ipv6 enable topology ipv6
 ipv6 import-route ospfv3 1
#
ospfv3 1
 router-id 10.0.2.2
 import-route isis 1
#
interface GigabitEthernet0/0/0
 ipv6 enable
 ipv6 address 2001::2/126
 ospfv3 1 area 0.0.0.0 instance 1
interface GigabitEthernet0/0/1
 ipv6 enable
 ipv6 address 2001::9/126
 isis ipv6 enable 1
 isis circuit-type p2p
```

### HQ Edge (`P1` · `AS 65003`)
```vrp
interface GigabitEthernet0/0/0
 ipv6 enable
 ipv6 address 2001::D/126
interface LoopBack0
 ipv6 enable
 ipv6 address 2001::5:5/128
interface LoopBack1
 ipv6 enable
 ipv6 address 2001::1:5:5/128
#
bgp 65003
 router-id 10.0.5.5
 peer 2001::6:6 as-number 65100
 peer 2001::6:6 ebgp-max-hop 255
 peer 2001::6:6 connect-interface LoopBack0
 ipv6-family unicast
  network 2001::1:5:5 128
  peer 2001::6:6 enable
#
ipv6 route-static 2001::6:6 128 2001::E
```

---

## Errors Encountered & Fixes

1. **IS-IS Broadcast DIS `Circuit Id` surprise (`P2.02` vs. `PE2.01`):**
   - **Observation:** Before setting `isis circuit-type p2p`, `display isis peer` on `P2` showed `PE4` with `Circuit Id = P2.02` and `PE2` with `PE2.01`.
   - **Explanation:** On default Broadcast Ethernet links, `Circuit Id` displays the **DIS Pseudonode ID** (`<DIS>.<LocalCircuitID>`), elected by highest priority (`64`, tied) then highest interface MAC (`SNPA`, not System ID).
   - **Fix:** Added `isis circuit-type p2p` on both ends of `PE2`–`P2` and `P2`–`PE4` to eliminate Broadcast DIS election and Pseudonode LSPs.
2. **`P1` ↔ `P2` LoopBack0 ping & EBGP4+ peering failed (`2001::5:5` ↔ `2001::6:6`):**
   - **Root Cause:** `P1`'s `LoopBack0` was accidentally configured as **`2001::6:6/128`** (duplicate of `P2`'s `LoopBack0`) instead of `2001::5:5/128`. Its local `Direct` route (preference `0`) overrode `P1`'s static route `2001::6:6/128 → 2001::E` (preference `60`).
   - **Fix:** Ran `undo ipv6 address 2001::6:6 128` first (VRP IPv6 adds rather than overwrites!) and configured `ipv6 address 2001::5:5 128` under `P1` `LoopBack0`.
3. **Minor hygiene note:** `P1` contains an empty unused `isis 1` block (harmless).

---

## Verification & HCIE Exam Traps

```vrp
# IGP checks:
display ospfv3 peer                                  # PE1<->PE2 and PE3<->PE4 Full (Instance 1)
display isis peer                                    # On P2: PE2 & PE4 Up (Level-2, P2P)
display isis route ipv6                              # Confirm redistributed OSPFv3 & BGP IPv6 routes

# BGP4+ checks:
display bgp ipv6 peer                                # On P2: PE1 (::1:1), PE3 (::3:3), P1 (::5:5) all Established
display bgp ipv6 routing-table                       # Confirm 2001::1:5:5/128 reflected to PE1/PE3 with NH 2001::6:6

# End-to-end pure-IPv6 tests:
ping ipv6 -a 2001::1:5:5 2001::1:1                   # On P1: HQ -> Branch 1
ping ipv6 -a 2001::1:5:5 2001::3:3                   # On P1: HQ -> Branch 2
ping ipv6 -a 2001::1:1 2001::3:3                     # On PE1: Branch 1 -> Branch 2
```

- **VRP `ipv6 address` is additive, NOT overwriting:** Typing a new `ipv6 address` on an interface leaves the wrong IPv6 address active alongside it—always run `undo ipv6 address <old>` explicitly!
- **Why `P2` needs BOTH `next-hop-local` AND `ipv6 import-route bgp`:**
  1. `next-hop-local` ensures `PE1`/`PE3` can resolve the BGP next hop (`2001::6:6`, instead of `P1`'s `2001::5:5` which is unknown in the IGP).
  2. Because `PE2` and `PE4` do **not** run BGP (and there is no MPLS tunnel), `P2` must import `2001::1:5:5/128` into IS-IS (`ipv6 import-route bgp`) so `PE2`/`PE4` have a forwarding entry instead of dropping packets as a BGP blackhole.
- **Explicit 32-bit `router-id` in pure-IPv6 networks:** With zero IPv4 interfaces on any router, neither `ospfv3` nor `bgp` can auto-select a Router-ID—manual `router-id <x.x.x.x>` is mandatory on every router.
- **OSPFv3 `instance 1` mismatch:** Both sides of a link must configure the exact same `instance <id>` (default `0` if omitted), otherwise OSPFv3 Hellos are silently discarded.
