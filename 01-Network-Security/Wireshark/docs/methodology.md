# Methodology

## Setup
Wireshark on Kali, capturing on `eth0` (the 192.168.100.0/24 lab network).
Rules for every stage:
- Start the capture before generating the traffic.
- Save each capture as `NN-name.pcapng`.
- Capture only lab traffic.

Command-line capture that writes straight to a file:

    sudo tshark -i eth0 -f "host 192.168.100.20" -w NN-name.pcapng

## Stage 1: ICMP
    ping -c 5 192.168.100.20
Filter `icmp`. Expect 5 requests, 5 replies, TTL 64.

## Stage 2: TCP handshake
    curl http://192.168.100.20
Filter `tcp.port == 80`. Expect SYN, SYN/ACK, ACK, HTTP GET, 200 OK, FIN.

## Stage 3: Nmap SYN scan
    nmap -sS -p 1-1000 192.168.100.20
Filter `tcp.flags.syn == 1 && tcp.flags.ack == 0`. Compare one scan probe
with the `curl` SYN: packet size, window size, port order.

## Stage 4: Open vs closed ports
Same capture, one filter at a time:

| Filter | Shows |
|---|---|
| `tcp.flags.syn == 1 && tcp.flags.ack == 1` | Open ports answering |
| `tcp.flags.reset == 1` | Closed ports answering |

Run the scan once per capture file so counts are not mixed. Read the
Displayed count in the status bar.

## Stage 5: Telnet
    telnet 192.168.100.20
Log in as `msfadmin`, run `whoami`, then `exit`. Filter by the session's port.
Right-click a packet, Follow > TCP Stream, and select one direction to remove
the echoed characters.

## Stage 6: FTP
    ftp 192.168.100.20
Log in as `msfadmin`, then `quit`. Filter `ftp`. Follow the TCP stream.

## Stage 7: Web login
Open `http://192.168.100.20/dvwa/` in Firefox and log in with the DVWA
defaults. Filter `http.request.method == "POST"`. Expand
HTML Form URL Encoded in the details pane.
