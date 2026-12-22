# Lab 1.2 — Advanced BGP Features

- **Platform:** Huawei eNSP — AR-series routers (**VRP `V200R003C00`**)
- **Domains:** OSPF Underlay, Secure LoopBack0 EBGP (MD5 + GTSM), IBGP Route Reflection, BGP Communities, AS-Path & Route-Policy Filtering, BGP Outbound Route Filtering (ORF)

## Topology

![Lab 1.2 Topology](./topology.svg)

<details>
<summary>Original eNSP Screenshot (Reference)</summary>

![eNSP Screenshot](./diagram.png)

</details>

## Addressing & BGP Architecture

| Device | AS | Router ID (`Lo0`) | Service Loopbacks | BGP Role & Key Features | Config |
|---|---|---|---|---|---|
| **P1** (HQ) | `65003` | `10.0.5.5/32` | `Lo1` `10.1.5.5/32` (`65003:1`)<br>`Lo2` `10.2.5.5/32` | LoopBack0 EBGP to `P2` (MD5 + GTSM); tags `Lo1` via `Attr`; **ORF sender** (`ip-prefix Branch import`) | [p1.cfg](./p1.cfg) |
| **P2** (RR) | `65100` | `10.0.6.6/32` | — | OSPF Area 0; IBGP **Route Reflector** for peer group `BB` (`PE2`, `PE4`) with `next-hop-local` & `advertise-community`; **ORF receiver** from `P1` | [p2.cfg](./p2.cfg) |
| **PE2** | `65100` | `10.0.2.2/32` | — | OSPF Area 0; IBGP to `P2` (`next-hop-local`, `advertise-community`); EBGP to `PE1` with `route-policy Finance export` | [pe2.cfg](./pe2.cfg) |
| **PE4** | `65100` | `10.0.4.4/32` | — | OSPF Area 0; IBGP to `P2` (`next-hop-local`, `advertise-community`); EBGP to `PE3` with `route-policy Finance export` | [pe4.cfg](./pe4.cfg) |
| **PE1** (Branch 1) | `65001` | `10.0.1.1/32` | `Lo1` `10.1.1.1/32` (`65001:1`)<br>`Lo2` `10.2.1.1/32` | LoopBack0 EBGP to `PE2` (MD5 + GTSM); tags `Lo1` with `65001:1` via `Attr` | [pe1.cfg](./pe1.cfg) |
| **PE3** (Branch 2) | `65002` | `10.0.3.3/32` | `Lo1` `10.1.3.3/32` (`65002:1`)<br>`Lo2` `10.2.3.3/32`<br>`Lo3` `10.3.3.3/32` | LoopBack0 EBGP to `PE4` (MD5 + GTSM); tags `Lo1` with `65002:1` via `Attr`; `Lo3` used to verify BGP ORF | [pe3.cfg](./pe3.cfg) |

---

## What Was Done

1. **Backbone Underlay (OSPF Area 0)**
   - Ran OSPF Process 1 Area 0 across `P2`, `PE2`, and `PE4` (interconnect links + `LoopBack0` interfaces) to provide IBGP next-hop reachability inside AS `65100`.
2. **Secure LoopBack0 EBGP Peering (MD5 + GTSM)**
   - Established all three EBGP sessions (`P1–P2`, `PE1–PE2`, `PE3–PE4`) between `LoopBack0` interfaces using static `/32` host routes, MD5 authentication (`password cipher`), and GTSM (`valid-ttl-hops 255`, which sets outgoing TTL to 255 and permits loopback EBGP without `ebgp-max-hop`).
3. **IBGP Route Reflection & Next-Hop Reachability**
   - Configured `P2` as an IBGP Route Reflector using internal peer group `BB` (`PE2`, `PE4`) with `reflect-client` and `next-hop-local`.
   - Configured `peer 10.0.6.6 next-hop-local` on `PE2` and `PE4` so EBGP-learned branch routes recurse properly inside AS `65100`.
