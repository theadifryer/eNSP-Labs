# EVPN L3VPN over MPLS — Type 5 IP Prefix Routing

- **Platform:** Huawei eNSP — **NE40E** routers (**VRP `V800R011C00SPC607B607`**) & **S5700** switches (VRP 5)
- **Domains:** OSPF Area 0 + MPLS LDP Underlay (BGP-Free Core), EVPN L3VPN (`evpn mpls routing-enable`), IBGP EVPN (`l2vpn-family evpn`), EVPN Type 5 IP Prefix Routes (`advertise l2vpn evpn`), EVPN-Scoped VPN Targets (`vpn-target ... evpn`)

## Topology

![EVPN L3VPN Topology](./diagram.png)

*Vector source: [topology.svg](./topology.svg)*

## Addressing & EVPN L3VPN Architecture

| Device | Model / Role | `LoopBack0` (RID / LSR-ID) | Interfaces & Subnets | VRF / EVPN / Routing Configuration | Config |
|---|---|---|---|---|---|
| **CE1** | `S5700` · Customer Site 1 | `Vlanif1`: `192.168.1.1/24` | `GE0/0/1` → `PE1` `Eth1/0/1` (default VLAN 1) | Static default route `0.0.0.0/0 → 192.168.1.254` | [ce1.cfg](./ce1.cfg) |
| **PE1** | `NE40E` · EVPN Edge (`AS 100`) | `10.0.1.1/32` | `Eth1/0/0`: `10.0.0.1/30` (OSPF/LDP)<br>`Eth1/0/1`: `192.168.1.254/24` (`vpna`) | `ip vpn-instance vpna` (`RD 100:1`, `RT 1:1` `evpn` both, `evpn mpls routing-enable`); IBGP EVPN to `10.0.3.3`; `import-route direct` + `advertise l2vpn evpn` | [pe1.cfg](./pe1.cfg) |
| **P1** | `NE40E` · BGP-Free MPLS Core | `10.0.2.2/32` | `Eth1/0/0`: `10.0.0.2/30` (OSPF/LDP)<br>`Eth1/0/1`: `10.0.0.6/30` (OSPF/LDP) | Pure OSPF Area 0 + MPLS LDP transit; **no BGP, no EVPN, no VRF**; performs PHP (`OutLabel = 3`) toward PEs | [p1.cfg](./p1.cfg) |
| **PE2** | `NE40E` · EVPN Edge (`AS 100`) | `10.0.3.3/32` | `Eth1/0/0`: `10.0.0.5/30` (OSPF/LDP)<br>`Eth1/0/1`: `192.168.2.254/24` (`vpna`) | `ip vpn-instance vpna` (`RD 200:1`, `RT 1:1` `evpn` both, `evpn mpls routing-enable`); IBGP EVPN to `10.0.1.1`; `import-route direct` + `advertise l2vpn evpn` | [pe2.cfg](./pe2.cfg) |
| **CE2** | `S5700` · Customer Site 2 | `Vlanif1`: `192.168.2.1/24` | `GE0/0/1` → `PE2` `Eth1/0/1` (default VLAN 1) | Static default route `0.0.0.0/0 → 192.168.2.254` | [ce2.cfg](./ce2.cfg) |

---

## What Was Done

1. **BGP-Free MPLS Underlay (`PE1` – `P1` – `PE2`)**
   - Disabled default DCN (`undo dcn`) on all three `NE40E` routers, configured `/32` `LoopBack0` interfaces (`10.0.1.1`, `10.0.2.2`, `10.0.3.3`), and enabled OSPF Process 1 Area 0 + MPLS LDP on `10.0.0.0/30` and `10.0.0.4/30` to establish `/32` LDP LSPs across `P1`.
2. **EVPN-Enabled L3 VPN Instance (`vpna`)**
   - Created standard L3 `ip vpn-instance vpna` on `PE1` (`RD 100:1`) and `PE2` (`RD 200:1`) with **EVPN-scoped RTs** (`vpn-target 1:1 export-extcommunity evpn` / `import-extcommunity evpn`) and enabled MPLS EVPN L3 forwarding via **`evpn mpls routing-enable`**.
   - Bound PE-to-CE interfaces (`PE1` `Eth1/0/1` `192.168.1.254/24`, `PE2` `Eth1/0/1` `192.168.2.254/24`) directly into `vpna`.
3. **IBGP EVPN Control Plane & Type 5 Advertisement**
   - Established a direct IBGP (`AS 100`) `l2vpn-family evpn` session between `PE1` (`10.0.1.1`) and `PE2` (`10.0.3.3`) over `LoopBack0` (leaving `P1` completely BGP-free).
   - Under `bgp 100` → `ipv4-family vpn-instance vpna`, imported connected customer subnets (`import-route direct`) and enabled **`advertise l2vpn evpn`** so both PEs originate **EVPN Type 5 (IP Prefix) routes** carrying `192.168.1.0/24` and `192.168.2.0/24` with EVPN MPLS labels.
4. **CE Default Gateway & End-to-End Verification**
   - Configured `Vlanif1` and static default routes on `CE1` (`192.168.1.1/24` → `.254`) and `CE2` (`192.168.2.1/24` → `.254`), verifying cross-subnet L3 reachability (`ping 192.168.2.1` from `CE1`) over the 2-label `[LDP | EVPN L3]` MPLS stack.

---

## Key Configurations

