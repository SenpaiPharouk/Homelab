# Network Traffic Analysis — Security Findings

## 1. Project Overview

This assessment analyses network traffic within an isolated VirtualBox cybersecurity laboratory using Wireshark.

The objective was to understand network communication, identify potentially insecure protocols, observe reconnaissance activity, and document security weaknesses from a defensive security perspective.

## 2. Assessment Scope

| Component | Details |
|---|---|
| Analyst machine | Kali Linux |
| Target machine | Metasploitable 2 |
| Analyst IP | 192.168.100.10 |
| Target IP | 192.168.100.20 |
| Network | Isolated VirtualBox Internal Network |
| Analysis tool | Wireshark 4.6.6 |

All testing was conducted on systems owned and controlled by me.

## 3. Key Security Findings

### Finding 1: Network Port Scanning Activity

**Observation:**

Nmap SYN scan traffic was identified in the packet capture.

The probes contained TCP SYN flags without ACK flags and targeted multiple ports within a short period.

**Security implication:**

Port scanning can indicate reconnaissance activity preceding an attempted intrusion.

**Recommended detection:**

- Monitor repeated connection attempts from individual source addresses.
- Identify connections targeting numerous destination ports.
- Correlate scanning activity with firewall and endpoint logs.

### Finding 2: Unencrypted FTP Authentication

**Observation:**

FTP authentication traffic was visible in packet captures.

The USER and PASS commands could be inspected through the TCP stream.

**Risk:** High

**Security implication:**

Unencrypted FTP can expose authentication information to anyone able to capture the relevant network traffic.

**Recommended remediation:**

- Replace FTP with SFTP or another appropriately secured file transfer solution.
- Disable unnecessary FTP services.
- Use strong authentication and restrict access.

### Finding 3: Unencrypted Telnet Communication

**Observation:**

Telnet session data was readable within the captured TCP stream.

Individual keystrokes and authentication information could be inspected.

**Risk:** High

**Security implication:**

Telnet does not provide encryption, exposing credentials and session information to network interception.

**Recommended remediation:**

- Replace Telnet with SSH.
- Disable unnecessary Telnet services.
- Restrict administrative access.

### Finding 4: HTTP Authentication Without TLS

**Observation:**

A DVWA login request was captured using HTTP POST.

The request used application/x-www-form-urlencoded and was transmitted without TLS encryption.

**Risk:** High

**Security implication:**

Credentials submitted through an unencrypted HTTP connection can be exposed to network observers.

**Recommended remediation:**

- Enforce HTTPS.
- Configure valid TLS certificates.
- Redirect HTTP requests to HTTPS.
- Apply secure cookie settings.

### Finding 5: Open and Closed Port Responses

**Observation:**

During the scan of TCP ports 1–1000:

- 12 ports responded as open.
- 988 ports responded as closed.
- No filtered ports were reported by Nmap.

Open ports responded with SYN/ACK packets, while closed ports returned TCP RST responses.

**Security implication:**

The target responded to probes across the tested port range. This does not independently establish whether a firewall was present elsewhere in the network path.

**Recommended remediation:**

- Restrict unnecessary exposed services.
- Apply host-based firewall rules.
- Monitor unexpected connection attempts.

### Finding 6: Network Broadcast Information

**Observation:**

Samba Browser announcements and NetBIOS Name Service traffic were observed.

**Security implication:**

Broadcast traffic can expose information about network devices and workgroup configuration.

**Recommended remediation:**

- Disable unnecessary NetBIOS services.
- Restrict broadcast traffic where appropriate.
- Review network segmentation.

## 4. Relationship Between Nmap and Wireshark

The Wireshark investigation complemented my Nmap reconnaissance exercise.

| Nmap observation | Wireshark investigation |
|---|---|
| FTP service detected | FTP authentication inspected |
| Telnet service detected | Telnet session analysed |
| HTTP service detected | HTTP POST request inspected |
| Samba services detected | Network broadcast traffic observed |
| Multiple ports identified | TCP SYN, SYN/ACK and RST responses analysed |

This demonstrates how network reconnaissance findings can be investigated further through packet-level analysis.

## 5. Limitations

- Testing was limited to one intentionally vulnerable target.
- The investigation was conducted in an isolated virtual environment.
- Original PCAP files were lost and are being recreated.
- No encrypted SSH versus Telnet comparison has been completed.
- No enterprise SIEM correlation was performed.
- Findings reflect the observed lab environment and should not be generalised to other networks.

## 6. Future Improvements

- Recreate and preserve packet captures.
- Compare encrypted and unencrypted authentication traffic.
- Investigate suspicious network activity using Wazuh.
- Develop detection rules for network reconnaissance.
- Correlate packet observations with system logs.

## 7. Conclusion

This project strengthened my understanding of network protocols, TCP communication, reconnaissance activity, and insecure authentication mechanisms.

It also demonstrated how packet analysis can support defensive security investigations by providing visibility into network behaviour.

The exercises form part of my ongoing development towards a career in Security Operations and Cybersecurity Analysis.

---

**Tools:** Wireshark, Nmap, Kali Linux, Metasploitable 2.

**Environment:** Authorised isolated cybersecurity laboratory.
