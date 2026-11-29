# NET-001 — Dynamic routing and failover

**Date:** 2026-11-28  
**Environment:** Cisco Packet Tracer 9.0.1 on a Fedora 45 KDE workstation, using Ubuntu 24.04 in rootless Distrobox/Podman.  
**Status:** LAB COMPLETE / PASS_BOUNDED — 47 exercise tasks discussed, key scenarios validated through operator-supplied CLI results.  
**Scope:** CCNP-level training in a simulated network, not production work or certification.

## Objectives

Practice routing protocol configuration and troubleshooting, compare RIP, OSPF and EIGRP route selection, introduce a controlled link failure, verify static fallback and convergence, advertise host-length loopback routes, and examine the effects of EIGRP passive interfaces.

## Validation results

| Scenario | Observed outcome | Assessment |
| --- | --- | --- |
| RIP | RIPv1 broadcast and RIPv2 multicast discussed and observed; RIP alternate route checked after link failure | Bounded |
| OSPF | Area 0; alternate neighbor and routes via the remaining link after fault injection | PASS |
| EIGRP | AS 100, two neighbors initially, empty reliable-transport queues; successor and qualifying feasible successor examined | PASS |
| Static fallback | Endpoint path changed from four transit routers to three after link shutdown; 4/4 ICMP replies after convergence, TTL 124 to 125 | PASS for tested endpoint pair |
| Loopback advertisement | One connected and four learned /32 routes at the observation router; remote loopback ping 4/4 | PASS |
| Passive interface | Adjacency removed without shutting down the interface; alternate EIGRP routes installed; passive loopback remained advertised | PASS |
| Final reachability | Remote loopback 4/4 ICMP replies, 0% loss, TTL 251 versus 254 before passive-interface change; traceroute confirmed longer path | PASS |

All network results refer to the simulated lab. No production routing changes were made.

## Diagnostic approach

The operator inspected the routing information base, EIGRP topology table and neighbor table using standard IOS diagnostic commands such as `show ip route`, `show ip route eigrp`, `show ip eigrp topology`, `show ip eigrp neighbors`, `show ip protocols` and `show ip interface brief`. End-to-end checks used ping and traceroute. Fault injection was limited to the simulated router interfaces and routing processes.

A useful troubleshooting case occurred when a network declaration existed under EIGRP but no corresponding local loopback interface was configured. The gateway returned Destination host unreachable. Interface and protocol inspection isolated the missing prerequisite; creating and advertising the five /32 interfaces restored reachability.

## Routing lessons

- Administrative distance compares candidate routes for the same prefix; longest prefix match determines forwarding among installed prefixes. In this lab a less-specific static aggregate remained installed alongside more-specific EIGRP routes and provided fallback when the latter disappeared. This is not a conventional same-prefix floating static route; aggregates can introduce loops for unreachable destinations.
- EIGRP feasible successors require a reported distance below the current feasible distance. One observed alternative had RD 281600 and FD 289280, satisfying the condition.
- A passive EIGRP interface does not establish or maintain neighbor relationships, but remains available for IP forwarding and its matched connected prefix can still be advertised through active EIGRP interfaces.
- Ping and traceroute verify specific reachability and path outcomes, not convergence duration or network-wide resilience.

## Evidence and limitations

Evidence consists of operator-supplied simulated IOS output and endpoint checks during the session on 2026-11-28. The operator confirmed saving the completed project; file hash, startup-config persistence and reopening were not independently verified.

The initial complete RIP ECMP output was not retained, all-subnet reachability during failure was not exhaustively tested, and no convergence time or packet-loss measurement during the transition was captured. Simulated RTT must not be treated as hardware performance. Packet Tracer did not support the attempted terminal pagination command on the selected device model; shorter diagnostics were used instead.

This independently written report contains no original course PDF, answer key, topology file, course screenshot, or full course configuration. No real network was used for fault injection. The Fedora 45 KDE clean-room restore gate remains HOLD; this exercise does not validate it.

## Next exercise

NET-002 — VLAN and inter-VLAN troubleshooting, planned in GNS3 with legally available images and packet capture. GNS3 execution is not claimed here.

**CV-safe wording:** Completed a simulated multi-router networking lab covering RIP, OSPF, EIGRP, static route fallback, loopback advertisement and passive interfaces; diagnosed routing issues and validated selected failure/recovery paths using IOS show commands, ICMP and traceroute.
