
# Network Design

## 1. Overview

This project implements a secure, segmented enterprise LAN
using Cisco Packet Tracer. The architecture combines VLAN
segmentation, router-on-a-stick inter-VLAN routing,
access control lists, secure remote management, and
Layer 2 security mechanisms.

## 2. Network Infrastructure

| Device | Model | Role |
|---|---|---|
| R1 | Cisco 2911 | Inter-VLAN routing and ACL enforcement |
| SW1 | Cisco 2960 | Layer 2 switching and access security |
| PC1-PC2 | End devices | Faculty department |
| PC3-PC4 | End devices | Students department |
| PC5-PC6 | End devices | Administration department |

## 3. VLAN Architecture

| VLAN ID | Name | Subnet | Default Gateway |
|---|---|---|---|
| 10 | Faculty | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Students | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Admin | 192.168.30.0/24 | 192.168.30.1 |
| 99 | mgmt | 192.168.99.0/24 | 192.168.99.1 |
| 998 | NATIVE | None | None |
| 999 | BLACKHOLE | None | None |

VLAN 998 is dedicated to native VLAN traffic and has
no Layer 3 address.

VLAN 999 isolates unused switch interfaces and is
excluded from the trunk.

![VLAN and trunk verification](../screenshots/vlan_and_trunk_show.png)

## 4. IP Addressing

| Device | Interface | IP Address | VLAN |
|---|---|---|---|
| PC1 | FastEthernet0 | 192.168.10.10/24 | 10 |
| PC2 | FastEthernet0 | 192.168.10.11/24 | 10 |
| PC3 | FastEthernet0 | 192.168.20.10/24 | 20 |
| PC4 | FastEthernet0 | 192.168.20.11/24 | 20 |
| PC5 | FastEthernet0 | 192.168.30.10/24 | 30 |
| PC6 | FastEthernet0 | 192.168.30.11/24 | 30 |
| SW1 | VLAN99 | 192.168.99.2/24 | 99 |

## 5. Switch Port Allocation

| Interface | Assignment | Mode |
|---|---|---|
| Fa0/1-2 | Faculty | Access |
| Fa0/3-4 | Students | Access |
| Fa0/5-6 | Admin | Access |
| Fa0/7-24 | BLACKHOLE | Access / Shutdown |
| Gi0/1 | Router uplink | Trunk |
| Gi0/2 | BLACKHOLE | Access / Shutdown |

## 6. Trunk Configuration

The connection between SW1 GigabitEthernet0/1 and
R1 GigabitEthernet0/0 uses IEEE 802.1Q encapsulation.

- Static trunk configuration
- Allowed VLANs: 10, 20, 30, 99, 998
- Native VLAN: 998
- Dynamic Trunking Protocol disabled
- VLAN 1 and VLAN 999 excluded

## 7. Inter-VLAN Routing

Router-on-a-stick provides Layer 3 connectivity
between the departmental and management VLANs.

| Router Subinterface | VLAN | IP Address |
|---|---|---|
| Gi0/0.10 | 10 | 192.168.10.1/24 |
| Gi0/0.20 | 20 | 192.168.20.1/24 |
| Gi0/0.30 | 30 | 192.168.30.1/24 |
| Gi0/0.99 | 99 | 192.168.99.1/24 |
| Gi0/0.998 | 998 | Unassigned |

All routed networks are directly connected.
No static or dynamic routing protocol is required.

The network operates as an isolated LAN without
an external gateway or Internet connection.

![Routing verification](../screenshots/route_and_interf_show.png)

## 8. Network Security Policy

### 8.1 Inter-VLAN Access Control

Named extended ACLs are applied inbound on the
corresponding router subinterfaces.

| Source / Destination | Faculty | Students | Admin | Management |
|---|---|---|---|---|
| Faculty | Allow | Allow | Allow | Deny |
| Students | Allow | Allow | Deny | Deny |
| Admin | Allow | Deny | Allow | Allow |

Implemented ACLs:

- FACULTY_FILTER
- STUDENTS_FILTER
- ADMIN_FILTER

The ACLs provide stateless traffic filtering.
Communication within the same VLAN does not
traverse the router.

![ACL verification](../screenshots/acl_and_ssh_show.png)

### 8.2 Secure Remote Management

- Dedicated management VLAN
- SSH version 2
- Local username authentication
- SSH-only VTY access
- Standard ACL named SSH_ACCESS
- Remote access restricted to 192.168.30.0/24
- Five-minute VTY inactivity timeout
- Telnet excluded from permitted VTY transports

### 8.3 Port Security

Port Security is configured on all six active
access interfaces.

- Maximum secure MAC addresses: 1
- Sticky MAC address learning
- Restrict violation mode
- Six successfully learned secure MAC addresses

Restrict mode is designed to discard unauthorized
source traffic without shutting down the interface.

![Port Security](../screenshots/port_security_show.png)

### 8.4 Spanning Tree Protection

The switch uses PVST with the following access
port protections:

- STP PortFast
- BPDU Guard

These features are configured on Fa0/1-6.
PortFast operation was verified on Fa0/1.

![STP verification](../screenshots/stp_show.png)

### 8.5 Unused Interface Hardening

All 19 unused switch interfaces are assigned
to VLAN 999 and administratively disabled.

Unused router interfaces are also disabled.

![Unused interfaces](../screenshots/unused_ports.png)

### 8.6 Device Hardening

Both network devices implement:

- Enable secret authentication
- Local console authentication
- Password obfuscation service
- Five-minute console inactivity timeout
- Synchronous console logging
- Unauthorized access warning banner
- Disabled DNS lookup
- SSH-only remote management

## 9. Design Limitations

- The network is implemented in Cisco Packet Tracer.
- HTTP and HTTPS server disable commands were not
  supported by the simulated router IOS.
- Switch HTTP and HTTPS command support was not verified.
- Port Security and BPDU Guard violation simulations
  were outside the final testing scope.
- The architecture does not provide hardware redundancy
  or high availability.
- ACLs provide stateless filtering rather than
  stateful firewall inspection.
- Password obfuscation is not strong encryption.

## 10. Configuration References

- [R1 Configuration](../configs/R1.txt)
- [SW1 Configuration](../configs/SW1.txt)
- [Packet Tracer Topology](../topology/secure-vlan-design.pkt)
- [Testing and Verification](../testing/README.md)

Credential hashes have been redacted from the
published configuration exports.
