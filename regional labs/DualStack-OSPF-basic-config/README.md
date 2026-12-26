# Dual-Stack Multi-Area OSPF (OSPFv2 + OSPFv3)

- **Platform:** Huawei eNSP — **5 × AR** routers (**VRP `V200R003C00`**) + **1 × L2 Switch (`SW1`)**
- **Domains:** Multi-Area Dual-Stack Routing (Areas `1`, `0`, and `2`), OSPFv2 (IPv4) & OSPFv3 (IPv6) Side-by-Side Operation, Broadcast Multi-Access DR/BDR Election (`SW1` Segment), ABR Inter-Area LSA Generation (Type 3 Summary & Type 3 Inter-Area-Prefix), OSPFv3 Link-Local Adjacencies & Topology/Prefix LSA Separation (Types 1/2/8/9)

## Topology

![Dual-Stack OSPF Topology](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & Multi-Area Architecture

| Device | Role | `LoopBack0` / Router-ID (`v2` & `v3`) | Interfaces & Dual-Stack Subnets | OSPF Areas | Config |
|---|---|---|---|---|---|
| **R1** | Internal Router (Area 1) | `10.1.1.1/32` *(in OSPFv2 Area 1)* | `GE0/0/1`: `10.1.12.1/24` · `2001:DB8:2345:12::1/64` | Area `1` (`0.0.0.1`) | [r1.cfg](./r1.cfg) |
| **R2** | **ABR** (Area 1 ↔ Area 0) | `10.1.2.2/32` | `GE0/0/1`: `10.1.12.2/24` · `2001:DB8:2345:12::2/64` (Area 1)<br>`GE0/0/0`: `10.1.23.2/24` · `2001:DB8:2345:23::2/64` (Area 0) | Area `1` & Area `0` | [r2.cfg](./r2.cfg) |
| **R3** | **ABR** (Area 0 ↔ Area 2) | `10.1.3.3/32` | `GE0/0/0`: `10.1.23.3/24` · `2001:DB8:2345:23::3/64` (Area 0)<br>`GE0/0/2`: `10.1.35.3/24` · `2001:DB8:2345:35::3/64` (Area 2) | Area `0` & Area `2` | [r3.cfg](./r3.cfg) |
| **R4** | Backbone Router (Area 0) | `10.1.4.4/32` *(Highest RID → Default DR)* | `GE0/0/0`: `10.1.23.4/24` · `2001:DB8:2345:23::4/64` (Area 0) | Area `0` (`0.0.0.0`) | [r4.cfg](./r4.cfg) |
| **R5** | Internal Router (Area 2) | `10.1.5.5/32` | `GE0/0/0`: `10.1.35.5/24` · `2001:DB8:2345:35::5/64` (Area 2) | Area `2` (`0.0.0.2`) | [r5.cfg](./r5.cfg) |
| **SW1** | Area 0 L2 Switch (MA Segment) | — | `GE0/0/1` → `R2`, `GE0/0/2` → `R3`, `GE0/0/3` → `R4` (default VLAN 1) | Transparent L2 Broadcast | — |

---

## What Was Done

1. **Global & Interface Dual-Stack Addressing (`R1`–`R5`)**
   - Enabled IPv6 globally (`ipv6`) and per-interface (`ipv6 enable`) on all 5 AR routers, configuring matching IPv4 `/24` (`10.1.12.0/24`, `10.1.23.0/24`, `10.1.35.0/24`) and IPv6 `/64` (`2001:DB8:2345:12::/64`, `:23::/64`, `:35::/64`) prefixes plus `LoopBack0` `/32` addresses (`10.1.x.x/32`).
2. **Parallel Multi-Area OSPFv2 & OSPFv3 Configuration**
   - Configured explicit 32-bit Router-IDs (`10.1.x.x`) for both `ospf 1` and `ospfv3 1` on every router and activated both protocols directly on interfaces (`ospf enable 1 area ...` and `ospfv3 1 area ...`).
   - Built a 3-area hierarchy with **Area 0** on the shared `SW1` Broadcast Multi-Access segment (`R2`–`R3`–`R4`), **Area 1** (`R1`–`R2`) via ABR `R2`, and **Area 2** (`R3`–`R5`) via ABR `R3`.
3. **End-to-End Dual-Stack Verification**
   - Confirmed full OSPFv2 and OSPFv3 neighbor adjacencies across all 3 areas, ABR Type-3 inter-area route propagation between Area 1 and Area 2, and bidirectional IPv4 + IPv6 reachability (`R1` ↔ `R5`).

---

## Key Configurations

### ABR (`R2`; `R3` mirrors for Area 0 ↔ Area 2)
```vrp
ipv6
#
ospf 1 router-id 10.1.2.2
 area 0.0.0.0
 area 0.0.0.1
#
ospfv3 1
 router-id 10.1.2.2
#
interface LoopBack0
 ip address 10.1.2.2 255.255.255.255
#
interface GigabitEthernet0/0/0
 ipv6 enable
 ip address 10.1.23.2 255.255.255.0
 ipv6 address 2001:DB8:2345:23::2/64
 ospf enable 1 area 0.0.0.0
 ospfv3 1 area 0.0.0.0
#
interface GigabitEthernet0/0/1
 ipv6 enable
 ip address 10.1.12.2 255.255.255.0
 ipv6 address 2001:DB8:2345:12::2/64
 ospf enable 1 area 0.0.0.1
 ospfv3 1 area 0.0.0.1
```

### Internal Area Router (`R1`; `R4` & `R5` mirror for Areas 0 and 2)
```vrp
ipv6
#
ospf 1 router-id 10.1.1.1
 area 0.0.0.1
#
ospfv3 1
 router-id 10.1.1.1
#
interface LoopBack0
 ip address 10.1.1.1 255.255.255.255
 ospf enable 1 area 0.0.0.1
#
interface GigabitEthernet0/0/1
 ipv6 enable
 ip address 10.1.12.1 255.255.255.0
 ipv6 address 2001:DB8:2345:12::1/64
 ospf enable 1 area 0.0.0.1
 ospfv3 1 area 0.0.0.1
```

---

## Errors Encountered & Notes

- Clean build—no blocking configuration errors encountered.
- **Note on `LoopBack0` advertisement:** Only `R1`'s `LoopBack0` (`10.1.1.1/32`) has `ospf enable 1 area 0.0.0.1`; `R2`–`R5` `LoopBack0` interfaces serve purely as static Router-IDs (not advertised into OSPFv2 or OSPFv3).

---

## Verification & HCIE Exam Traps

```vrp
# Neighbor & DR/BDR checks:
display ospf peer brief                      # Verify OSPFv2 Full adjacencies & Area 0 DR/BDR
display ospfv3 peer                          # Verify OSPFv3 Full adjacencies (identified by 32-bit RID + Interface ID)

# LSDB & Routing tables:
display ospfv3 lsdb                          # Inspect Router (T1), Network (T2), Inter-Area-Prefix (T3), Link (T8), Intra-Area-Prefix (T9)
display ip routing-table protocol ospf       # Confirm IPv4 inter-area routes across Areas 1, 0, 2
display ipv6 routing-table protocol ospfv3   # Confirm IPv6 inter-area routes (next-hop is FE80:: link-local!)

# End-to-end dual-stack connectivity (from R1 to R5):
ping 10.1.35.5
ping ipv6 2001:DB8:2345:35::5
```

- **VRP 5 AR requires BOTH global `ipv6` and interface `ipv6 enable`:** Forgetting global `ipv6` blocks all IPv6 commands; forgetting interface `ipv6 enable` prevents link-local (`FE80::/10`) generation, so OSPFv3 cannot form adjacencies.
- **OSPFv3 requires an explicit 32-bit `router-id`:** Unlike OSPFv2 (which auto-elects from IPv4 interfaces), OSPFv3 on Huawei VRP will **not** start its process until a 32-bit `router-id` is manually configured under `ospfv3 <id>`.
- **OSPFv3 link-local next hops & LSA separation:** OSPFv3 Type 1/2 LSAs carry **topology only** (no IPv6 prefixes), while Type 8 (Link-LSA, link-local scope) supplies the `FE80::` next hop and Type 9 (Intra-Area-Prefix-LSA) carries area prefixes—meaning an IPv6 address change triggers a partial route calculation instead of a full SPF run.
- **No `network` command in OSPFv3:** OSPFv3 is always enabled per-interface (`ospfv3 <pid> area <area>`), and two neighbors can even form an OSPFv3 adjacency without matching global unicast IPv6 prefixes because Hello packets run strictly over link-local addresses (`FF02::5` / `FF02::6`).
