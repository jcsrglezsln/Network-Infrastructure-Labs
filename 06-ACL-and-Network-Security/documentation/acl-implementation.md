# Stage 6 – ACL Implementation and Network Security

## 1. Objective

Implement Extended Access Control Lists (ACLs) on the multilayer switch to enforce network segmentation and control communication between VLANs.

The selected security policy is **Policy B – Web Access**.

The objective is to:
- Allow DNS queries to the internal DNS server.
- Allow HTTP and HTTPS access to the internal application server.
- Block direct communication between user VLANs.
- Restrict direct access to the server and management VLANs.
- Preserve DHCP relay traffic.
- Allow other traffic not explicitly denied by the ACL rules.
- Secure switch management access through SSH.
- Restrict remote switch administration to authorized IT network clients.

## 2. Network Environment

| Component | Configuration |
|---|---|
| Core switch | HT-SW-CORE01 |
| Access switch 1 | HT-SW-ACC01 |
| Access switch 2 | HT-SW-ACC02 |
| VLAN 10 | IT – 192.168.10.0/27 |
| VLAN 20 | ADMIN – 192.168.20.0/27 |
| VLAN 30 | OPERATIONS – 192.168.30.0/26 |
| VLAN 40 | SERVERS – 192.168.40.0/28 |
| VLAN 99 | MANAGEMENT – 192.168.99.0/27 |
| DNS server | HT-DC01 – 192.168.40.10 |
| Application server | HT-APP01 – 192.168.40.12 |

### 2.1 Management IP Addressing

| Device | Management IP | VLAN |
|---|---|---|
| HT-SW-CORE01 | 192.168.99.1 | 99 |
| HT-SW-ACC01 | 192.168.99.11 | 99 |
| HT-SW-ACC02 | 192.168.99.12 | 99 |

The access switches use `192.168.99.1` as their default gateway.

## 3. Security Policy

The ACLs are configured inbound on the corresponding VLAN interfaces (SVIs).

| Source VLAN | Allowed services | Restricted destinations |
|---|---|---|
| VLAN 20 – ADMIN | DNS, HTTP, HTTPS | VLAN 10, 30, 40 and 99 |
| VLAN 30 – OPERATIONS | DNS, HTTP, HTTPS | VLAN 10, 20, 40 and 99 |
| VLAN 10 – IT | Internal network access | No restrictions defined by this policy |

DHCP relay traffic is explicitly considered in the ACL configuration.

VLAN 99 is designated for infrastructure management. Remote switch administration is restricted through VTY access controls.

## 4. ACL Configuration

### 4.1 VLAN 20 – ADMIN

ACL name: `ACL_VLAN20_IN`

```cisco
ip access-list extended ACL_VLAN20_IN
 permit udp any eq bootpc any eq bootps
 permit udp 192.168.20.0 0.0.0.31 host 192.168.40.10 eq domain
 permit tcp 192.168.20.0 0.0.0.31 host 192.168.40.10 eq domain
 permit tcp 192.168.20.0 0.0.0.31 host 192.168.40.12 eq www
 permit tcp 192.168.20.0 0.0.0.31 host 192.168.40.12 eq 443
 permit icmp 192.168.20.0 0.0.0.31 192.168.10.0 0.0.0.31 echo-reply
 permit tcp 192.168.20.0 0.0.0.31 192.168.10.0 0.0.0.31 established
 deny ip 192.168.20.0 0.0.0.31 192.168.10.0 0.0.0.31
 deny ip 192.168.20.0 0.0.0.31 192.168.30.0 0.0.0.63
 deny ip 192.168.20.0 0.0.0.31 192.168.99.0 0.0.0.31
 deny ip 192.168.20.0 0.0.0.31 192.168.40.0 0.0.0.15
 permit ip 192.168.20.0 0.0.0.31 any
```

Applied to the SVI:

```cisco
interface vlan 20
 ip access-group ACL_VLAN20_IN in
```

### 4.2 VLAN 30 – OPERATIONS

ACL name: `ACL_VLAN30_IN`

