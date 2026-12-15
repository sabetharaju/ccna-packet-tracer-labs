# VLAN & Access Port Configuration Lab

## Objective

Create VLANs on a Cisco switch and assign access ports to them, demonstrating logical traffic segmentation on a single physical switch.

## Topology

![VLAN lab topology](./screenshots/topology.png)

A single switch (Switch0) connects five PCs split across two departments, plus two links to Router0 (which connects out to a WAN cloud):

- **Engineering (VLAN 10)**: ENG PC1, ENG PC2, ENG PC3
- **Sales (VLAN 20)**: SALES PC1, SALES PC2

## Key Concepts Demonstrated

- VLANs as broadcast domain segmentation at Layer 2
- Access port configuration (no trunk is used in this lab)
- Devices on different VLANs need a Layer 3 device (a router or a Layer 3 switch) to communicate

## Actual Configuration (from `show running-config`)

```
interface FastEthernet0/1
 switchport access vlan 10
 switchport mode access
interface FastEthernet0/2
 switchport access vlan 20
 switchport mode access
interface FastEthernet0/3
 switchport access vlan 10
 switchport mode access
interface FastEthernet0/4
 switchport access vlan 10
 switchport mode access
interface FastEthernet0/5
 switchport access vlan 10
 switchport mode access
interface FastEthernet0/6
 switchport access vlan 20
 switchport mode access
interface FastEthernet0/7
 switchport access vlan 20
 switchport mode access
```

- **VLAN 10 ("Eng")** — ports Fa0/1, Fa0/3, Fa0/4, Fa0/5
- **VLAN 20 ("sales")** — ports Fa0/2, Fa0/6, Fa0/7

## Verification

```
Switch#show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/8, Fa0/9, Fa0/10, Fa0/11
                                                 Fa0/12, Fa0/13, Fa0/14, Fa0/15
                                                 Fa0/16, Fa0/17, Fa0/18, Fa0/19
                                                 Fa0/20, Fa0/21, Fa0/22, Fa0/23
                                                 Fa0/24, Gig0/1, Gig0/2
10   Eng                              active    Fa0/1, Fa0/3, Fa0/4, Fa0/5
20   sales                            active    Fa0/2, Fa0/6, Fa0/7
```

![show vlan brief output on Switch0](./screenshots/vlan-brief-output.png)

## What This Demonstrates

This lab shows how one physical switch can be divided into separate broadcast domains. Unused ports stay in the default VLAN 1, while the Engineering and Sales devices are placed in VLAN 10 and VLAN 20. Traffic between VLAN 10 and VLAN 20 has to go through a Layer 3 device such as Router0.
