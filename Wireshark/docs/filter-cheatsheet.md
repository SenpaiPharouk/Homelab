# Filters Used

| Filter | Shows |
|---|---|
| `icmp` | Ping requests and replies |
| `arp` | Address resolution |
| `ip.addr == 192.168.100.20` | All traffic to or from the target |
| `tcp.port == 80` | Web traffic |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | New connection attempts (scan probes) |
| `tcp.flags.syn == 1 && tcp.flags.ack == 1` | Open-port replies |
| `tcp.flags.reset == 1` | Closed ports and abrupt ends |
| `ftp` | FTP commands and replies |
| `ftp.request.command == "USER" \|\| ftp.request.command == "PASS"` | FTP login only |
| `telnet` | Telnet traffic |
| `http.request.method == "POST"` | Form submissions |
| `tcp.analysis.retransmission` | Lost or repeated packets |

Tools: right-click a packet, Follow > TCP Stream (Ctrl+Alt+Shift+T).
Statistics > Conversations, I/O Graph and Protocol Hierarchy.