```cisco
ip access-list extended ACL_VLAN30_IN
 permit icmp 192.168.30.0 0.0.0.63 192.168.10.0 0.0.0.31 echo-reply
 permit udp any eq bootpc any eq bootps
 permit udp 192.168.30.0 0.0.0.63 host 192.168.40.10 eq domain
 permit tcp 192.168.30.0 0.0.0.63 host 192.168.40.10 eq domain
 permit tcp 192.168.30.0 0.0.0.63 host 192.168.40.12 eq www
 permit tcp 192.168.30.0 0.0.0.63 host 192.168.40.12 eq 443
 permit tcp 192.168.30.0 0.0.0.63 192.168.10.0 0.0.0.31 established
 deny ip 192.168.30.0 0.0.0.63 192.168.10.0 0.0.0.31
 deny ip 192.168.30.0 0.0.0.63 192.168.20.0 0.0.0.31
 deny ip 192.168.30.0 0.0.0.63 192.168.99.0 0.0.0.31
 deny ip 192.168.30.0 0.0.0.63 192.168.40.0 0.0.0.15
 permit ip 192.168.30.0 0.0.0.63 any
```

Applied to the SVI:

```cisco
interface vlan 30
 ip access-group ACL_VLAN30_IN in
```

### 4.3 VLAN 10 – IT

ACL name: `ACL_VLAN10_IN`

```cisco
ip access-list extended ACL_VLAN10_IN
 permit udp any eq bootpc any eq bootps
 permit ip 192.168.10.0 0.0.0.31 any
```

Applied to the SVI:

```cisco
interface vlan 10
 ip access-group ACL_VLAN10_IN in
```

VLAN 10 is the IT network and has unrestricted access to the other internal VLANs, including ADMIN, OPERATIONS, SERVERS and MANAGEMENT, according to the implemented policy.

**DHCP troubleshooting:** DHCP clients in VLAN10 initially received APIPA addresses. The investigation identified the DHCP client traffic (UDP bootpc/bootps) as requiring explicit consideration in the ACL. After adding the DHCP permit entry, PC0 and PC3 obtained valid DHCP leases.

### 4.4 ACL Behavior Notes

The `established` TCP keyword matches TCP packets with the ACK or RST flag set. It does not provide stateful firewall inspection.

The ICMP `echo-reply` permit entry allows replies to echo requests initiated from VLAN10.

These entries support communication initiated by IT clients without generally allowing new connections from VLAN20 or VLAN30 toward VLAN10.

## 5. Management Network and SSH Hardening

### 5.1 Management IP Addressing

The management network uses VLAN 99.

| Device | Management IP |
|---|---|
| HT-SW-CORE01 | 192.168.99.1/27 |
| HT-SW-ACC01 | 192.168.99.11/27 |
| HT-SW-ACC02 | 192.168.99.12/27 |

Management connectivity between the core and access switches was validated successfully.

### 5.2 SSH Configuration

SSH remote management was configured on all three switches.

| Parameter | Configuration |
|---|---|
| Domain | helmet.local |
| Local user | netadmin |
| SSH version | 2 |
| RSA key size | 1024 bits |
| Authentication timeout | 60 seconds |
| Authentication retries | 3 |
| VTY authentication | Local |
| Remote access protocol | SSH only |
| VTY access restriction | ACL 10 |

Standard ACL 10 restricts SSH access to the IT subnet:

```cisco
access-list 10 permit 192.168.10.0 0.0.0.31
```

Telnet access is disabled on the VTY lines.

### 5.3 SSH Verification

The following commands were used to verify SSH configuration:

```cisco
show ip ssh
show access-lists
show running-config
```

Results:

- SSH version 2 is enabled on the core and access switches.
- Authentication timeout is 60 seconds.
- Authentication retries are limited to 3.
- ACL 10 permits the IT subnet.
- VTY lines 0–15 require local authentication.
- VTY lines accept SSH connections only.

### 5.4 Management Network Access Control Validation

SSH access to the management network was tested from three user segments.

| Source | Destination | Test | Result |
|---|---|---|---|
| PC3 – VLAN10 (IT) | HT-SW-CORE01 – 192.168.99.1 | SSH login | Successful, privilege level 15 |
| PC4 – VLAN20 (ADMIN) | HT-SW-CORE01 – 192.168.99.1 | Ping and SSH | Blocked |
| VLAN30 – OPERATIONS | HT-SW-CORE01 – 192.168.99.1 | Ping and SSH | Blocked |