4. **Service Route Control (Communities + AS-Path + Route-Policy)**
   - Requirement: **Only HQ (`P1`) can learn branch `LoopBack2` routes; branches cannot learn each other's `LoopBack2` routes while still learning each other's `LoopBack1` routes.**
   - Tagged `LoopBack1` on `PE1` (`65001:1`), `PE3` (`65002:1`), and `P1` (`65003:1`) via `route-policy Attr export` matching `ip-prefix Com`, and enabled `advertise-community` on every BGP hop including RR `P2`.
   - Applied `route-policy Finance export` on `PE2` (toward `PE1`) and `PE4` (toward `PE3`):
     - `node 10 permit`: matches `community-filter OA` (`LoopBack1` routes allowed)
     - `node 20 deny`: matches `as-path-filter Finance` (`65002$` on `PE2`, `65001$` on `PE4` — blocks peer branch's untagged `LoopBack2`/`LoopBack3`)
     - `node 30 permit`: allows remaining routes (such as HQ's `LoopBack2` `10.2.5.5/32`)
5. **BGP Outbound Route Filtering (ORF)**
   - Added `LoopBack3` (`10.3.3.3/32`) on `PE3` and advertised it into BGP.
   - Configured `P1` with `ip-prefix Branch import` (permitting only `10.1.1.1/32`, `10.2.1.1/32`, `10.1.3.3/32`, `10.2.3.3/32`) and `capability-advertise orf ip-prefix send`, paired with `capability-advertise orf ip-prefix receive` on `P2`, pushing the prefix filter upstream so `P2` drops `10.3.3.3/32` before sending updates to `P1`.

---

## Key Configurations

### Branch Community Tagging (`PE1` — symmetric on `PE3` and `P1`)
```vrp
ip ip-prefix Com index 10 permit 10.1.1.1 32
#
route-policy Attr permit node 10
 if-match ip-prefix Com
 apply community 65001:1
route-policy Attr permit node 100
#
bgp 65001
 ipv4-family unicast
  network 10.1.1.1 255.255.255.255
  network 10.2.1.1 255.255.255.255
  peer 10.0.2.2 route-policy Attr export
  peer 10.0.2.2 advertise-community
```

### Route Reflector, Community Propagation & ORF Receiver (`P2`)
```vrp
bgp 65100
 router-id 10.0.6.6
 peer 10.0.5.5 as-number 65003
 peer 10.0.5.5 connect-interface LoopBack0
 peer 10.0.5.5 valid-ttl-hops 255
 group BB internal
 peer BB connect-interface LoopBack0
 peer 10.0.2.2 as-number 65100
 peer 10.0.2.2 group BB
 peer 10.0.4.4 as-number 65100
 peer 10.0.4.4 group BB
 #
 ipv4-family unicast
  undo synchronization
  peer 10.0.5.5 enable
  peer 10.0.5.5 advertise-community
  peer 10.0.5.5 capability-advertise orf ip-prefix receive
  peer BB enable
  peer BB reflect-client
  peer BB next-hop-local
  peer BB advertise-community
```

### Branch Export Policy (`PE2` — symmetric on `PE4` with `65001:1` / `65001$`)
```vrp
ip as-path-filter Finance permit 65002$
#
ip community-filter basic OA permit 65002:1
ip community-filter basic OA permit 65003:1
#
route-policy Finance permit node 10
 if-match community-filter OA
route-policy Finance deny node 20
 if-match as-path-filter Finance
route-policy Finance permit node 30
#
bgp 65100
 ipv4-family unicast
  peer 10.0.1.1 route-policy Finance export
  peer 10.0.1.1 advertise-community
  peer 10.0.6.6 next-hop-local
  peer 10.0.6.6 advertise-community
```

### BGP ORF Sender (`P1`)
```vrp
ip ip-prefix Branch index 10 permit 10.1.1.1 32
ip ip-prefix Branch index 20 permit 10.2.1.1 32
ip ip-prefix Branch index 30 permit 10.1.3.3 32
ip ip-prefix Branch index 40 permit 10.2.3.3 32
#
bgp 65003
 ipv4-family unicast
  peer 10.0.6.6 ip-prefix Branch import
  peer 10.0.6.6 capability-advertise orf ip-prefix send
```

---

## Errors Encountered & Fixes

### 1. `P1` Could Not Learn `PE1`'s Routes (`10.1.1.1/32`, `10.2.1.1/32`)
- **Symptom:** `P1` learned `PE3`'s routes but received none of `PE1`'s routes.
- **Root Cause:** `PE2` was missing `peer 10.0.6.6 next-hop-local` (present on `PE4`, omitted on `PE2`). Because IBGP does not alter `Next_Hop` by default, `P2` received `PE1`'s routes with `NextHop 10.0.1.1`, which was unreachable in OSPF Area 0. The routes stayed **invalid** (no `*>`) on `P2` and were never advertised to `P1`.
- **Fix:** Added `peer 10.0.6.6 next-hop-local` under `bgp 65100` -> `ipv4-family unicast` on `PE2`.

### 2. `route-policy Attr` Tagged Both `LoopBack1` and `LoopBack2`
- **Symptom:** `ip ip-prefix Com` was created on `P1`, `PE1`, and `PE3`, but `LoopBack2` routes were still getting tagged with communities `6500x:1`.
- **Root Cause:** `route-policy Attr permit node 10` omitted `if-match ip-prefix Com`. In VRP, a `route-policy` node without an `if-match` clause matches **every** route, causing `LoopBack2` to inherit the `OA` community and bypass `PE2`/`PE4`'s `deny node 20`.
- **Fix:** Added `if-match ip-prefix Com` inside `route-policy Attr permit node 10` on `P1`, `PE1`, and `PE3`.

### 3. Inter-Branch `LoopBack1` Routes Dropped After Applying `route-policy Finance`
- **Symptom:** Communities disappeared across the backbone, causing `PE2` and `PE4` to deny each other's `LoopBack1` routes at `deny node 20`.
- **Root Cause:** `P2` had `peer 10.0.5.5 advertise-community` toward `P1`, but was missing `peer BB advertise-community` toward its IBGP RR clients (`PE2`, `PE4`). Huawei VRP strips BGP communities by default unless `advertise-community` is explicitly configured on **every** hop.
- **Fix:** Added `peer BB advertise-community` under `bgp 65100` -> `ipv4-family unicast` on `P2`.

### Minor Config Note
- `p1.cfg` contains an unused classful `network 10.0.0.0` line under `ipv4-family unicast` (matches no exact `/8` entry in `P1`'s RIB; harmless, can be cleaned up with `undo network 10.0.0.0`).

---

## Verification & HCIE Exam Traps

```vrp
display bgp peer                                   # All EBGP & IBGP sessions Established
display bgp routing-table                          # Check *> validity and expected prefixes on P1/PE1/PE3
display bgp routing-table 10.1.3.3 32              # Confirm Community:<65002:1> survives across P2 to PE2
display bgp routing-table 10.2.3.3 32              # Confirm NO community on PE2 (filtered before PE1)
display bgp routing-table peer 10.0.5.5 advertised-routes  # On P2: confirm ORF dropped 10.3.3.3/32 before export
display bgp peer 10.0.5.5 verbose                  # On P2: verify IP-Prefix ORF capability negotiated
ping -a 10.1.5.5 10.1.1.1                          # Verify end-to-end data plane reachability
```

- **Community propagation trap:** Every router in the BGP path (including Route Reflectors) requires `advertise-community`; missing it on even one hop silently strips communities.
- **Basic community-filter OR vs AND:** Two separate `ip community-filter basic OA permit ...` lines evaluate as **OR** (correct here); putting two communities on a single line evaluates as **AND**.
- **Soft refresh after policy edits:** Use `refresh bgp all export` (user view) if routes do not immediately reconverge after editing a `route-policy` or `advertise-community`.
