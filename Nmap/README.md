# Network Reconnaissance with Nmap

## Project Overview

This project documents practical network reconnaissance and service enumeration exercises conducted within my isolated cybersecurity homelab.

The objective was to identify active hosts, discover exposed ports, identify running services, and understand the security implications of network reconnaissance.

## Lab Environment

| Component | Details |
|---|---|
| Assessment machine | Kali Linux |
| Target machine | Metasploitable 2 |
| Assessment IP | 192.168.100.10 |
| Target IP | 192.168.100.20 |
| Tool | Nmap |
| Environment | Oracle VirtualBox |

## Tools and Techniques

- Host discovery
- TCP port scanning
- Full port scanning
- Service and version detection
- Nmap Scripting Engine (NSE)
- Scan output analysis

## Practical Exercises

| Exercise | Description |
|---|---|
| Host Discovery | Identifying active hosts |
| Port Scanning | Identifying open and closed ports |
| Service Detection | Identifying services and versions |
| NSE Scanning | Performing selected vulnerability checks |
| Results Analysis | Reviewing scan output and documenting findings |

## Evidence and Reports

- [Scan Results](Scans/)
- [Findings Table](report/findings-table.md)
- [Lab Setup](doc/lab-setup.md)
- [Lessons Learned](doc/lessons-learned.md)
- [Screenshots](screenshots/)

## Security Relevance

Network reconnaissance helps security professionals understand exposed services and potential attack surfaces.

From a defensive security perspective, the findings can support:

- Asset discovery.
- Exposure assessment.
- Identification of unnecessary services.
- Attack surface management.
- Security monitoring and investigation.

## Conclusion

This project improved my understanding of network discovery, port scanning, service enumeration, and the interpretation of network security findings.

All activities were conducted against systems within my own authorised laboratory environment.

**Tools:** Nmap, Kali Linux, Metasploitable 2, Oracle VirtualBox.

**Focus:** Network Security | Reconnaissance | Cybersecurity
