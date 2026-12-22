# Lab 1.1 — Advanced IGP Features

- **Platform:** Huawei eNSP — AR-series routers (**VRP `V200R003C00`**)
- **Domains:** Multi-Area OSPF (Area 0 & Area 1), IS-IS (Area `49.0001`), BFD for OSPF/IS-IS, OSPF IP FRR (LFA), ECMP Control, ABR Type-3 LSA Filtering

## Topology

![Lab 1.1 Topology](./topology.svg)

<details>
<summary>Original eNSP Screenshot (Reference)</summary>

![eNSP Screenshot](./diagram.png)

</details>

## Addressing & Device Roles

| Device | OSPF RID / IS-IS NET | Interfaces & IPs | Role & Special Features | Config |
|---|---|---|---|---|
| **PE1** | OSPF `10.0.1.1` | `GE0/0/0` `10.0.0.1/30` (A0)<br>`GE0/0/1` `10.0.0.5/30` (A0)<br>`Lo0` `10.0.1.1/32` (A0)<br>`Lo2` `10.2.16.16/32` (A0) | Area 0 internal router; shares `10.2.16.16/32` with `P2` for ECMP/FRR testing | [pe1.cfg](./pe1.cfg) |
| **PE2** | OSPF `10.0.2.2` | `GE0/0/0` `10.0.0.2/30` (A0)<br>`GE0/0/1` `10.0.0.9/30` (A0, `cost 2`)<br>`Lo0` `10.0.2.2/32` (A0) | OSPF IP FRR (`loop-free-alternate`), BFD, MQC `traffic policy bfd` for failure simulation | [pe2.cfg](./pe2.cfg) |
| **P1** | OSPF `10.0.5.5` | `GE0/0/0` `10.0.0.13/30` (A0)<br>`GE0/0/1` `10.0.0.6/30` (A0)<br>`GE0/0/2` `10.0.0.17/30` (A1)<br>`Lo0` `10.0.5.5/32` (A0) | OSPF ABR (Area 0 / Area 1); `maximum load-balancing 1`; Area 1 export filter denying `10.3.3.0/24` | [p1.cfg](./p1.cfg) |
| **P2** | OSPF `10.0.6.6` | `GE0/0/0` `10.0.0.14/30` (A0)<br>`GE0/0/1` `10.0.0.10/30` (A0)<br>`Lo0` `10.0.6.6/32` (A0)<br>`Lo2` `10.2.16.16/32` (A0) | Area 0 internal router; shares `10.2.16.16/32` with `PE1` | [p2.cfg](./p2.cfg) |
| **PE3** | OSPF `10.0.3.3`<br>NET `49.0001.0000.0000.0003.00` | `GE0/0/1` `10.0.0.18/30` (OSPF A1)<br>`GE0/0/0` `10.0.0.25/30` (IS-IS 1)<br>`Lo0` `10.0.3.3/32` (A1)<br>`Lo3` `10.3.3.3/24` (A1, `broadcast`) | OSPF Area 1 + IS-IS L1/L2 border router; injects `0.0.0.0/0` into IS-IS Level-1-2 | [pe3.cfg](./pe3.cfg) |
| **PE4** | NET `49.0001.0000.0000.0004.00` | `GE0/0/0` `10.0.0.26/30` (IS-IS 1)<br>`Lo0` `10.0.4.4/32` (IS-IS 1) | IS-IS `level-1` router receiving default route from `PE3` | [pe4.cfg](./pe4.cfg) |

---

## What Was Done

1. **Multi-Area OSPF & Loopback Network Type Tuning**
   - Built OSPF Process 1 across Area 0 (`PE1`, `PE2`, `P1`, `P2`) and Area 1 (`P1`, `PE3`) using interface-level `ospf enable 1 area ...`.
   - Configured `PE3 LoopBack3` (`10.3.3.3/24`) with `ospf network-type broadcast` so OSPF advertises the full `/24` prefix instead of a `/32` host route.
2. **IS-IS Area `49.0001` & Default Route Injection**
   - Configured IS-IS Process 1 between `PE3` (default Level-1-2) and `PE4` (`is-level level-1`).
   - Forced default route advertisement on `PE3` with `default-route-advertise always level-1-2` so `PE4` learns `0.0.0.0/0` regardless of whether a default route exists in `PE3`'s RIB.
3. **BFD for Fast Link Failure Detection (OSPF & IS-IS)**
   - Enabled global `bfd` on all six routers, `bfd all-interfaces enable` in OSPF/IS-IS processes, and per-interface BFD timers (`min-tx-interval 500 min-rx-interval 500`) across all links.
