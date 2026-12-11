# Stage 07 – Routing and NAT Implementation

## 1. Overview

This stage implements static routing, default routing, WAN connectivity, and Network Address Translation with Port Address Translation (NAT/PAT).

The objective is to provide connectivity between the internal enterprise VLANs and a simulated ISP network through a dedicated edge router.

The implementation uses:
- Cisco Catalyst 3560 multilayer switch.
- Cisco 2911 edge router.
- Cisco 2911 simulated ISP router.
- Static routes for internal and external network reachability.
- NAT Overload (PAT) for authorized user VLANs.

## 2. Network Topology

The network path is:

Internal Clients → HT-SW-CORE01 → HT-RTR-WAN01 → HT-ISP01

### Network devices

| Device | Role | Interface |
|---|---|---|
| HT-SW-CORE01 | Core multilayer switch | GigabitEthernet0/1 |
| HT-RTR-WAN01 | Edge router | GigabitEthernet0/1, GigabitEthernet0/2 |
| HT-ISP01 | Simulated ISP router | GigabitEthernet0/0 |

## 3. IP Addressing

### Transit network: Core to Edge Router

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| HT-SW-CORE01 | Gi0/1 | 192.168.254.1 | 255.255.255.252 |
| HT-RTR-WAN01 | Gi0/1 | 192.168.254.2 | 255.255.255.252 |

### WAN network: Edge Router to ISP

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| HT-RTR-WAN01 | Gi0/2 | 203.0.113.2 | 255.255.255.252 |
| HT-ISP01 | Gi0/0 | 203.0.113.1 | 255.255.255.252 |

### Internal VLAN networks

| VLAN | Name | Network | Default Gateway |
|---|---|---|---|
| 10 | IT | 192.168.10.0/27 | 192.168.10.1 |
| 20 | ADMIN | 192.168.20.0/27 | 192.168.20.1 |
| 30 | OPERATIONS | 192.168.30.0/26 | 192.168.30.1 |
| 40 | SERVERS | 192.168.40.0/28 | 192.168.40.1 |
| 99 | MANAGEMENT | 192.168.99.0/27 | 192.168.99.1 |

## 4. Static Routing Configuration

### HT-SW-CORE01

A default route was configured to forward traffic toward the edge router.

```cisco
ip route 0.0.0.0 0.0.0.0 192.168.254.2
```

### HT-RTR-WAN01

Static routes were configured to reach all internal VLAN networks through the multilayer switch.

```cisco
ip route 192.168.10.0 255.255.255.224 192.168.254.1
ip route 192.168.20.0 255.255.255.224 192.168.254.1
ip route 192.168.30.0 255.255.255.192 192.168.254.1
ip route 192.168.40.0 255.255.255.240 192.168.254.1
ip route 192.168.99.0 255.255.255.224 192.168.254.1
```

A default route was configured toward the simulated ISP.

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

### HT-ISP01

A summary route was configured to provide return routing toward the internal enterprise networks.

```cisco
ip route 192.168.0.0 255.255.0.0 203.0.113.2
```

## 5. NAT/PAT Configuration

Port Address Translation (PAT), also known as NAT Overload, allows multiple internal devices to share a single external IP address.

The edge router uses its WAN interface address, 203.0.113.2, for translations.

### NAT interface roles

```cisco
interface GigabitEthernet0/1
 description LINK_TO_HT-SW-CORE01
 ip nat inside

interface GigabitEthernet0/2
 description LINK_TO_HT-ISP01
 ip nat outside
```

### Standard ACL 20

ACL 20 identifies the internal user networks authorized to use PAT.

```cisco
access-list 20 permit 192.168.10.0 0.0.0.31
access-list 20 permit 192.168.20.0 0.0.0.31
access-list 20 permit 192.168.30.0 0.0.0.63
```

VLAN 40 (SERVERS) and VLAN 99 (MANAGEMENT) are not included in this NAT policy.

### NAT Overload

```cisco
ip nat inside source list 20 interface GigabitEthernet0/2 overload
```

This configuration translates authorized internal source addresses to the external IP address assigned to GigabitEthernet0/2.

## 6. Connectivity Validation

### Transit connectivity

The following connectivity tests were successful:

| Source | Destination | Result |
|---|---|---|
| HT-RTR-WAN01 | 192.168.254.1 | Successful |
| HT-RTR-WAN01 | 203.0.113.1 | Successful |

Both transit links were verified as operational (up/up).

### NAT/PAT validation

ICMP traffic was generated from user devices in VLANs 10, 20, and 30 toward the simulated ISP address 203.0.113.1.

The router's NAT translation table confirmed the following translations:

| VLAN | Internal Address | Inside Global Address |
|---|---|---|
| 10 – IT | 192.168.10.13 | 203.0.113.2 |
| 20 – ADMIN | 192.168.20.11 | 203.0.113.2 |
| 30 – OPERATIONS | 192.168.30.12 | 203.0.113.2 |

All three internal networks successfully used the same external IP address.

### Verification commands

```cisco
show ip interface brief
show ip route
show access-lists
show ip nat statistics
show ip nat translations
show running-config
```

### NAT statistics

During the final validation session, the router reported:

- Total translations: 11
- Dynamic translations: 11
- Hits: 10
- Misses: 11
- Expired translations: 0

These values represent the observed Packet Tracer test session.

## 7. Configuration Persistence

The running configurations were saved to startup configuration on both devices:

```cisco
copy running-config startup-config
```

The save operation was confirmed successfully.

The edge router configuration was also verified after closing and reopening the Packet Tracer project.

## 8. Final Assessment

Stage 07 successfully implemented and validated:

- Static routing between internal and external networks.
- Default routing from the core switch to the edge router.
- WAN connectivity to a simulated ISP.
- Return routing from the simulated ISP to internal networks.
- NAT/PAT using a single external interface address.
- PAT operation for VLANs 10, 20, and 30.
- Configuration persistence on the core switch and edge router.

The enterprise network can now route authorized user traffic through the edge router and share a single external IP address using PAT.

**Stage 07 – Routing and NAT: Implementation and functional validation completed.**