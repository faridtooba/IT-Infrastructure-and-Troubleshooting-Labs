# Lab 01: Networking Fundamentals and Connectivity Troubleshooting

## Objective

Identify network configurations, analyze routing tables, inspect network sockets and perform basic network connectivity troubleshooting in Windows and Linux environments.

## Tools

- Windows 11
- Windows PowerShell
- Linux environment
- Linux Terminal
- Physical and virtual network adapters

## Windows Network Configuration

- IPv4 address: 192.168.1.19
- Subnet mask: 255.255.255.0 (/24)
- Network address: 192.168.1.0
- Default gateway: 192.168.1.1
- IPv4 DNS servers: 213.57.2.5 and 213.57.22.5
- DHCP status: Enabled
- DHCP server: 192.168.1.1
- Network adapter: Realtek PCIe GbE Family Controller

## Linux Network Configuration

- IPv4 address: 172.31.252.231
- Subnet mask: 255.255.240.0 (/20)
- Network address: 172.31.240.0
- Broadcast address: 172.31.255.255
- Default gateway: 172.31.240.1
- Network interface: eth0
- Interface status: UP
- MTU: 1500 bytes

## Commands Tested

| Command | Operating System | Purpose | Result |
|---|---|---|---|
| ipconfig /all | Windows | Network configuration | Successfully identified IP, DNS, DHCP and gateway settings |
| ping 192.168.1.1 | Windows | Local gateway connectivity | 0% packet loss, 0–1 ms latency |
| ping 8.8.8.8 | Windows | External connectivity | 0% packet loss, 14 ms average latency |
| nslookup google.com | Windows | DNS resolution | Successfully resolved IPv4 and IPv6 addresses |
| tracert google.com | Windows | Network path analysis | Destination reached in 9 hops using IPv6 |
| arp -a | Windows | ARP cache inspection | Displayed IPv4-to-MAC mappings |
| route print | Windows | Routing table inspection | Default route identified through 192.168.1.1 |
| ip addr | Linux | Network configuration | Identified eth0, IPv4 address and subnet |
| ip route | Linux | Routing table inspection | Default gateway identified as 172.31.240.1 |
| ss -tuln | Linux | Network socket inspection | Displayed TCP listening and UDP sockets |
| ping -c 4 8.8.8.8 | Linux | External connectivity | 0% packet loss, 17.928 ms average latency |
| ping -c 4 google.com | Linux | Name resolution and connectivity | 0% packet loss, 15.227 ms average latency |

## Routing Analysis

The Windows default route was identified as:

- Destination: 0.0.0.0
- Netmask: 0.0.0.0
- Gateway: 192.168.1.1
- Interface: 192.168.1.19
- Metric: 25

The Linux default route was identified as:

- Gateway: 172.31.240.1
- Interface: eth0
- Connected network: 172.31.240.0/20

The Windows and Linux environments use different subnets, consistent with virtualized networking.

## Key Observations

- DHCP successfully provided Windows network configuration.
- The physical default gateway was reachable.
- External IPv4 connectivity was successful in both environments.
- DNS resolution returned IPv4 and IPv6 addresses.
- The DNS server appeared as Unknown in nslookup, but resolution succeeded.
- Intermediate traceroute hops timed out, but the final destination was reached.
- Windows displayed multiple physical and virtual network interfaces.
- Linux displayed TCP listening and UDP sockets.
- No packet loss was observed during the connectivity tests.

## Troubleshooting Scenario

**Simulated problem:** An employee reports that websites are unavailable.

Proposed troubleshooting procedure:

1. Verify the physical or wireless network connection.
2. Inspect IP configuration and DHCP status.
3. Verify subnet mask and default gateway.
4. Test default gateway connectivity.
5. Test external IP connectivity.
6. Test DNS resolution.
7. Analyze the network path using traceroute.
8. Inspect routing tables and network sockets.
9. Document the findings and escalate unresolved issues.

## Conclusion

This home lab demonstrated foundational network diagnostic techniques in Windows and Linux environments.

I practiced identifying IP configurations, analyzing routing tables, verifying DNS resolution, inspecting network sockets, measuring latency and checking packet loss.

All performed connectivity tests were successful. The simulated troubleshooting scenario provides a structured approach for diagnosing future network connectivity problems.

These skills are relevant to entry-level NOC, IT Operations, Help Desk, IT Support and SOC Analyst positions.

## Skills Demonstrated

- TCP/IP networking
- IPv4 addressing and subnetting
- DHCP and DNS
- Windows network administration
- Linux networking
- Routing table analysis
- ARP cache inspection
- ICMP connectivity testing
- TCP and UDP socket inspection
- Network troubleshooting
- Technical documentation
