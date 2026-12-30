# Dual-Stack IS-IS Multi-Topology (MT-ID 0 IPv4 & MT-ID 2 IPv6)

- **Platform:** Huawei eNSP — **4 × AR** routers (**VRP `V200R003C00`**)
- **Domains:** IS-IS Level-2 Dual-Stack (Area `49.0001`), IS-IS Multi-Topology (`ipv6 enable topology ipv6`, RFC 5120), Independent IPv4 (`MT-ID 0`) & IPv6 (`MT-ID 2`) SPF Calculation, Per-Topology Cost-Based Traffic Engineering (`isis cost` vs. `isis ipv6 cost`)

## Topology

![Dual-Stack IS-IS Topology](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & Multi-Topology Architecture

| Device | Role | NET (`Area 49.0001`, Level-2) | Interfaces & Dual-Stack Subnets | IS-IS MT & Metric Config | Config |
|---|---|---|---|---|---|
| **R1** | Traffic-Steering Source | `49.0001.0000.0000.0001.00` | `GE0/0/1`: `10.1.12.1/24` · `2001:DB8:2345:12::1/64`<br>`GE0/0/2`: `10.1.13.1/24` · `2001:DB8:2345:13::1/64` | `ipv6 enable topology ipv6`; **`GE0/0/1`: `isis ipv6 cost 40 level-2`** (IPv4 = `10`); **`GE0/0/2`: `isis cost 40 level-2`** (IPv6 = `10`) | [r1.cfg](./r1.cfg) |
| **R2** | Upper-Path Transit *(IPv4 Preferred)* | `49.0001.0000.0000.0002.00` | `GE0/0/1`: `10.1.12.2/24` · `2001:DB8:2345:12::2/64`<br>`GE0/0/2`: `10.1.24.2/24` · `2001:DB8:2345:24::2/64` | `ipv6 enable topology ipv6`; default cost (`10`) on both interfaces | [r2.cfg](./r2.cfg) |
| **R3** | Lower-Path Transit *(IPv6 Preferred)* | `49.0001.0000.0000.0003.00` | `GE0/0/2`: `10.1.13.3/24` · `2001:DB8:2345:13::3/64`<br>`GE0/0/1`: `10.1.34.3/24` · `2001:DB8:2345:34::3/64` | `ipv6 enable topology ipv6`; default cost (`10`) on both interfaces | [r3.cfg](./r3.cfg) |
| **R4** | Dual-Stack Destination | `49.0001.0000.0000.0004.00` | `GE0/0/2`: `10.1.24.4/24` · `2001:DB8:2345:24::4/64`<br>`GE0/0/1`: `10.1.34.4/24` · `2001:DB8:2345:34::4/64` | `ipv6 enable topology ipv6`; default cost (`10`) on both interfaces | [r4.cfg](./r4.cfg) |

---

## What Was Done

1. **Dual-Stack Ring & Single IS-IS Level-2 Process (`R1`–`R4`)**
   - Enabled IPv6 globally (`ipv6`) and per-interface (`ipv6 enable`) across all 4 AR routers in a square ring (`10.1.12.0/24`, `10.1.13.0/24`, `10.1.24.0/24`, `10.1.34.0/24` paired with `2001:DB8:2345:{12,13,24,34}::/64`).
   - Configured `isis 1` (`is-level level-2`, Area `49.0001`) with both `isis enable 1` and `isis ipv6 enable 1` on every transit link—using a single IS-IS adjacency per link to carry both IPv4 and IPv6 routing information.
2. **IS-IS Multi-Topology (`ipv6 enable topology ipv6`)**
   - Enabled independent IPv6 topology (**MT-ID 2**) alongside the default IPv4 topology (**MT-ID 0**) on all 4 routers so IS-IS runs two separate SPF trees using TLV 229 (MT Capability), TLV 222 (MT-ISN), and TLV 237 (MT IPv6 Reachability).
3. **Asymmetric Per-Topology Traffic Steering on `R1`**
   - Raised the **IPv6** Level-2 cost on `R1` `GE0/0/1` (`R1`→`R2`) to `40` while leaving IPv4 at default `10`, and raised the **IPv4** Level-2 cost on `R1` `GE0/0/2` (`R1`→`R3`) to `40` while leaving IPv6 at default `10`.
   - **Resulting path split from `R1` to `R4`:**
     - **IPv4 (`MT-ID 0`):** `R1` → **`R2`** → `R4` (cost `10 + 10 = 20` vs. `40 + 10 = 50` via `R3`).
     - **IPv6 (`MT-ID 2`):** `R1` → **`R3`** → `R4` (cost `10 + 10 = 20` vs. `40 + 10 = 50` via `R2`).

---

## Key Configurations

### Traffic-Steering Router (`R1`)
```vrp
ipv6
#
isis 1
 is-level level-2
 network-entity 49.0001.0000.0000.0001.00
 ipv6 enable topology ipv6
#
interface GigabitEthernet0/0/1
 ipv6 enable
 ip address 10.1.12.1 255.255.255.0
 ipv6 address 2001:DB8:2345:12::1/64
 isis enable 1
 isis ipv6 enable 1
 isis ipv6 cost 40 level-2
#
interface GigabitEthernet0/0/2
 ipv6 enable
 ip address 10.1.13.1 255.255.255.0
 ipv6 address 2001:DB8:2345:13::1/64
 isis enable 1
 isis ipv6 enable 1
 isis cost 40 level-2
```

### Transit / Destination Routers (`R2`; `R3` & `R4` mirror with respective NETs & subnets)
```vrp
ipv6
#
isis 1
 is-level level-2
 network-entity 49.0001.0000.0000.0002.00
 ipv6 enable topology ipv6
#
interface GigabitEthernet0/0/1
 ipv6 enable
 ip address 10.1.12.2 255.255.255.0
 ipv6 address 2001:DB8:2345:12::2/64
 isis enable 1
 isis ipv6 enable 1
#
interface GigabitEthernet0/0/2
 ipv6 enable
 ip address 10.1.24.2 255.255.255.0
 ipv6 address 2001:DB8:2345:24::2/64
 isis enable 1
 isis ipv6 enable 1
```

---

## Errors Encountered & Notes

- Clean build—no configuration errors encountered.
- **Note on return path symmetry:** Cost steering (`40`) is applied outbound on `R1` only (`R2`–`R4` keep default cost `10`), so outbound `R1 → R4` traffic cleanly splits (`IPv4` via `R2`, `IPv6` via `R3`), while return traffic from `R4` follows `R4`'s own shortest path to each destination prefix.

---

## Verification & HCIE Exam Traps

```vrp
# Adjacency & Multi-Topology LSDB:
display isis peer                                    # Confirm Level-2 Up adjacencies (single adjacency carries IPv4 + IPv6)
display isis lsdb verbose                            # Verify MT-ID 0/2 (TLV 229), MT-ISN (TLV 222, cost 40), MT-IPv6 (TLV 237)

# Independent IPv4 & IPv6 routing tables (on R1):
display isis route                                   # 10.1.34.0/24 via 10.1.12.2 (GE0/0/1, Cost 30); 10.1.24.0/24 via R2 (Cost 20)
display isis route ipv6                              # 2001:DB8:2345:24::/64 via R3 FE80:: (GE0/0/2, Cost 30); :34::/64 via R3 (Cost 20)

# Path-separation proof (on R1):
tracert 10.1.34.4                                    # Must go via R2 (10.1.12.2 -> 10.1.24.4)
tracert ipv6 2001:DB8:2345:24::4                     # Must go via R3 (2001:DB8:2345:13::3 -> 2001:DB8:2345:34::4)
```

- **Standard Topology (`ST`) vs. Multi-Topology (`MT`) trap:** Without **`ipv6 enable topology ipv6`** (i.e., using `ipv6 enable topology standard`), IPv4 and IPv6 share a single SPF tree—`isis ipv6 cost` cannot compute a separate IPv6 path, and any IPv4-only link in the domain can silently blackhole IPv6 traffic.
- **MT mode must match across the domain:** Mixing `topology standard` on one router and `topology ipv6` on another breaks IPv6 SPF computation because ST uses TLV 236 (`IPv6 Reachability`) + IPv4 neighbor TLVs, whereas MT uses **TLV 222 (`MT-ISN`)** + **TLV 237 (`MT IPv6 Reachability`)**.
- **`cost-style wide` reminder:** Default narrow style caps IPv4 link costs at `63` (cost `40` fits here), while MT IPv6 TLVs (`222`/`237`) natively use wide-format 24-bit metrics. In larger labs or whenever using costs `> 63`, MPLS TE, or SR, configure **`cost-style wide`** consistently on all IS-IS routers.
- **Per-interface dual activation:** Enabling `isis enable 1` on an interface only activates IPv4 IS-IS—you must **also** configure **`isis ipv6 enable 1`** (plus `ipv6 enable`) on every link carrying IPv6.
