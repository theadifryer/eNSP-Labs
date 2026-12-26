# Dual-Stack EBGP (IPv4 Unicast + BGP4+ IPv6 Unicast)

- **Platform:** Huawei eNSP — **2 × AR** routers (**VRP `V200R003C00`**)
- **Domains:** Inter-AS Dual-Stack EBGP (`AS 65001` ↔ `AS 65002`), Native IPv4 (`ipv4-family unicast`) & IPv6 (`ipv6-family unicast` / BGP4+, RFC 4760 & RFC 2545) Peering, `MP_REACH_NLRI` (`AFI=2, SAFI=1`), Dual Global + Link-Local IPv6 Next-Hop Encoding

## Topology

![Dual-Stack BGP Topology](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & EBGP Architecture

| Device | AS / Router-ID | `LoopBack0` (Advertised) | `GE0/0/0` (Inter-AS Link) | EBGP Peers | Config |
|---|---|---|---|---|---|
| **R1** | `AS 65001` · RID `10.1.1.1` | `10.1.1.1/32`<br>`2001:DB8:2345:1::1/128` | `10.1.12.1/24`<br>`2001:DB8:2345:12::1/64` | IPv4: `10.1.12.2` (`AS 65002`)<br>IPv6: `2001:DB8:2345:12::2` (`AS 65002`) | [r1.cfg](./r1.cfg) |
| **R2** | `AS 65002` · RID `10.2.2.2` | `10.2.2.2/32`<br>`2001:DB8:2345:2::2/128` | `10.1.12.2/24`<br>`2001:DB8:2345:12::2/64` | IPv4: `10.1.12.1` (`AS 65001`)<br>IPv6: `2001:DB8:2345:12::1` (`AS 65001`) | [r2.cfg](./r2.cfg) |

---

## What Was Done

1. **Dual-Stack Interface & Loopback Setup (`R1` & `R2`)**
   - Enabled IPv6 globally (`ipv6`) and per-interface (`ipv6 enable`) on both `GE0/0/0` and `LoopBack0`, configuring matching IPv4 `/24` + `/32` and IPv6 `/64` + `/128` addresses.
2. **Parallel Native IPv4 & IPv6 EBGP Sessions (`AS 65001` ↔ `AS 65002`)**
   - Configured independent IPv4 (`10.1.12.1` ↔ `10.1.12.2`) and IPv6 (`2001:DB8:2345:12::1` ↔ `::2`) EBGP peers under `bgp 65001` / `bgp 65002` with explicit 32-bit Router-IDs (`10.1.1.1`, `10.2.2.2`).
   - Activated the IPv6 peer explicitly inside `ipv6-family unicast` (`peer <ipv6> enable`) and advertised both IPv4 `/32` and IPv6 `/128` `LoopBack0` prefixes via `network`.
3. **Dual-Stack Reachability Verification**
   - Confirmed both IPv4 and BGP4+ IPv6 EBGP sessions `Established`, verified LoopBack0 route exchange across both address families, and validated sourced pings (`10.1.1.1` ↔ `10.2.2.2` and `2001:DB8:2345:1::1` ↔ `2001:DB8:2345:2::2`).

---

## Key Configurations

### `R1` (`AS 65001`; `R2` mirrors in `AS 65002` with `10.2.2.2` & `2001:DB8:2345:2::2/128`)
```vrp
ipv6
#
interface GigabitEthernet0/0/0
 ipv6 enable
 ip address 10.1.12.1 255.255.255.0
 ipv6 address 2001:DB8:2345:12::1/64
#
interface LoopBack0
 ipv6 enable
 ip address 10.1.1.1 255.255.255.255
 ipv6 address 2001:DB8:2345:1::1/128
#
bgp 65001
 router-id 10.1.1.1
 peer 10.1.12.2 as-number 65002
 peer 10.1.12.2 connect-interface GigabitEthernet0/0/0
 peer 2001:DB8:2345:12::2 as-number 65002
 #
 ipv4-family unicast
  undo synchronization
  network 10.1.1.1 255.255.255.255
  peer 10.1.12.2 enable
 #
 ipv6-family unicast
  undo synchronization
  network 2001:DB8:2345:1::1 128
  peer 2001:DB8:2345:12::2 enable
```

---

## Errors Encountered & Notes

- Clean build—no configuration errors encountered.
- **Minor hygiene note:** `peer 10.1.12.2 connect-interface GigabitEthernet0/0/0` on `R1` is optional for directly connected peering (VRP already sources from the outgoing interface) and completely harmless.

---

## Verification & HCIE Exam Traps

```vrp
# Peer & RIB verification:
display bgp peer                                       # IPv4 EBGP session Established
display bgp ipv6 peer                                  # IPv6 BGP4+ EBGP session Established
display bgp routing-table                              # Confirm 10.2.2.2/32 learned with NH 10.1.12.2
display bgp ipv6 routing-table                         # Confirm 2001:DB8:2345:2::2/128 learned with NH 2001:DB8:2345:12::2
display bgp ipv6 routing-table 2001:DB8:2345:2::2 128  # Inspect MP_REACH_NLRI & Global + Link-Local NextHop

# Sourced end-to-end tests (on R1):
ping -a 10.1.1.1 10.2.2.2
ping ipv6 -a 2001:DB8:2345:1::1 2001:DB8:2345:2::2
```

- **`ipv6-family unicast` does NOT auto-enable peers on Huawei VRP:** Defining `peer 2001:DB8:2345:12::2 as-number 65002` in the global BGP view alone will **not** bring up a BGP4+ session—you must explicitly configure `peer <ipv6> enable` inside `ipv6-family unicast`.
- **32-bit `router-id` is mandatory even in IPv6-only BGP4+:** BGP OPEN messages always carry a 4-byte BGP Identifier. On an IPv6-only router with no IPv4 interfaces, BGP4+ will refuse to form sessions until `router-id <x.x.x.x>` is manually configured.
- **Native IPv6 peering vs. IPv6-over-IPv4 transport:** Using native IPv6 peering (`2001:DB8:2345:12::1` ↔ `::2`) automatically populates valid IPv6 global + link-local next hops in `MP_REACH_NLRI`. If instead you activate an IPv4 peer inside `ipv6-family unicast`, the IPv6 next hop becomes an IPv4-mapped address (`::FFFF:10.1.12.1`) and routes remain invalid unless you manually rewrite the next hop with a `route-policy` (`apply ipv6-next-hop`).
- **Link-local peering caveat:** If peering directly via `FE80::` link-local addresses instead of global unicast, you must specify `peer FE80::... connect-interface GigabitEthernet0/0/0` so VRP knows which link scope to bind to.
