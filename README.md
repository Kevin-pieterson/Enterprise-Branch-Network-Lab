# Enterprise Branch Network Lab

## Project Overview

This project simulates a small enterprise network with a headquarters office, a branch office, and an internet edge.

The network was designed and configured using Cisco Packet Tracer. It includes department-based VLANs, inter-VLAN routing, centralized DHCP, OSPF routing, NAT/PAT, guest network isolation, SSH management, and switch port security.

## Network Topology

![Enterprise Network Topology](topology/network-diagram.png)

## Network Features

- HQ and Branch office connectivity
- Department-based VLANs
- Router-on-a-Stick inter-VLAN routing
- Central DHCP server
- DHCP Relay using `ip helper-address`
- OSPF dynamic routing
- NAT/PAT internet access
- Guest network isolation using ACLs
- SSH secure device management
- Switch port security
- Spanning Tree root bridge configuration
- Public server connectivity

## VLAN Design

| VLAN | Department | Network | Default Gateway |
|---:|---|---|---|
| 10 | HR | 10.10.10.0/24 | 10.10.10.1 |
| 20 | IT | 10.10.20.0/24 | 10.10.20.1 |
| 30 | Sales | 10.10.30.0/24 | 10.10.30.1 |
| 99 | Management | 10.10.99.0/24 | 10.10.99.1 |
| 100 | HQ Guest | 10.10.100.0/24 | 10.10.100.1 |
| 40 | Branch Users | 10.20.40.0/24 | 10.20.40.1 |
| 50 | Branch Guest | 10.20.50.0/24 | 10.20.50.1 |
| 60 | Branch Management | 10.20.60.0/24 | 10.20.60.1 |

## WAN and Public Networks

| Connection | Network | Addressing |
|---|---|---|
| HQ to Branch | 172.16.0.0/30 | R1-HQ: 172.16.0.1, R2-Branch: 172.16.0.2 |
| HQ to ISP | 203.0.113.0/30 | R1-HQ: 203.0.113.2, R3-ISP: 203.0.113.1 |
| Public Server Network | 198.51.100.0/24 | R3-ISP: 198.51.100.1 |
| HQ Server | 10.10.99.10/24 | Gateway: 10.10.99.1 |
| Public Server | 198.51.100.10/24 | Gateway: 198.51.100.1 |

## Devices

### HQ

- R1-HQ
- S1-HQ-Core
- S2-HQ-Access
- Server1
- PC-HR
- PC-IT
- PC-Sales
- PC-Guest

### Branch

- R2-Branch
- S3-Branch
- PC-Branch1
- PC-Branch2
- PC-Branch-Guest

### Internet Edge

- R3-ISP
- Public Server

## Configuration Screenshots

### 1. Network Topology

![Network Topology](./Screenshots/01-topology.png)

### 2. Basic Device Security

![Basic Security](./Screenshots/02-basic-security.png)

### 3. VLAN Configuration

![VLAN Configuration](./Screenshots/03-vlan-config.png)

### 4. Trunk Configuration

![Trunk Configuration](./Screenshots/04-trunk-config.png)

### 5. Router Subinterfaces

![Router Subinterfaces](./Screenshots/05-router-subinterfaces.png)

### 6. OSPF Neighbors

![OSPF Neighbors](./Screenshots/06-ospf-neighbors.png)

### 7. NAT Translations

![NAT Translations](./Screenshots/07-nat-translations.png)

### 8. Guest ACL Test

![ACL Test](./Screenshots/08-acl-test.png)

### 9. DHCP Configuration

![DHCP Configuration](./Screenshots/09-dhcp-config.png)

### 10. SSH Login

![SSH Login](./Screenshots/10-ssh-login.png)

### 11. Port Security

![Port Security](./Screenshots/11-port-security.png)

### 12. End-to-End Ping Tests

![Ping Tests](./Screenshots/12-ping-tests.png)

### 13. Final Verification

![Final Verification](./Screenshots/13-final-verification.png)

## Verification Results

| Test | Expected Result | Status |
|---|---|---|
| VLAN communication | Devices use the correct VLAN gateways | Passed |
| Inter-VLAN routing | Internal VLANs communicate through R1-HQ | Passed |
| DHCP | Clients receive addresses automatically | Passed |
| OSPF | HQ and Branch routes are learned dynamically | Passed |
| NAT/PAT | Internal clients reach the public server | Passed |
| HQ Guest ACL | Guest clients cannot access HQ internal VLANs | Passed |
| Branch Guest ACL | Guest clients cannot access internal networks | Passed |
| SSH | Secure remote management is available | Passed |
| Port Security | Access ports learn and restrict MAC addresses | Passed |
| End-to-End Connectivity | HQ, Branch, and public networks are reachable | Passed |

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- VLANs
- IEEE 802.1Q trunking
- Router-on-a-Stick
- OSPF
- DHCP
- DHCP Relay
- NAT/PAT
- Extended ACLs
- SSH
- Port Security
- Spanning Tree Protocol

## Skills Demonstrated

- Enterprise network design
- IPv4 subnetting and addressing
- VLAN implementation
- Switch configuration
- Inter-VLAN routing
- Dynamic routing with OSPF
- DHCP service configuration
- NAT/PAT configuration
- Network access control
- Secure device management
- Network troubleshooting and verification

## Project Files

- Packet Tracer project: `packet-tracer/enterprise-branch-network.pkt`
- Device configurations: `configs/`
- Network screenshots: `screenshots/`
- Network topology: `topology/`

## Author

Kevin Peterson

Entry-Level IT and Cybersecurity Professional  
Networking | System Administration | Security Operations
