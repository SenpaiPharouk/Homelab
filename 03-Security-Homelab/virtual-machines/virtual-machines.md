# Virtual Machine Environment

This document describes the virtual machines used in the Cybersecurity Homelab, their roles, and how they fit into the lab environment.

## 1. Virtualisation Platform

**Oracle VM VirtualBox** is used to create and manage the virtual machines. It allows the lab to run separate operating systems in a controlled environment.

## 2. Virtual Machines

| Component | Role | Purpose |
|---|---|---|
| Oracle VirtualBox | Virtualisation platform | Hosts and manages the virtual machines. |
| Kali Linux | Attacker machine | Provides tools for network discovery, scanning, traffic analysis, and security testing. |
| Metasploitable 2 | Target machine | An intentionally vulnerable system used for controlled security assessments and exploitation exercises. |

## 3. Lab Network Configuration

Both virtual machines are configured to communicate through a dedicated VirtualBox Internal Network.

| Setting | Configuration |
|---|---|
| Network name | `pmat-internalnetwork` |
| Network type | Internal Network |
| Subnet | `192.168.100.0/24` |
| Kali Linux | `192.168.100.10/24` |
| Metasploitable 2 | `192.168.100.20/24` |

This configuration keeps the lab machines on a private virtual network, separate from the normal home or campus network.

See [Network Configuration](../Network-Configuration/network-configuration.md) for the detailed setup.

## 4. Network Adapter Notes

- Both virtual machines must use the same VirtualBox Internal Network name.
- Static IP addresses are used for communication within the lab.
- Kali may temporarily use NAT when internet access is required for updates or transferring project material.
- Disconnect the temporary NAT adapter before isolated assessment exercises.
- Metasploitable 2 should remain isolated from external networks because it is deliberately vulnerable.

## 5. Connectivity Verification

On Kali Linux:

```bash
ip addr
ip route
ping -c 4 192.168.100.20
```

On Metasploitable 2:

```bash
ifconfig
ping -c 4 192.168.100.10
```

Successful ping responses confirm basic connectivity between the two virtual machines.

## 6. Safety and Scope

Metasploitable 2 is intentionally vulnerable. All scanning and exploitation activities documented in this repository are restricted to the isolated virtual lab and systems for which explicit permission has been granted.

## 7. Related Documentation

- [Network Configuration](../Network-Configuration/network-configuration.md)
- [Nmap Network Reconnaissance](../../01-Network-Security/Nmap/README.md)
- [Wireshark Traffic Analysis](../../01-Network-Security/Wireshark/README.md)
- [Metasploit Exploitation](../../02-Vulnerability-Assessment/Metasploit/README.md)
