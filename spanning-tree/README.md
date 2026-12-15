# Spanning Tree Protocol (STP) Lab

## Objective

Configure and verify Spanning Tree Protocol on a redundant switched topology, including manually influencing root bridge election.

## Topology

![STP lab topology](./screenshots/topology.png)

A layered topology with two routers (R1, R2) connected to two distribution-layer switches (CD1, CD2), which are cross-connected (each distribution switch links to both access switches) down to two access-layer switches (Acc3, Acc4). CD1 and CD2 are also linked directly to each other. Acc3 connects to Eng1 and Sales1; Acc4 connects to Eng2 and Sales2. The cross-links between the distribution and access switches create the redundant (looped) paths that STP must block.

## Key Concepts Demonstrated

- Root bridge election based on lowest Bridge ID (priority + MAC address)
- Port roles (Root, Designated, Alternate) and port states (Blocking, Listening, Learning, Forwarding)
- **Per-VLAN load balancing** — different switches act as root bridge for different VLANs, spreading traffic across both distribution switches instead of funneling everything through one
- **Root Guard** — if a port with Root Guard receives a superior BPDU, it is put into a root-inconsistent (blocked) state, so the intended root bridge keeps its role
- Why manually setting bridge priority on the intended root switch is a best practice rather than relying on default election

## Actual Configuration (from CD2's `show running-config | section spanning-tree`)

```
spanning-tree mode pvst
spanning-tree extend system-id
spanning-tree vlan 11 priority 24576
spanning-tree vlan 10 priority 28672
 spanning-tree guard root
 spanning-tree guard root
```

The two `spanning-tree guard root` lines are interface-level commands. The `section` filter prints them without their interface names.

- **VLAN 11 (SALES)** — CD2 set to priority `24576`, making it root bridge for this VLAN
- **VLAN 10** — CD2 set to priority `28672`, making it the backup root for this VLAN. CD1 is the primary root for VLAN 10 with priority `24576` (CD2's output shows the VLAN 10 Root ID priority as `24586` = 24576 + VLAN 10)
- **VLAN 1** — left at default priority, so root bridge is decided by lowest MAC address (CD1 won this tiebreaker)
- `spanning-tree guard root` is applied on two of CD2's interfaces. Root Guard belongs on ports facing the access switches, where a root bridge should never appear, and prevents a rogue or incorrectly configured switch from taking over as root

This is a **per-VLAN root bridge load-balancing design**: CD2 handles root duties for VLAN 11 (SALES) while CD1 handles VLAN 1 and VLAN 10, spreading the distribution load across both switches instead of concentrating it on one.

## Verification

```
CD2#show spanning-tree summary
Switch is in pvst mode
Root bridge for: SALES
...
Name                   Blocking Listening Learning Forwarding STP Active
---------------------- -------- --------- -------- ---------- ----------
VLAN0001                     0         0        0          2          2
VLAN0010                     0         0        0          4          4
VLAN0011                     0         0        0          4          4
```

![show spanning-tree summary on CD2](./screenshots/stp-summary-output.png)

```
CD2#show spanning-tree
VLAN0011
  Spanning tree enabled protocol ieee
  Root ID    Priority    24587
             Address     0060.3EE1.4C2A
             This bridge is the root
```

![show spanning-tree on CD2: root bridge for VLAN 11](./screenshots/stp-vlan11-root-output.png)

The Root ID priority `24587` is the configured priority `24576` plus the VLAN number `11`. With the extended system ID enabled, Cisco switches add the VLAN ID to the bridge priority.

### Observed Detail: PVID Inconsistency Flag

In CD2's per-VLAN output for VLAN 1, interface `Fa0/2` showed `BKN*19 ... *PVID_Inc`. This means the two ends of that trunk link use different native VLANs, so STP put the port into a broken (blocked) state for VLAN 1. The fix is to set the same native VLAN on both ends of the trunk (`switchport trunk native vlan`). This output was captured while STP was still converging (Gi0/2 was in the Listening state), so its VLAN 1 port count differs from the summary output above.

## What This Demonstrates

This lab shows how STP prevents Layer 2 loops in a redundant topology by electing a root bridge per VLAN and blocking redundant paths. It goes a step further than a single-root design by splitting root bridge responsibility between CD1 and CD2 per VLAN, which balances traffic across the distribution layer. Root Guard was also configured to protect this design if another switch with a lower priority value were introduced.