### EVPN L3VPN Edge PE (`PE1`; `PE2` mirrors with `10.0.3.3`, `RD 200:1`, `192.168.2.254/24`)
```vrp
ip vpn-instance vpna
 ipv4-family
  route-distinguisher 100:1
  vpn-target 1:1 export-extcommunity evpn
  vpn-target 1:1 import-extcommunity evpn
  evpn mpls routing-enable
#
mpls lsr-id 10.0.1.1
mpls
mpls ldp
#
interface Ethernet1/0/0
 undo shutdown
 ip address 10.0.0.1 255.255.255.252
 ospf enable 1 area 0.0.0.0
 mpls
 mpls ldp
 undo dcn
#
interface Ethernet1/0/1
 undo shutdown
 ip binding vpn-instance vpna
 ip address 192.168.1.254 255.255.255.0
 undo dcn
#
interface LoopBack0
 ip address 10.0.1.1 255.255.255.255
 ospf enable 1 area 0.0.0.0
#
bgp 100
 peer 10.0.3.3 as-number 100
 peer 10.0.3.3 connect-interface LoopBack0
 #
 ipv4-family vpn-instance vpna
  import-route direct
  advertise l2vpn evpn
 #
 l2vpn-family evpn
  undo policy vpn-target
  peer 10.0.3.3 enable
#
ospf 1 router-id 10.0.1.1
 area 0.0.0.0
```

### BGP-Free MPLS Core (`P1`)
```vrp
mpls lsr-id 10.0.2.2
mpls
mpls ldp
#
interface Ethernet1/0/0
 undo shutdown
 ip address 10.0.0.2 255.255.255.252
 ospf enable 1 area 0.0.0.0
 mpls
 mpls ldp
 undo dcn
#
interface Ethernet1/0/1
 undo shutdown
 ip address 10.0.0.6 255.255.255.252
 ospf enable 1 area 0.0.0.0
 mpls
 mpls ldp
 undo dcn
#
interface LoopBack0
 ip address 10.0.2.2 255.255.255.255
 ospf enable 1 area 0.0.0.0
#
ospf 1 router-id 10.0.2.2
 area 0.0.0.0
```

### Customer Edge Switch (`CE1`; `CE2` mirrors with `192.168.2.1/24` → `192.168.2.254`)
```vrp
interface Vlanif1
 ip address 192.168.1.1 255.255.255.0
#
ip route-static 0.0.0.0 0.0.0.0 192.168.1.254
```

---

## Errors Encountered & Fixes

1. **eNSP `NE40E` infinite `####` boot loop when bulk-starting VMs:**
   - **Symptom:** Starting all three `NE40E` VRP 8 VirtualBox VMs (`PE1`, `P1`, `PE2`) simultaneously caused consoles to hang indefinitely at `####` (same simulator issue encountered in [L2-evpn](../L2-evpn/README.md)).
   - **Fix:** Start `NE40E` VMs sequentially (1–2 at a time) and wait for each device to reach the CLI prompt before starting the next.

---

## Verification & HCIE Exam Traps

```vrp
display mpls ldp session                             # Confirm Operational LDP sessions: PE1 <-> P1 <-> PE2
display mpls lsp                                     # Verify /32 LDP LSPs for 10.0.1.1 and 10.0.3.3 (PHP OutLabel 3 on P1)
display bgp evpn peer                                # On PE1/PE2: confirm IBGP EVPN session Established
display bgp evpn all routing-table prefix-route      # Confirm EVPN Type 5 IP Prefix routes (192.168.1.0/24 & 192.168.2.0/24)
display ip routing-table vpn-instance vpna           # Confirm remote subnet installed in VRF vpna via IBGP
display ip routing-table vpn-instance vpna verbose   # Verify TunnelID recurses to LDP LSP + EVPN L3 label
ping 192.168.2.1                                     # On CE1: verify L3 EVPN reachability to CE2
```

- **The `evpn` keyword on `vpn-target` is mandatory for EVPN L3VPN:** Writing `vpn-target 1:1 both` without the trailing **`evpn`** only configures VPNv4 RTs—Type 5 routes will sit in `l2vpn-family evpn` and **never import into `ip vpn-instance vpna`**.
- **Three-piece activation checklist on VRP 8 (`NE40E`):** Every EVPN L3VPN over MPLS PE requires all three commands:
  1. `vpn-target <rt> export-extcommunity evpn` & `import-extcommunity evpn` (under `ip vpn-instance` `ipv4-family`)
  2. `evpn mpls routing-enable` (under `ip vpn-instance` `ipv4-family`)
  3. `advertise l2vpn evpn` (under `bgp` → `ipv4-family vpn-instance`)
  Missing any one causes a silent control-plane or data-plane blackhole.
- **L2-EVPN vs. L3-EVPN quick contrast:** [L2-evpn](../L2-evpn/README.md) uses `evpn vpn-instance ... bd-mode` + `bridge-domain` + L2 sub-interfaces (same subnet `192.168.1.0/24` stretched across PEs via Types 1–4); `L3-evpn` uses standard `ip vpn-instance` + L3 interfaces (distinct subnets `192.168.1.0/24` ↔ `192.168.2.0/24` routed via Type 5) over the exact same `l2vpn-family evpn` control plane.
- **VRP 8 two-stage `commit` & BGP hygiene:** Remember `commit` on `NE40E` after configuration edits. Note also that `undo policy vpn-target` under `l2vpn-family evpn` is only required on Route Reflectors or Option B ASBRs (harmless on PEs here), and `ipv4-family unicast` peering is unneeded for EVPN-only PEs.
