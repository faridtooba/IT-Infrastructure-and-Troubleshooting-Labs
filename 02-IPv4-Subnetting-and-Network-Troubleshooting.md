# Lab 02: IPv4 Subnetting and Network Troubleshooting

## Objective

Develop practical skills in IPv4 addressing, subnet calculations, network configuration, fault identification and structured troubleshooting in Windows and Linux environments.

## Tools

- Windows 11
- Windows PowerShell
- Linux Terminal
- Linux network namespaces
- Virtual Ethernet interfaces

## 1. Subnet Analysis

| Parameter | Windows environment | Linux environment |
|---|---|---|
| IPv4 address | 192.168.1.19 | 172.31.252.231 |
| CIDR | /24 | /20 |
| Subnet mask | 255.255.255.0 | 255.255.240.0 |
| Network address | 192.168.1.0 | 172.31.240.0 |
| Broadcast address | 192.168.1.255 | 172.31.255.255 |
| First usable host | 192.168.1.1 | 172.31.240.1 |
| Last usable host | 192.168.1.254 | 172.31.255.254 |
| Usable host addresses | 254 | 4094 |

These configurations are based on the network information collected during Lab 01.

## 2. Subnet Calculation Exercises

| IPv4 address | Network address | Broadcast address | Usable hosts |
|---|---|---|---|
| 192.168.10.45/27 | 192.168.10.32 | 192.168.10.63 | 30 |
| 10.0.5.130/25 | 10.0.5.128 | 10.0.5.255 | 126 |
| 192.168.20.100/28 | 192.168.20.96 | 192.168.20.111 | 14 |
| 172.20.75.10/20 | 172.20.64.0 | 172.20.79.255 | 4094 |
| 10.10.45.200/19 | 10.10.32.0 | 10.10.63.255 | 8190 |

The table contains the corrected subnet calculations after reviewing the exercises.

## 3. Diagnostic Commands

| Command | Environment | Purpose |
|---|---|---|
| ipconfig /all | Windows | Inspect network configuration |
| Get-NetIPAddress | PowerShell | Inspect IP addresses and prefix lengths |
| Get-NetIPConfiguration | PowerShell | Inspect interface configuration |
| Get-NetRoute | PowerShell | Inspect routing information |
| ip addr | Linux | Inspect IP addresses and subnet masks |
| ip route | Linux | Inspect routing tables |
| ip link | Linux | Inspect interface status |
| ip neigh | Linux | Inspect neighbor information |
| ping | Windows/Linux | Verify network connectivity |

## 4. Proposed Isolated Network Lab

Two Linux network namespaces represent two computers connected through virtual Ethernet interfaces.

| Parameter | PC1 | PC2 |
|---|---|---|
| Namespace | pc1 | pc2 |
| IPv4 address | 192.168.50.10 | 192.168.50.20 |
| CIDR | /24 | /24 |
| Subnet mask | 255.255.255.0 | 255.255.255.0 |
| Interface | veth1 | veth2 |
| Network | 192.168.50.0 | 192.168.50.0 |

## 5. Troubleshooting Scenarios

### Incident 001 — Incorrect IP Address

- Symptom: Two directly connected computers cannot communicate.
- Root cause: PC2 has an IP address belonging to a different subnet.
- Investigation: Inspect IP configuration and routing tables.
- Proposed resolution: Assign PC2 the correct IP address.
- Verification: Test bidirectional connectivity using ping.
- Execution status: Not yet documented.

### Incident 002 — Incorrect Subnet Mask

- Symptom: Communication fails between two computers despite apparently similar IP addresses.
- Root cause: Inconsistent subnet masks.
- Investigation: Compare IP addresses, prefix lengths and connected routes.
- Proposed resolution: Configure both computers with the intended /24 prefix.
- Verification: Confirm the updated configuration and test connectivity.
- Execution status: Not yet documented.

### Incident 003 — Disabled Network Interface

- Symptom: Network connectivity is unavailable.
- Root cause: A network interface is administratively disabled.
- Investigation: Inspect interface status using ip link.
- Proposed resolution: Enable the affected interface.
- Verification: Confirm interface status and test connectivity.
- Execution status: Not yet documented.

## 6. Independent Troubleshooting Assessment

### Scenario

PC1: 192.168.50.10/26

PC2: 192.168.50.20/28

Both computers are directly connected without a router.

### Root Cause Analysis

PC1 belongs to 192.168.50.0/26, while PC2 belongs to 192.168.50.16/28.

PC1 considers PC2 local, but PC2 considers PC1 outside its subnet.

### Investigation

- Use ping to identify connectivity problems.
- Use ip addr to inspect subnet configurations.
- Use ip route to inspect connected routes.
- Use ip link to verify interface status.

### Proposed Resolution

Configure both computers with the intended /24 prefix.

- PC1: 192.168.50.10/24
- PC2: 192.168.50.20/24

### Verification

Test connectivity in both directions and verify the corrected network configuration.

## 7. Troubleshooting Methodology

1. Identify the problem.
2. Investigate the root cause.
3. Apply the appropriate solution.
4. Verify functionality.
5. Document the incident.

## Conclusion

This exercise strengthened my understanding of IPv4 addressing, subnet masks, CIDR notation, network boundaries and structured network troubleshooting.

I practiced subnet calculations and analyzed simulated connectivity incidents involving incorrect IP addresses, inconsistent subnet masks and disabled network interfaces.

## Skills Demonstrated

- IPv4 addressing
- CIDR notation
- Subnet calculations
- Network and broadcast address identification
- Network configuration analysis
- Routing table interpretation
- Root cause analysis
- Network troubleshooting methodology
- Technical documentation
