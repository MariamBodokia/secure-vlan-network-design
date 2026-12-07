
# Secure VLAN Network Design

![Cisco](https://img.shields.io/badge/Cisco-Networking-049FD9?logo=cisco&logoColor=white)
![CCNA](https://img.shields.io/badge/CCNA-Networking-blue)
![Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

A secure, segmented enterprise LAN implemented in Cisco
Packet Tracer, demonstrating network infrastructure design,
VLAN segmentation, inter-VLAN routing, access control,
secure remote management, and Layer 2 security.

The project implements a departmental network architecture
with controlled communication between Faculty, Students,
Administration, and network management resources.

## Network Topology

![Network Topology](screenshots/network-topology.png)

### Infrastructure

| Device | Model | Role |
|---|---|---|
| R1 | Cisco 2911 | Inter-VLAN routing and ACL enforcement |
| SW1 | Cisco 2960 | Layer 2 switching and access security |
| PC1-PC6 | End devices | Departmental workstations |

## Technologies and Concepts

- IEEE 802.1Q VLAN trunking
- Router-on-a-stick architecture
- IPv4 addressing and subnetting
- Standard and extended named ACLs
- SSH version 2
- Dedicated management VLAN
- Switch Port Security
- Sticky MAC address learning
- Spanning Tree Protocol (PVST)
- PortFast and BPDU Guard
- Dynamic Trunking Protocol hardening
- Blackhole VLAN
- Network device hardening
- Cisco IOS configuration and verification

## VLAN Architecture

| VLAN | Name | Network | Purpose |
|---|---|---|---|
| 10 | Faculty | 192.168.10.0/24 | Faculty workstations |
| 20 | Students | 192.168.20.0/24 | Student workstations |
| 30 | Admin | 192.168.30.0/24 | Administration |
| 99 | mgmt | 192.168.99.0/24 | Network management |
| 998 | NATIVE | Unnumbered | Dedicated native VLAN |
| 999 | BLACKHOLE | Unnumbered | Unused interface isolation |

## Security Architecture

### Inter-VLAN Access Control

Named extended ACLs enforce communication policies
between departmental networks.

| Source / Destination | Faculty | Students | Admin | Management |
|---|---|---|---|---|
| Faculty | Allow | Allow | Allow | Deny |
| Students | Allow | Allow | Deny | Deny |
| Admin | Allow | Deny | Allow | Allow |

ACLs are applied inbound on the corresponding router
subinterfaces, providing stateless traffic filtering.

### Secure Remote Management

- SSH version 2 on both network devices
- Remote access restricted to the Admin subnet
- Dedicated management VLAN
- Local user authentication
- SSH-only VTY transport
- Five-minute session inactivity timeout

### Layer 2 Security

- Port Security on all six endpoint interfaces
- Maximum of one secure MAC address per port
- Sticky MAC address learning
- Restrict violation mode
- PortFast and BPDU Guard
- Static trunk configuration
- Restricted trunk VLAN membership
- Dedicated native VLAN
- Disabled Dynamic Trunking Protocol
- All 19 unused switch ports isolated and disabled

### Device Hardening

- Enable secret authentication
- Local console authentication
- Console inactivity timeout
- Password obfuscation
- Unauthorized access warning banner
- Administratively disabled unused interfaces

## Implementation Results

| Verification | Result |
|---|---|
| VLAN segmentation | Passed |
| Inter-VLAN routing | Passed |
| IEEE 802.1Q trunk operation | Passed |
| ACL traffic filtering | Passed |
| ACL match counter verification | Passed |
| Authorized SSH access | Passed |
| Unauthorized SSH access restrictions | Passed |
| Sticky MAC learning | Passed |
| PortFast operation | Passed |
| BPDU Guard configuration | Verified |
| Unused interface hardening | Passed |
| Console authentication | Passed |

## Verification Evidence

### Inter-VLAN Connectivity

Successful communication between permitted departmental
networks, including traceroute verification.

![Inter-VLAN connectivity](screenshots/inter-vlan-connectivity.png)

### ACL Enforcement

Student access to administration and management resources
is restricted while permitted Faculty connectivity remains
operational.

![ACL enforcement](screenshots/student_vlan_acl.png)

### Port Security

All six active access ports successfully learned one
secure sticky MAC address each.

![Port Security](screenshots/port_security_show.png)

### Secure SSH Access

Authorized administrative access to both network devices.

![SSH access](screenshots/admin_ssh_permit.png)

Additional verification evidence is available in the
[screenshots directory](screenshots/).

## Repository Structure

    secure-vlan-network-design/
    ├── configs/
    │   ├── R1.txt
    │   └── SW1.txt
    ├── documentation/
    │   └── network-design.md
    ├── screenshots/
    ├── testing/
    │   └── README.md
    ├── topology/
    │   └── secure-vlan-design.pkt
    ├── .gitignore
    └── README.md

## Documentation

| Resource | Description |
|---|---|
| [Network Design](documentation/network-design.md) | Architecture, addressing and security policies |
| [Testing and Verification](testing/README.md) | Test cases, results and verification evidence |
| [R1 Configuration](configs/R1.txt) | Router configuration reference |
| [SW1 Configuration](configs/SW1.txt) | Switch configuration reference |
| [Packet Tracer File](topology/secure-vlan-design.pkt) | Complete network simulation |

## Running the Project

1. Clone or download this repository.
2. Open `topology/secure-vlan-design.pkt` using Cisco Packet Tracer.
3. Inspect the network topology and device configurations.
4. Review the network design and testing documentation.
5. Reproduce the documented connectivity and verification tests.

## Skills Demonstrated

- Network architecture and infrastructure design
- Layer 2 and Layer 3 networking
- Network segmentation and access control
- Secure network device administration
- Cisco IOS configuration
- Network troubleshooting and verification
- Technical documentation

## Environment and Scope

This project was implemented in Cisco Packet Tracer as an
isolated enterprise LAN simulation.

Verification covers network connectivity, access control
policies, management access, and security configuration.
Detailed testing scope and simulator limitations are
documented in the supporting documentation.

Credential hashes have been redacted from the published
configuration references.

## Author

**Mariam Bodokia**

[GitHub](https://github.com/MariamBodokia)
