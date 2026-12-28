# Day 19 – Dynamic Trunking Protocol (DTP) and VLAN Trunking Protocol (VTP)

## Overview

This lab demonstrates how Cisco switches negotiate trunk links using DTP and distribute VLAN information using VTP.

## Learning Objectives

- Understand DTP and its switchport modes.
- Identify how DTP negotiates trunk links.
- Understand VTP Server, Client, and Transparent modes.
- Configure and verify VTP synchronization.
- Observe how VLAN changes behave across different VTP modes.

## Part 1 – Dynamic Trunking Protocol (DTP)

### Topology

- SW1 – Cisco 2960
- SW2 – Cisco 2960
- Connection: SW1 GigabitEthernet0/1 ↔ SW2 GigabitEthernet0/1

### DTP Modes

| Mode | Description |
|---|---|
| Access | Forces the port into access mode. |
| Trunk | Forces the port into trunk mode. |
| Dynamic Auto | Passively waits for the neighboring switch to initiate trunk negotiation. |
| Dynamic Desirable | Actively attempts to negotiate a trunk. |
| Nonegotiate | Disables DTP negotiation. |

### DTP Negotiation Results

| SW1 | SW2 | Result |
|---|---|---|
| Auto | Auto | Access |
| Auto | Desirable | Trunk |
| Desirable | Desirable | Trunk |
| Trunk | Auto | Trunk |

### Verification

Command:

```cisco
show interfaces gigabitEthernet 0/1 switchport
```

Results:
- Auto + Auto resulted in static access mode.
- Desirable + Desirable resulted in operational trunk mode.

## Part 2 – VLAN Trunking Protocol (VTP)

### Topology

Three Cisco 2960 switches:

- SW1 – VTP Server
- SW2 – VTP Client
- SW3 – VTP Transparent

Connections:
- SW1 GigabitEthernet0/1 ↔ SW2 GigabitEthernet0/1
- SW2 GigabitEthernet0/2 ↔ SW3 GigabitEthernet0/1

All inter-switch links were configured and verified as trunks.

### VTP Configuration

**SW1 – Server**

```cisco
enable
configure terminal
vtp domain FIXPOINT
vtp mode server
end
```

**SW2 – Client**

```cisco
enable
configure terminal
vtp domain FIXPOINT
vtp mode client
end
```

**SW3 – Transparent**

```cisco
enable
configure terminal
vtp domain FIXPOINT
vtp mode transparent
end
```

### VTP VLAN Synchronization Test

On SW1, created VLAN 10:

```cisco
configure terminal
vlan 10
name HR
end
```

SW2 automatically received VLAN 10 through VTP synchronization.

On SW3, created VLAN 20 locally:

```cisco
configure terminal
vlan 20
name FINANCE
end
```

### Verification Results

| Switch | VTP Mode | VLAN 10 – HR | VLAN 20 – FINANCE |
|---|---|---|---|
| SW1 | Server | Present | Absent |
| SW2 | Client | Present (learned) | Absent |
| SW3 | Transparent | Absent | Present (local) |

Verification command:

```cisco
show vlan brief
```

### Key Observations

- VTP Server advertises VLAN database changes.
- VTP Client automatically learns VLAN information from the server.
- VTP Transparent maintains its own local VLAN database.
- VLAN 20 created on SW3 was not synchronized to SW1 or SW2.
- DTP and VTP serve different purposes: DTP negotiates trunk links, while VTP distributes VLAN information.

## Important Security Consideration

Before connecting a switch to an existing VTP network, verify its VTP domain, mode, version, and configuration revision number. An unexpected higher revision number can cause VLAN database synchronization problems.

## Skills Practiced

- Cisco switch configuration
- DTP negotiation
- Trunk verification
- VTP domain configuration
- VTP Server, Client, and Transparent modes
- VLAN database synchronization
- Network troubleshooting and verification

## Lab Status

**Completed and verified successfully.**
