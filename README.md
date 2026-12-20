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

| Network | VLAN ID | Security Zone | Purpose |
|---|---|---|---|
| Management | 1 | Internal | Network infrastructure management |
| Guest | 50 | Hotspot | Guest wireless access |
| Household | 25 | Secure Zone | Personal wireless devices |
| IoT | 30 | Untrusted Zone | Smart home devices |
| Trusted | 20 | Trusted Zone | Personal desktop computers |
| HomeLab | 100 | HomeLab Zone | Isolated cybersecurity lab |

> Internal subnet addresses have been redacted for privacy and security purposes.
![image-alt](https://github.com/LosCompadresTech/unifi-network-security-homelab/blob/main/Screenshot%202026-12-20%20110731.png?raw=true)


## Zone-Based Firewall

I created custom security zones to better organize my VLANs
and make firewall management easier to understand.

My main reason for restricting communication between VLANs
was security. If a device becomes compromised, I want to
limit the impact on other parts of my network.

I restricted access to gateway management ports (22, 80, 443, and 8443) instead of blocking all gateway traffic. This prevents unauthorized access to the management interface while allowing essential network services such as DHCP and DNS to continue functioning.

While configuring these policies, I learned how firewall
rule order, source and destination zones, port filtering,
and return traffic affect network communication.
![image-alt](https://github.com/LosCompadresTech/unifi-network-security-homelab/blob/main/Screenshot%202026-12-20%20112153.png?raw=true)

## Administrative Access Control

While testing my network, I discovered that both desktops
could access the UniFi login page because they belonged
to the same Trusted VLAN.

I created two firewall policies to restrict local
management access. The first policy allows my primary
desktop to access management ports 22, 80, 443, and 8443
using TCP/UDP. The second policy blocks other devices in
the Trusted Zone from accessing those ports.

My reason for restricting management access to one authorized
device was to reduce unnecessary exposure and limit access
to the network management interface.

To verify the configuration, I entered the gateway IP
address into the browser on my secondary desktop and
confirmed that the login page no longer loaded. I then
tested my primary desktop and confirmed that it still
had access.
| Priority | Source | Destination | Ports | Action |
|---|---|---|---|---|
| 1 | Primary desktop | Gateway | 22, 80, 443, 8443 | Allow |
| 2 | Trusted Zone (Any) | Gateway | 22, 80, 443, 8443 | Block |

![image-alt](https://github.com/LosCompadresTech/unifi-network-security-homelab/blob/main/Screenshot%202026-12-20%20115041.png?raw=true)

## Security Validation

The purpose of testing my firewall policies was to verify
that they were working as intended.

I used the ping command to test ICMP connectivity and a web
browser to test access to the UniFi management interface.

The results confirmed that the tested management access
restrictions were working and gave me a better understanding
of how firewall policies affect network communication.

I also wanted to ensure that the security restrictions did
not interfere with essential network services such as DHCP,
DNS, and normal internet connectivity.
| Test | Expected Result | Actual Result | Status |
|---|---|---|---|
| Primary PC to UniFi | Allowed | Allowed | Pass |
| Secondary PC to UniFi | Blocked | Blocked | Pass |
| Household phone to UniFi | Blocked | Blocked | Pass |
| Household phone to Internet | Allowed | Allowed | Pass |
| IoT to UniFi | Blocked | Pending | Not tested |
| Guest to UniFi | Blocked | Pending | Not tested |
| HomeLab to Internet | Blocked | Pending | Not tested |
| Inter-VLAN isolation | Blocked | Pending | Not fully tested |

## Challenges and Troubleshooting

The most challenging part of this project was understanding
the Zone Matrix and how firewall policies control traffic
between different networks.

Initially, I was confused about why my primary desktop
could still access the UniFi management interface using
the gateway IP address of another VLAN. After investigating,
I realized that these gateway addresses belonged to the
same router and that my primary desktop had permission
to access the Gateway zone.

Another challenge was restricting management access between
two desktops connected to the same VLAN. Through research,
documentation, and AI assisted troubleshooting, I configured
firewall policies that allowed my primary desktop to retain
management access while restricting my secondary desktop.

This process also helped me understand the importance of
firewall rule order and placing specific policies above
more general policies.

If I were rebuilding my network from scratch, I would spend
more time planning my VLAN IDs, IP addressing scheme, and
network organization before implementing firewall policies.

This project is the beginning of my hands on networking
experience, and there is still more for me to learn.

## Skills Demonstrated

### Networking
- VLAN configuration and network segmentation
- IPv4 addressing and subnetting
- DHCP configuration
- Managed switch configuration
- Access and trunk port configuration
- Wireless network segmentation

### Network Security
- Zone based firewall configuration
- Inter VLAN traffic filtering
- TCP/UDP port-based filtering
- Firewall policy precedence
- Stateful firewall concepts
- Management-plane protection
- Principle of least privilege
- Geographic traffic filtering

### Troubleshooting and Documentation
- Network connectivity testing using ICMP
- Browser based management access testing
- Firewall policy validation and hit counter analysis
- Network topology documentation
- Technical documentation using Markdown
- GitHub version control

## Future Improvements

This project is an ongoing learning experience that I plan
to expand as I develop my networking and cybersecurity skills.

### Planned Improvements

- Install Ubuntu on a dedicated laptop for HomeLab use.
- Deploy vulnerable practice machines within HomeLab VLAN 100.
- Configure controlled access between Kali Linux and the
  isolated HomeLab environment.
- Complete inter VLAN isolation and connectivity testing.
- Implement centralized logging and network monitoring.
- Explore intrusion detection and prevention systems.
- Improve VLAN naming, IP addressing, and network organization.
- Continue documenting configuration changes, security tests,
  and troubleshooting procedures.
