# INC-001 – VLAN Connectivity Failure

## 1. Incident Summary

- **Incident ID:** INC-001
- **Category:** VLAN Connectivity
- **Affected Device:** PC0
- **Access Switch:** HT-SW-ACC01
- **Affected Interface:** FastEthernet0/2
- **Original VLAN:** VLAN 10 – IT
- **Temporary VLAN:** VLAN 20 – ADMIN
- **Status:** Resolved

## 2. Incident Description

A controlled connectivity incident was simulated by assigning the access port connected to PC0 to an incorrect VLAN.

The workstation was originally connected to VLAN 10 but was temporarily reassigned to VLAN 20.

This change simulated an access-port configuration error.

## 3. Initial State

PC0 initially had the following network configuration:

| Parameter | Value |
|---|---|
| IPv4 Address | 192.168.10.13 |
| Subnet Mask | 255.255.255.224 |
| Default Gateway | 192.168.10.1 |
| DNS Server | 192.168.40.10 |
| Access Switch Port | Fa0/2 |
| VLAN | 10 |

The switch learned the workstation MAC address dynamically:

- MAC Address: `000B.BE49.12A4`
- VLAN: 10
- Port: Fa0/2

Initial connectivity to the VLAN 10 gateway was successful.

## 4. Incident Simulation

The access port was intentionally reassigned to VLAN 20.

```cisco
configure terminal
interface FastEthernet0/2
 switchport access vlan 20
end
```

PC0 renewed its DHCP lease and received the following configuration:

| Parameter | Value |
|---|---|
| IPv4 Address | 192.168.20.12 |
| Subnet Mask | 255.255.255.224 |
| Default Gateway | 192.168.20.1 |
| DNS Server | 192.168.40.10 |

## 5. Troubleshooting and Findings

Connectivity tests produced the following results:

| Destination | Result |
|---|---|
| 192.168.20.1 | Successful |
| 192.168.10.1 | Unsuccessful |
| 203.0.113.1 | Successful |

The gateway returned `Destination host unreachable` when PC0 attempted to reach the VLAN 10 gateway.

The successful connection to the simulated ISP confirmed that DHCP, inter-VLAN routing, and NAT/PAT were operational for the temporary VLAN 20 assignment.

The access-port VLAN assignment was identified as the root cause of the incident.

## 6. Root Cause

FastEthernet0/2 was assigned to VLAN 20 instead of its intended VLAN 10.

This caused PC0 to receive an IP address from the ADMIN subnet and become subject to VLAN 20 access-control policies.

## 7. Corrective Actions

The original VLAN assignment was restored:

```cisco
configure terminal
interface FastEthernet0/2
 switchport access vlan 10
end
```

The switch configuration was saved:

```cisco
copy running-config startup-config
```

The save operation returned `[OK]`.

## 8. Recovery Validation

PC0 successfully renewed its DHCP configuration.

| Parameter | Recovered Value |
|---|---|
| IPv4 Address | 192.168.10.12 |
| Subnet Mask | 255.255.255.224 |
| Default Gateway | 192.168.10.1 |
| DNS Server | 192.168.40.10 |

Gateway connectivity was restored.

```text
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

## 9. Lessons Learned

- Access-port VLAN assignments directly affect workstation network membership.
- DHCP renewal is necessary when a workstation moves between IP subnets.
- Successful physical connectivity does not guarantee correct network segmentation.
- ACL policies differ between VLANs and can affect communication.
- Troubleshooting should validate Layer 1, Layer 2, Layer 3, DHCP, and access-control policies.
- Configuration changes must be verified and saved after service recovery.

## 10. Final Assessment

The incident was successfully resolved by restoring the original VLAN assignment on HT-SW-ACC01 FastEthernet0/2.

DHCP service and gateway connectivity were verified after the correction.

**INC-001 – Resolved.**