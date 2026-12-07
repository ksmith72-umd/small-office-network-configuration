# Small Office Network Configuration

## Project Overview

Designed, configured, and tested a simulated small office
network using Cisco Packet Tracer.

This project demonstrates foundational networking skills,
including LAN configuration, static IPv4 addressing,
Cisco IOS commands, connectivity testing, and technical
documentation.

**Author:** Keith Smith  
**Completed:** December 2026

## Project Objectives

- Design a functional small office network.
- Configure routers, switches, and end devices.
- Assign static IPv4 addresses.
- Verify network connectivity using ICMP.
- Develop professional technical documentation.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- TCP/IP
- IPv4 Addressing
- ICMP
- Ethernet

## Network Topology

![Network Topology](screenshots/05-network-topology.png)

The network consists of:

- 1 Cisco 1941 Router
- 1 Cisco 2960 Switch
- 3 Desktop Computers
- 4 Copper Straight-Through Cables

## IP Addressing Plan

| Device | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| Router0 | 192.168.10.1 | 255.255.255.0 | N/A |
| PC0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |

## Router Configuration

The router interface was configured using Cisco IOS.

```text
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
end
show ip interface brief
```

![Router Configuration](screenshots/03-router-configuration.png)

## End Device Configuration

Each computer was assigned a unique static IPv4 address,
a subnet mask, and the router's LAN address as its
default gateway.

![IP Configuration](screenshots/04-ip-configuration.png)

## Connectivity Testing

ICMP ping tests were conducted from PC0 to the other
computers and the router.

| Destination | Packets Sent | Received | Packet Loss |
|---|---:|---:|---:|
| PC1 | 4 | 4 | 0% |
| PC2 | 4 | 4 | 0% |
| Router0 | 4 | 4 | 0% |
| Total | 12 | 12 | 0% |

All three connectivity tests completed successfully.

![Ping Results](screenshots/06-ping-results.png)

## Project Resources

- [Technical Documentation](documentation/Small_Office_Network_Portfolio.pdf)
- [Packet Tracer Simulation](Basic_Office_Network.pkt)
- [Office Network Setup Infographic](infographics/Basic_Office_Network_Setup.pdf)
- [Networking Basics Infographic](infographics/Networking_Basics.pdf)
- [Project Screenshots](screenshots/)

## How to Run the Project

1. Install Cisco Packet Tracer.
2. Download the .pkt file from this repository.
3. Open the file in Cisco Packet Tracer.
4. Review the network configuration.
5. Run ping tests to verify connectivity.

## Skills Demonstrated

- Network Design
- LAN Configuration
- IPv4 Addressing and Subnetting
- Cisco IOS Configuration
- Network Troubleshooting
- Connectivity Testing
- Technical Documentation

## Future Improvements

- Implement DHCP for automatic IP assignment.
- Configure VLANs for network segmentation.
- Implement inter-VLAN routing.
- Configure access control lists.
- Implement SSH and switch port security.
- Explore network traffic monitoring.

## Project Scope

This project was completed in a simulated lab environment
for professional development and hands-on networking practice.