ACL match counters confirmed that traffic from VLAN20 and VLAN30 matched their respective deny entries.

| ACL | Deny rule | Initial matches | Final matches |
|---|---|---:|---:|
| ACL_VLAN20_IN | VLAN20 to VLAN99 | 28 | 32 |
| ACL_VLAN30_IN | VLAN30 to VLAN99 | 16 | 20 |

The results confirm that management access is restricted to the IT subnet, while administrative traffic originating from VLAN20 and VLAN30 is denied.

### 5.5 SSH Authentication and Authorization Tests

SSH connectivity was tested from PC3, located in VLAN 10 (IT), to all three switches.

| Source | Destination | SSH result | Privilege |
|---|---|---|---|
| PC3 - VLAN 10 | HT-SW-CORE01 - 192.168.99.1 | Successful | Level 15 |
| PC3 - VLAN 10 | HT-SW-ACC01 - 192.168.99.11 | Successful | Level 15 |
| PC3 - VLAN 10 | HT-SW-ACC02 - 192.168.99.12 | Successful | Level 15 |

The tests confirmed successful local authentication and administrative privilege assignment.

## 6. ACL Validation Results

### 6.1 VLAN10 - IT

- DHCP traffic is explicitly permitted.
- IT subnet has unrestricted IP access according to the current ACL policy.
- DHCP permit entry registered 6 matches in the recorded validation output.
- General IP permit entry registered 642 matches in the latest recorded validation output.

Match counters are cumulative and may change as additional traffic is processed. They represent snapshots from the validation sessions, not fixed configuration values.

### 6.2 VLAN20 - ADMIN

- DHCP permitted.
- DNS access to HT-DC01 permitted.
- HTTP and HTTPS access to HT-APP01 permitted.
- Direct access to VLAN10, VLAN30, VLAN40 and VLAN99 denied.
- Return ICMP echo-reply and established TCP traffic toward VLAN10 permitted.
- Access to the core management address was blocked.

### 6.3 VLAN30 - OPERATIONS

- DHCP permitted.
- DNS access to HT-DC01 permitted.
- HTTP and HTTPS access to HT-APP01 permitted.
- Direct access to VLAN10, VLAN20, VLAN40 and VLAN99 denied.
- Return ICMP echo-reply and established TCP traffic toward VLAN10 permitted.
- Access to the core management address was blocked.

### 6.4 ACL Verification

The following command confirmed the ACL entries and their match counters:

```cisco
show access-lists
```

The final verification on HT-SW-CORE01 confirmed the presence of:

- `ACL_VLAN10_IN`
- `ACL_VLAN20_IN`
- `ACL_VLAN30_IN`
- Standard ACL `10`

The unused typo ACL `ACL_VALN30_IN` no longer appeared in the output.

## 7. Final Switch Security Audit

### 7.1 Core Switch - HT-SW-CORE01

| Parameter | Configuration | Status |
|---|---|---|
| Management VLAN | VLAN 99 | Verified |
| Management IP | 192.168.99.1/27 | Verified |
| VLAN interfaces | VLAN 10, 20, 30, 40, 99 | UP/UP |
| Uplink Fa0/1 | Trunk to HT-SW-ACC01 | Verified |
| Uplink Fa0/2 | Trunk to HT-SW-ACC02 | Verified |
| Trunk encapsulation | 802.1Q | Verified |
| Allowed VLANs | 10, 20, 30, 40, 99 | Verified |
| SSH version | 2 | Verified |
| Authentication timeout | 60 seconds | Verified |
| Authentication retries | 3 | Verified |
| VTY authentication | Local | Verified |
| Remote access | SSH only | Verified |
| VTY access restriction | ACL 10 | Verified |

### 7.2 Access Switch - HT-SW-ACC01

| Parameter | Configuration | Status |
|---|---|---|
| Management VLAN | VLAN 99 | Verified |
| Management IP | 192.168.99.11/27 | Verified |
| Default gateway | 192.168.99.1 | Verified |
| Management SVI | UP/UP | Verified |
| Uplink | Fa0/24 | Verified |
| Trunk encapsulation | 802.1Q | Verified |
| Allowed VLANs | 10, 20, 30, 40, 99 | Verified |
| SSH version | 2 | Verified |
| Authentication timeout | 60 seconds | Verified |
| Authentication retries | 3 | Verified |
| VTY authentication | Local | Verified |
| Remote access | SSH only | Verified |
| VTY access restriction | ACL 10 | Verified |

