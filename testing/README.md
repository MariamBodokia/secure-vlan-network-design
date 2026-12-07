
# Network Testing and Verification

## 1. Testing Objectives

The purpose of testing is to validate network connectivity,
VLAN segmentation, access control policies, secure remote
management, and Layer 2 security configurations.

All tests were performed using Cisco Packet Tracer.

## 2. Connectivity Testing

### Default Gateway Connectivity

| Source | Destination | Result |
|---|---|---|
| PC1 | 192.168.10.1 | PASS |
| PC2 | 192.168.10.1 | PASS |
| PC3 | 192.168.20.1 | PASS |
| PC4 | 192.168.20.1 | PASS |
| PC5 | 192.168.30.1 | PASS |
| PC6 | 192.168.30.1 | PASS |

### Inter-VLAN Connectivity

| Source | Destination | Expected | Result |
|---|---|---|---|
| PC1 | PC3 | Allowed | PASS |
| PC1 | PC5 | Allowed | PASS |
| PC3 | PC1 | Allowed | PASS |
| PC5 | PC1 | Allowed | PASS |

Traceroute from PC1 to PC5 confirmed that traffic
was routed through R1.

Routing path:

    PC1 -> 192.168.10.1 -> 192.168.30.10

![Inter-VLAN connectivity](../screenshots/inter-vlan-connectivity.png)

## 3. Access Control Testing

### Student VLAN

| Destination | Expected | Observed | Result |
|---|---|---|---|
| Faculty PC | Allowed | 0% packet loss | PASS |
| Admin PC | Denied | 100% packet loss | PASS |
| Management SVI | Denied | 100% packet loss | PASS |

![Student ACL testing](../screenshots/student_vlan_acl.png)

### Admin VLAN

| Destination | Expected | Observed | Result |
|---|---|---|---|
| Faculty PC | Allowed | 0% packet loss | PASS |
| Student gateway | Denied | 100% packet loss | PASS |
| Management SVI | Allowed | 0% packet loss | PASS |

![Admin ACL testing](../screenshots/admin_vlan_acl.png)

### ACL Match Counter Verification

Command:

    show access-lists

| ACL | Rule | Observed Matches |
|---|---|---:|
| SSH_ACCESS | Permit Admin | 4 |
| SSH_ACCESS | Deny other sources | 32 |
| FACULTY_FILTER | Deny management | 6 |
| FACULTY_FILTER | Permit other traffic | 24 |
| STUDENTS_FILTER | Deny Admin | 3 |
| STUDENTS_FILTER | Deny management | 5 |
| STUDENTS_FILTER | Permit other traffic | 19 |
| ADMIN_FILTER | Deny Students | 4 |
| ADMIN_FILTER | Permit other traffic | 90 |

All nine ACL entries recorded nonzero match counters.

These values represent a captured testing snapshot
and may increase during subsequent network activity.

![ACL counters](../screenshots/acl_and_ssh_show.png)

## 4. SSH Access Testing

SSH access was tested from authorized and unauthorized
departmental networks.

| Source | Destination | Expected | Result |
|---|---|---|---|
| Faculty | R1 | Denied | PASS |
| Faculty | SW1 | Denied | PASS |
| Students | R1 | Denied | PASS |
| Students | SW1 | Denied | PASS |
| Admin | R1 | Allowed | PASS |
| Admin | SW1 | Allowed | PASS |

### Authorized SSH Access

Commands executed from PC5:

    ssh -l netadmin 192.168.99.1
    ssh -l netadmin 192.168.99.2

Both connections authenticated successfully.

![Authorized SSH](../screenshots/admin_ssh_permit.png)

### Unauthorized SSH Access

Commands executed from PC3:

    ssh -l netadmin 192.168.99.1
    ssh -l netadmin 192.168.99.2

Both connections timed out because access to the
management network was blocked.

![Unauthorized SSH](../screenshots/student_ssh_deny.png)

## 5. VLAN and Trunk Verification

Commands:

    show vlan brief
    show interfaces trunk

Verified:

- Correct departmental VLAN assignments
- Dedicated management VLAN
- Operational IEEE 802.1Q trunk
- Native VLAN 998
- Restricted trunk VLAN list
- VLAN 999 excluded from the trunk

Result: PASS

![VLAN and trunk verification](../screenshots/vlan_and_trunk_show.png)

## 6. Routing Verification

Commands:

    show ip route
    show ip interface brief

Verified:

- Four directly connected IPv4 networks
- Operational router subinterfaces
- Correct gateway addressing
- Unnumbered native VLAN subinterface
- Administratively disabled unused interfaces

Result: PASS

![Routing verification](../screenshots/route_and_interf_show.png)

## 7. Port Security Verification

Commands:

    show port-security
    show port-security address

| Parameter | Expected | Observed |
|---|---|---|
| Secured interfaces | 6 | 6 |
| Maximum MAC addresses per port | 1 | 1 |
| Learned sticky MAC addresses | 6 | 6 |
| Violation mode | Restrict | Restrict |
| Security violations | 0 | 0 |

Configuration and sticky MAC learning: PASS

![Port Security](../screenshots/port_security_show.png)

## 8. Spanning Tree Verification

Command:

    show spanning-tree interface fastEthernet 0/1 detail

Verified:

- Designated forwarding state
- Operational PortFast on Fa0/1
- BPDU Guard configuration on all active access ports

PortFast operational verification: PASS

BPDU Guard configuration verification: PASS

![STP verification](../screenshots/stp_show.png)

## 9. Unused Interface Verification

Command:

    show interfaces status

| Parameter | Expected | Observed |
|---|---|---|
| Disabled FastEthernet ports | 18 | 18 |
| Disabled GigabitEthernet ports | 1 | 1 |
| Unused ports assigned to VLAN 999 | 19 | 19 |
| Connected endpoint ports | 6 | 6 |
| Operational trunk ports | 1 | 1 |

Result: PASS

![Unused interface hardening](../screenshots/unused_ports.png)

## 10. Device Authentication

Console sessions were closed and re-established
on both network devices.

| Test | R1 | SW1 |
|---|---|---|
| Security banner displayed | PASS | PASS |
| Username authentication | PASS | PASS |
| Password authentication | PASS | PASS |
| Successful console access | PASS | PASS |

## 11. Testing Limitations

The following scenarios were not included in the
final testing scope:

- Unauthorized MAC address violation simulation
- BPDU Guard violation simulation
- Physical access attempts through disabled ports
- Intentional native VLAN mismatch
- Intentional incorrect VLAN assignment

HTTP and HTTPS server disable commands were not
supported by the simulated router IOS.

Switch HTTP and HTTPS command support was not verified.

Configured security mechanisms should not be interpreted
as fully penetration-tested security controls.

## 12. Final Results

| Component | Status |
|---|---|
| VLAN segmentation | PASS |
| Inter-VLAN routing | PASS |
| Trunk operation | PASS |
| ACL traffic filtering | PASS |
| ACL match counters | PASS |
| SSH access restrictions | PASS |
| Sticky MAC learning | PASS |
| PortFast operation | PASS |
| BPDU Guard configuration | PASS |
| Unused interface hardening | PASS |
| Console authentication | PASS |

All executed verification tests produced the expected
results. The network satisfies the defined connectivity
and access control requirements within the tested scope.
