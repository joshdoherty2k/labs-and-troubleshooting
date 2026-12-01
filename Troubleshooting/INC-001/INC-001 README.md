# Enterprise Network Troubleshooting Lab

## Incident INC-001

### Incident Overview

- Environment: Simulated enterprise network
- Platform: Cisco Modeling Labs (CML)
- Incident type: Network connectivity failure
- Total faults identified: 3
- Resolution time: Approximately 15 minutes
- Status: Resolved

### Objective

Investigate, identify and resolve unknown network configuration faults following a simulated maintenance window.

The faults were introduced externally without prior knowledge of their location or cause, simulating a real-world network troubleshooting scenario.

### Technologies

- VLANs
- 802.1Q trunking
- Router-on-a-stick
- DHCP
- OSPF
- IPv4 routing

### Network Addressing

| Department | VLAN | Subnet | Default Gateway |
|---|---|---|---|
| ADMIN | 10 | 192.168.10.0/24 | 192.168.10.1 |
| SALES | 20 | 192.168.20.0/24 | 192.168.20.1 |
| IT | 30 | 192.168.30.0/24 | 192.168.30.1 |

## Fault 1 — VLAN Trunking

### Symptoms

- IT department unable to establish network connectivity.
- PC3 unable to obtain an IP address through DHCP.

### Diagnostic Commands

- `show interfaces trunk`
- `show vlan brief`

### Root Cause

VLAN 30 was missing from the allowed VLAN list on the SW2 trunk interface connecting SW2 to SW1.

This prevented VLAN 30 traffic from traversing the trunk and reaching R1.

### Incorrect Configuration

    interface GigabitEthernet0/0
     switchport trunk allowed vlan 10,20

### Corrective Configuration

    interface GigabitEthernet0/0
     switchport trunk allowed vlan 10,20,30

### Resolution

- Restored VLAN 30 connectivity across the trunk.
- Restored communication between PC3 and R1.
- Enabled PC3 to obtain an IP address through DHCP.

## Fault 2 — DHCP

### Symptoms

- SALES department unable to communicate with other networks.
- Incorrect default gateway assigned through DHCP.

### Diagnostic Commands

- `show ip dhcp binding`
- `show ip interface brief`

### Root Cause

The SALES DHCP pool on R1 was configured with an incorrect default gateway of 192.168.20.254 instead of 192.168.20.1.

This prevented devices within VLAN 20 from forwarding traffic to destinations outside their local subnet.

### Incorrect Configuration

    ip dhcp pool SALES
     default-router 192.168.20.254

### Corrective Configuration

    ip dhcp pool SALES
     default-router 192.168.20.1

### Resolution

- Corrected the default gateway within the SALES DHCP pool.
- Verified DHCP address allocation.
- Restored connectivity between VLAN 20 and other networks.

## Fault 3 — OSPF

### Symptoms

- OSPF connectivity between R1 and R2 was not operational.
- Remote network routes were missing from routing tables.
- Remote router loopback connectivity was unavailable.

### Diagnostic Commands

- `show ip route`
- `show ip interface brief`

### Root Cause

The transit interface GigabitEthernet0/0 on R2 was operating as a passive OSPF interface due to the `passive-interface default` configuration.

This prevented the exchange of OSPF hello packets and the formation of an OSPF neighbour adjacency between R1 and R2.

### Incorrect Configuration

    router ospf 1
     passive-interface default

### Corrective Configuration

    router ospf 1
     no passive-interface GigabitEthernet0/0

### Resolution

- Enabled OSPF communication across the transit interface.
- Restored OSPF routing between R1 and R2.
- Restored connectivity to remote networks.

## Incident Outcome

- All three intentional configuration faults identified and resolved.
- VLAN trunking restored.
- DHCP address allocation and default gateway configuration corrected.
- OSPF routing restored.
- Network connectivity restored.
- Corrected device configurations saved and exported.
- Post-incident configuration audit completed.
- Total resolution time: Approximately 15 minutes.

## Lessons Learned

- Importance of verifying Layer 2 connectivity before investigating higher-layer protocols.
- Incorrect trunk configurations can impact multiple network services, including DHCP.
- Successful DHCP address allocation does not necessarily indicate correct IP configuration.
- Passive OSPF interfaces prevent neighbour adjacency formation.
- Routing tables can be used to identify missing network routes.
- Structured troubleshooting reduces unnecessary configuration changes and incident resolution time.
- Capturing diagnostic output before implementing corrective changes improves incident documentation.

## Future Improvements

- Capture before-and-after diagnostic output.
- Use `show ip ospf neighbor` to directly verify OSPF adjacency formation.
- Use `show ip dhcp pool` to verify DHCP pool configuration.
- Document corrective configuration changes during incident resolution.
- Perform comprehensive end-to-end connectivity testing before closing an incident.




