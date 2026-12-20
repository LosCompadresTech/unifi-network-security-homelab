# UniFi Network Security HomeLab

## Project Overview

Before upgrading my home network, I considered both pfSense and UniFi. After researching both platforms, I decided that UniFi was a better fit for my current needs due to its centralized network management and integrated hardware.

The primary objective of this project was to improve network security by separating personal devices from IoT devices, reducing the risk of unauthorized access and limiting lateral movement in the event of a compromised device.

I implemented VLAN segmentation, restrictive zone based firewall policies, geographic filtering, UniFi CyberSecure features, and device specific administrative access based on the principle of least privilege.

Networking is the foundation of IT and cybersecurity. This project allows me to go beyond certification material and develop practical experience in network administration, firewall configuration, security implementation, and troubleshooting as I work toward transitioning into the IT industry.

## Project Objectives

- Develop a practical understanding of VLANs by segmenting my home network into six separate networks.
- Learn how zone based firewall policies work by controlling communication between VLANs and restricting unauthorized access.
- Implement the principle of least privilege by allowing only my primary desktop to access the local UniFi management interface.
- Establish an isolated HomeLab environment for future vulnerability testing without exposing my personal devices or production home network.
- Develop hands on experience in network configuration, security implementation, validation, and troubleshooting.

## Hardware and Infrastructure

| Hardware | Purpose |
|---|---|
| UniFi Cloud Gateway Ultra | Routing, firewall management, and network security |
| UniFi Switch Lite 8 PoE | Managed Ethernet switching and VLAN assignment |
| UniFi U6 Plus | Wireless connectivity across multiple VLANs |
| Primary Windows Desktop | Network administration and virtualization |
| Secondary Windows Desktop | Trusted network endpoint |
| Dell Inspiron 15 3520 | Planned Ubuntu HomeLab host |

### Software and Virtualization

| Software | Purpose |
|---|---|
| UniFi Network | Network management and monitoring |
| VMware Workstation | Virtual machine management |
| Kali Linux | Cybersecurity and penetration testing |
| Ubuntu | Planned HomeLab operating system |
| VulnHub | Planned vulnerable practice machines |

## Network Topology

![image-alt](https://github.com/LosCompadresTech/unifi-network-security-homelab/blob/main/unifi-network-topology.png?raw=true)
![image-alt](https://github.com/LosCompadresTech/unifi-network-security-homelab/blob/main/Screenshot%202026-12-20%20101558.png?raw=true)


## VLAN Configuration

## Zone-Based Firewall

## Administrative Access Control

## Security Validation

## Challenges and Troubleshooting

## Skills Demonstrated

## Future Improvements
