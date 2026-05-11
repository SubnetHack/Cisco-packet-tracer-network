# Network Simulation with Cisco Packet Tracer

**CCNA 200-301 | Hands-on Network Build**

## Project Overview

This project documents my hands-on experience building and configuring a simulated network using **Cisco Packet Tracer** as part of my CCNA 200-301 study path. Rather than learning networking purely through theory, I built a working topology from scratch: connecting devices, assigning IP addresses, and verifying end-to-end communication.

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| Cisco Packet Tracer | Network simulation environment |
| Cisco Catalyst 3650 / C9200 CX Switch | Layer 2 switching |
| Windows 11 (simulated endpoints) | End-user devices |
| TCP/IP | Network communication protocol |

 Network Topology

```
  Laptop1 (192.168.1.1)             Laptop2 (192.168.1.2)
  MAC: 0001.1111.1111               MAC: 0002.2222.2222
        |                                   |
        | Fa0 → Gi1/0/1         Fa0 → Gi1/0/2
        |                                   |
        +----------[ Switch1 ]--------------+
                  Cisco C9200 CX
```



## What I Built & Configured

### 1. Physical & Logical Topology Design

- Added a **Cisco Catalyst switch** to the Packet Tracer workspace and powered it on via the physical view
- Connected two laptops to the switch using **copper straight-through (Ethernet) cables** on GigabitEthernet interfaces
- Labelled interfaces manually in the logical workspace for clarity

### 2. Static IP Address Configuration

Manually assigned IPv4 addresses to both endpoints (no DHCP server present):

| Device | IP Address | Subnet Mask | Default Gateway | DNS Server |
|--------|------------|-------------|-----------------|------------|
| Laptop1 | `192.168.1.1` | `255.255.255.0` | `192.168.1.254` | `8.8.8.8` |
| Laptop2 | `192.168.1.2` | `255.255.255.0` | `192.168.1.254` | `8.8.8.8` |

Configuration was also replicated on physical Windows machines via:

- **Settings > Network & Internet > Ethernet > Properties**
- **Control Panel > Network & Sharing Centre > Change Adapter Settings > TCP/IPv4**

### 3. MAC Address Management

- Verified factory-assigned MAC addresses on simulated and physical devices
- Assigned readable custom MAC addresses in Packet Tracer to simplify troubleshooting:
  - Laptop1: `0001.1111.1111`
  - Laptop2: `0002.2222.2222`

### 4. Connectivity Testing & Verification

Used the following CLI commands to verify configuration and connectivity:

```bash
# Show IP address and subnet mask
ipconfig

# Show full details including MAC address and DNS
ipconfig /all

# Test connectivity between devices
ping 192.168.1.2

# Resolve a domain name to an IP address
nslookup google.com
```

Successfully pinged between Laptop1 and Laptop2, confirming Layer 3 reachability across the switch.

## Key Concepts Demonstrated

- **OSI Model in practice:** understanding how Layer 2 (MAC/switching) and Layer 3 (IP/routing) interact
- **Static vs Dynamic (DHCP) addressing:** understanding when and why to use each
- **Subnetting basics:** devices in the same `/24` subnet (`192.168.1.0/24`) can communicate directly
- **ARP & MAC addressing:** how switches learn which MAC addresses sit on which ports
- **DNS:** how human-readable names such as `google.com` are resolved to IP addresses
- **Ping / ICMP:** using echo requests and replies to verify network connectivity
- **Physical vs Logical topology:** mapping real-world cabling to Packet Tracer's logical view

## Course Reference

This project was completed as part of the **FREE CCNA 200-301 Course (2025)**, a hands-on curriculum designed to build foundational networking skills through practical simulation before tackling exam theory.

## Next Steps

- [ ] Add a DHCP server to automate IP allocation
- [ ] Introduce a router to enable inter-VLAN routing
- [ ] Configure VLANs to segment the network
- [ ] Add a web server and simulate HTTP traffic
- [ ] Explore switch security features (port security, spanning tree)

## Relevance to Cyber Security

Understanding network fundamentals is essential for any cyber security role. This project builds the baseline knowledge required for:

- **Network traffic analysis:** knowing normal behaviour to detect anomalies
- **Firewall & ACL configuration:** understanding IP/port-based filtering
- **Incident response:** tracing attack paths through network topologies
- **Penetration testing:** enumerating hosts and services across subnets
- **Security architecture:** designing segmented, defensible networks


