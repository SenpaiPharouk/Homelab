# Network Traffic Analysis of a Vulnerable Host (Wireshark)

Companion to my [Nmap assessment](../Nmap). Nmap found the weak services.
Wireshark shows what they look like on the wire.

**Scope:** captures taken only inside my isolated lab, on traffic between two
machines I own. Credentials shown are the public default accounts for
Metasploitable 2 and DVWA.

## Lab
| Machine | Role | IP |
|---|---|---|
| Kali Linux | Attacker / capture host | 192.168.100.10 |
| Metasploitable 2 | Target | 192.168.100.20 |

Network: VirtualBox Internal Network with no route to my home network or the
internet. Captures were taken on `eth0` with Wireshark 4.6.6 and Nmap 7.99.
A temporary NAT adapter (`eth1`) existed on Kali only for uploading files to
GitHub. No capture used it.

## Exercises
| # | Exercise | Command | Display filter |
|---|---|---|---|
| 1 | ICMP | `ping -c 5 192.168.100.20` | `icmp` |
| 2 | TCP handshake | `curl http://192.168.100.20` | `tcp.port == 80` |
| 3 | Nmap SYN scan | `nmap -sS -p 1-1000 192.168.100.20` | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| 4 | Open vs closed ports | same capture | SYN/ACK and RST filters |
| 5 | Telnet login | `telnet 192.168.100.20` | `telnet` |
| 6 | FTP login | `ftp 192.168.100.20` | `ftp` |
| 7 | Web login | Firefox to `/dvwa/` | `http.request.method == "POST"` |

## Key results
- Ping: 5 requests, 5 replies, 0% loss, TTL 64 (Linux).
- Scan of ports 1-1000: Nmap reported 12 open and 988 closed. Open ports
  answered SYN/ACK and closed ports answered RST. No ports were filtered.
- A scan looks different from a normal client: small 58-byte SYNs with
  window size 1024, sent to ports in random order within milliseconds.
- FTP, Telnet and an HTTP login all crossed the network unencrypted.

## Contents
- [report/findings.md](report/findings.md): findings with evidence
- [docs/methodology.md](docs/methodology.md): how to reproduce each stage
- [docs/lessons-learned.md](docs/lessons-learned.md): mistakes and fixes
- [docs/filter-cheatsheet.md](docs/filter-cheatsheet.md): filters I used
- `screenshots/`: evidence screenshots
- `captures/`: raw `.pcapng` files (being re-recorded, see lessons learned)