4. **OSPF IP FRR (LFA) & Failure Simulation Policy**
   - Enabled `frr` -> `loop-free-alternate` under OSPF on `PE2` and raised `PE2 GE0/0/1` cost (`ospf cost 2`) so primary path prefers `GE0/0/0` (`PE1`) with a pre-computed LFA backup via `GE0/0/1` (`P2`).
   - Built MQC `traffic policy bfd` on `PE2` matching `acl 3000` (UDP port `3784` BFD + OSPF) with `deny` to simulate a silent control-plane failure and observe sub-second BFD + FRR failover.
5. **OSPF ECMP Limiting & ABR Type-3 LSA Filtering**
   - Limited OSPF equal-cost paths on `P1` to 1 (`maximum load-balancing 1`) for the dual-homed `10.2.16.16/32` prefix.
   - Filtered `10.3.3.0/24` on ABR `P1` using `area 0.0.0.1` -> `filter ip-prefix 1 export` so `PE3`'s `LoopBack3` subnet is blocked from entering Area 0 while all other Area 1 routes pass.

---

## Key Configurations

### ABR Type-3 LSA Filtering & ECMP Limit (`P1`)
```vrp
ip ip-prefix 1 index 10 deny 10.3.3.0 24 greater-equal 24 less-equal 24
ip ip-prefix 1 index 20 permit 0.0.0.0 0 less-equal 32
#
ospf 1 router-id 10.0.5.5
 bfd all-interfaces enable
 maximum load-balancing 1
 area 0.0.0.0
 area 0.0.0.1
  filter ip-prefix 1 export
```

### OSPF IP FRR (LFA), Cost Tuning & BFD Failure Simulation (`PE2`)
```vrp
bfd
#
acl number 3000
 rule 1 permit udp destination-port eq 3784
 rule 2 permit ospf
#
traffic classifier bfd operator or
 if-match acl 3000
traffic behavior bfd
 deny
traffic policy bfd
 classifier bfd behavior bfd
#
interface GigabitEthernet0/0/1
 ip address 10.0.0.9 255.255.255.252
 ospf cost 2
 ospf bfd enable
 ospf bfd min-tx-interval 500 min-rx-interval 500
 ospf enable 1 area 0.0.0.0
#
ospf 1 router-id 10.0.2.2
 bfd all-interfaces enable
 frr
  loop-free-alternate
 area 0.0.0.0
```

### Loopback `/24` Broadcast & IS-IS Default Route + BFD (`PE3` & `PE4`)
```vrp
# PE3
isis 1
 bfd all-interfaces enable
 network-entity 49.0001.0000.0000.0003.00
 default-route-advertise always level-1-2
#
interface GigabitEthernet0/0/0
 ip address 10.0.0.25 255.255.255.252
 isis enable 1
 isis bfd enable
 isis bfd min-tx-interval 500 min-rx-interval 500
#
interface LoopBack3
 ip address 10.3.3.3 255.255.255.0
 ospf network-type broadcast
 ospf enable 1 area 0.0.0.1

# PE4
isis 1
 is-level level-1
 bfd all-interfaces enable
 network-entity 49.0001.0000.0000.0004.00
```

---

## Errors Encountered & Config Notes

- **Consulted troubleshooting errors:** None logged during this lab.
- **Minor config observation (`pe3.cfg` line 43):** `GE0/0/0` (the IS-IS link to `PE4`) has an unused leftover line `ospf bfd min-tx-interval 500 min-rx-interval 500`. It has no operational impact because OSPF is not enabled on `GE0/0/0`, and can be removed with `undo ospf bfd min-tx-interval`.

---

## Verification & HCIE Exam Traps

```vrp
display bfd session all                  # Confirm all OSPF & IS-IS BFD sessions are Up
display ospf bfd session all             # Verify OSPF BFD timers & state
display isis bfd session all             # Verify IS-IS BFD state on PE3/PE4
display ospf routing 10.2.16.16          # Verify LFA backup path on PE2 and single path on P1
display ip routing-table 10.2.16.16 verbose  # Confirm BackupNexthop / FRR active on PE2
display ospf lsdb summary                # Confirm 10.3.3.0/24 is absent in Area 0 on PE1/PE2/P2
display isis route                       # Confirm 0.0.0.0/0 learned on PE4
```

- **Loopback `/32` trap:** OSPF advertises loopback interfaces as `/32` stub hosts by default. Without `ospf network-type broadcast` on `PE3 LoopBack3`, `10.3.3.3/32` would bypass `ip-prefix 1` (`deny 10.3.3.0 24 ge 24 le 24`).
- **ABR `filter export` vs `import` direction:** `filter ... export` inside `area 0.0.0.1` filters Type-3 Summary LSAs **leaving** Area 1 into Area 0 (`import` filters Type-3 LSAs entering Area 1).
- **Global `bfd` prerequisite:** Enabling `bfd all-interfaces enable` under OSPF/IS-IS does nothing unless `bfd` is enabled globally first.
