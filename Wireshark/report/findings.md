# Findings

Scope: authorized captures on my own isolated lab (192.168.100.10 and
192.168.100.20). Risk ratings are my own assessment.

| # | Finding | Evidence | Risk | Fix |
|---|---|---|---|---|
| 1 | A port scan has a recognizable signature | Scan SYNs were 58 bytes with window 1024, sent to ports in random order within milliseconds. A normal `curl` SYN was 74 bytes with window 64240. | Info (detection) | Alert on one source sending SYNs to many ports quickly |
| 2 | No firewall in front of the target | In ports 1-1000, 988 closed ports answered RST and none were filtered. 12 open ports answered SYN/ACK. | High | Host firewall with default-deny |
| 3 | FTP credentials in plain text | USER and PASS commands readable in the packet list and TCP stream. Banner: vsFTPd 2.3.4. | Critical (the Nmap vsftpd 2.3.4 backdoor script result, CVE-2011-2523, applies to this version) | Upgrade or remove FTP, use SFTP or FTPS |
| 4 | Telnet credentials in plain text | Each keystroke sent as its own 1-byte packet. Login readable in the TCP stream. | High | Replace with SSH |
| 5 | Web login sent over HTTP | `POST /dvwa/login.php`, `application/x-www-form-urlencoded`, no TLS. | High | Enforce HTTPS |
| 6 | Host broadcasts its identity | Samba Browser host announcement to 192.168.100.255 and NBNS queries for WORKGROUP, unprompted. | Low | Disable NetBIOS browsing where not needed |

## Link to the Nmap report
| Nmap finding | Wireshark confirmation |
|---|---|
| Port 21 open, vsftpd 2.3.4 | Banner and login visible in the FTP capture |
| Port 23 open, Linux telnetd | Login readable in the Telnet capture |
| Port 80 open, Apache 2.2.8 | HTTP form submitted unencrypted |
| Ports 139 and 445, Samba | Broadcast announcements captured |

## Note on counts
The Nmap default scan reported 23 open ports because it checks the 1,000
most common ports, which include ports above 1000 (for example 3306, 5900
and 8180). The Wireshark exercise used `-p 1-1000`, the first 1,000 ports,
which had 12 open. Both numbers are correct.

## Limits
- One target and one capture host
- No comparison with encrypted traffic yet (SSH, HTTPS)
- Observation only, nothing was exploited
- Original captures were lost before saving and are being re-recorded, so
  packet-level numbers are not quoted in this report