Access port assignments:

- Fa0/1-Fa0/2: VLAN 10 - IT
- Fa0/3-Fa0/4: VLAN 20 - ADMIN
- Fa0/24: Trunk to HT-SW-CORE01

### 7.3 Access Switch - HT-SW-ACC02

| Parameter | Configuration | Status |
|---|---|---|
| Management VLAN | VLAN 99 | Verified |
| Management IP | 192.168.99.12/27 | Verified |
| Default gateway | 192.168.99.1 | Verified |
| Management SVI | UP/UP | Verified |
| Uplink | Fa0/24 | Verified |
| Trunk encapsulation | 802.1Q | Verified |
| Allowed VLANs | 10, 20, 30, 40, 99 | Verified |
| SSH version | 2 | Verified |
| Authentication timeout | 60 seconds | Verified |
| Authentication retries | 3 | Verified |
| VTY authentication | Local | Verified |
| Remote access | SSH only | Verified |
| VTY access restriction | ACL 10 | Verified |

Access port assignments:

- Fa0/1-Fa0/2: VLAN 30 - OPERATIONS
- Fa0/3-Fa0/5: VLAN 40 - SERVERS
- Fa0/24: Trunk to HT-SW-CORE01

### 7.4 Trunk Validation

The core switch trunk interfaces Fa0/1 and Fa0/2 were verified as operational.

Both trunks use 802.1Q encapsulation and allow VLANs 10, 20, 30, 40 and 99.

The access switch uplinks on Fa0/24 were also verified as trunking.

The trunk description on HT-SW-ACC02 Fa0/24 was corrected to identify its connection to the core switch.

### 7.5 Configuration Cleanup

The unused ACL `ACL_VALN30_IN` was removed from HT-SW-CORE01 because it was not applied to any interface.

The removal was verified with:

```cisco
show access-lists
```

The final output showed only the active extended ACLs and standard ACL 10.

The updated core configuration was saved successfully:

```cisco
copy running-config startup-config
```

The switch returned:

```text
Building configuration...
[OK]
```

The saved configuration was also reviewed with:

```cisco
show startup-config
```

This confirmed that the core startup configuration was available after the cleanup.

### 7.6 Configuration Persistence

The final configuration persistence review was completed on all three switches.

| Device | Verification | Result |
|---|---|---|
| HT-SW-CORE01 | `show startup-config` and successful save | Confirmed |
| HT-SW-ACC01 | `show startup-config` | Confirmed |
| HT-SW-ACC02 | `show startup-config` and successful save | Confirmed |

The core switch configuration was saved again after removing the unused ACL.

### 7.7 Final Security Assessment

The following controls were implemented and functionally validated:

- Inter-VLAN traffic restrictions.
- DHCP access from user VLANs.
- DNS access to HT-DC01.
- HTTP and HTTPS access to HT-APP01.
- Management network isolation from VLAN20 and VLAN30.
- SSH version 2 on all three switches.
- Local authentication and privilege level 15.
- VTY access restricted to VLAN 10.
- Telnet disabled on VTY lines.
- Trunk links carrying the required VLANs.
- Removal of the unused ACL.
- Configuration persistence on all three switches.

**Stage 06 status:** ACL implementation, management network segmentation, SSH configuration and switch configuration persistence have been implemented and functionally validated.

Repository synchronization remains the final documentation closeout activity.

## 8. Project Closeout Checklist

- [x] Implement ACLs on VLAN10, VLAN20 and VLAN30.
- [x] Validate DHCP traffic through the ACLs.
- [x] Validate DNS access from VLAN20 and VLAN30.
- [x] Validate HTTP and HTTPS access to HT-APP01.
- [x] Validate inter-VLAN restrictions.
- [x] Validate management network access restrictions.
- [x] Configure SSH version 2 on the core and access switches.
- [x] Validate SSH login from PC3 to all three switches.
- [x] Confirm privilege level 15.
- [x] Remove the unused ACL `ACL_VALN30_IN`.
- [x] Validate trunk links and allowed VLANs.
- [x] Confirm final startup-config persistence on all three switches.
- [ ] Commit and push final documentation to GitHub.
