# Cybersecurity Homelab

A hands-on cybersecurity lab built with **Ubuntu, Oracle VirtualBox, Kali Linux, and Metasploitable 2**. This repository documents practical exercises, evidence, findings, and remediation recommendations as I develop skills relevant to security operations and cybersecurity analysis.

> **Lab scope:** All scanning and exploitation documented here was performed against my own deliberately vulnerable Metasploitable 2 virtual machine on an isolated VirtualBox internal network. No third-party systems were tested.

## Objectives

- Build and maintain an isolated virtual lab.
- Practise network discovery, port scanning, and service enumeration.
- Capture and analyse network traffic.
- Identify and validate vulnerabilities in a controlled environment.
- Document technical evidence, limitations, risk, and remediation.
- Develop the investigation and reporting habits used in security operations.

## Lab Environment

| Component | Configuration |
|---|---|
| Host OS | Ubuntu Linux |
| Hypervisor | Oracle VirtualBox |
| Assessment VM | Kali Linux |
| Target VM | Metasploitable 2 |
| Virtual network | Internal Network: `pmat-internalnetwork` |
| Kali lab address | `192.168.100.10/24` |
| Metasploitable lab address | `192.168.100.20/24` |

The target network is isolated from my home network and the internet during testing. Kali was temporarily connected to NAT only after testing to upload project files; no scans were run while that adapter was enabled.

See [lab network configuration](network/network-configuration.md) and [virtual machine notes](virtual-machines/virtual-machines.md).

## Projects

### 1. Network reconnaissance — Nmap

**Objective:** Discover the lab target, identify exposed ports and services, and record potential security issues.

Work includes host discovery, default and full TCP port scans, service/version detection, and selected NSE checks.

- [Nmap findings table](Nmap/report/findings-table.md)
- [Lab setup and addressing](Nmap/doc/lab-setup.md)
- [Lessons learned and limitations](Nmap/doc/lessons-learned.md)
- [Nmap scan evidence](Nmap/Scans/)
- [Nmap screenshots](Nmap/screenshots/)

### 2. Network traffic analysis — Wireshark

**Objective:** Inspect traffic generated in the lab and understand what network activity reveals to a defender.

Work includes TCP communication, scan traffic, FTP and Telnet plaintext authentication, HTTP form submissions, and local network broadcasts.

- [Wireshark project overview](Wireshark/README.md)
- [Traffic analysis findings](Wireshark/report/findings.md)
- [Capture files](Wireshark/captures/)
- [Screenshots](Wireshark/screenshots/)

**Evidence limitation:** The original packet captures were lost before being saved. The findings document identifies this limitation; packet-level evidence is being re-recorded. I will not present missing captures as available evidence.

### 3. Controlled exploitation — Metasploit

**Objective:** Validate a known vulnerability on the intentionally vulnerable lab target and document its impact and remediation.

The exercise investigated the vsftpd 2.3.4 backdoor (CVE-2011-2523) on Metasploitable 2.

- [Exploitation project overview](Exploitation/README.md)
- [Exploitation findings and remediation](Exploitation/report/findings.md)

## Repository Structure

```text
.
├── Nmap/
│   ├── Scans/
│   ├── doc/
│   ├── report/
│   └── screenshots/
├── Wireshark/
│   ├── captures/
│   ├── docs/
│   ├── report/
│   └── screenshots/
├── Exploitation/
│   ├── docs/
│   ├── media/
│   └── report/
├── network/
├── virtual-machines/
├── screenshots/
└── README.md
```

## Tools and Technologies

| Area | Tools |
|---|---|
| Virtualisation | Oracle VirtualBox |
| Operating systems | Ubuntu, Kali Linux, Metasploitable 2 |
| Network reconnaissance | Nmap |
| Traffic analysis | Wireshark |
| Exploitation validation | Metasploit |
| Documentation and version control | Markdown, Git, GitHub |

Tools such as **Burp Suite, Nessus, Wazuh, and Splunk** are part of my learning roadmap; they are not represented here as completed projects.

## What I Am Learning Next

- Web application security testing with Burp Suite.
- Vulnerability assessment and prioritisation.
- Windows and Active Directory fundamentals.
- SIEM monitoring and alert investigation with Wazuh.
- Incident documentation and response workflows.

## How I Document Each Exercise

Where applicable, each project records:

1. Objective and authorised scope.
2. Lab environment and tools.
3. Methodology and commands.
4. Evidence and observations.
5. Findings, severity rationale, and limitations.
6. Recommended remediation and lessons learned.

## Disclaimer

This repository is for education and defensive security learning. Only systems I own or have explicit permission to test are in scope. Do not use the techniques documented here against unauthorised systems.

---

**GitHub:** [@SenpaiPharouk](https://github.com/SenpaiPharouk)

*Learning by doing. Building practical security skills one lab at a time.*
