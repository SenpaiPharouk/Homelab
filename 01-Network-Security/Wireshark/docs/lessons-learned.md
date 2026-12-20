# Lessons Learned

## Technical
- Start the capture before the traffic. My first Telnet attempt showed
  "No Packets" because I started capturing after logging in.
- One capture can hold several sessions. Following the wrong TCP stream
  shows no login.
- Closed vs open is in the flags: SYN/ACK means open, RST means closed.
- Telnet servers echo every character, so "Entire conversation" showed
  doubled letters until I selected one direction.
- Background traffic is normal: ICMPv6 router solicitations, ARP and
  NBNS/Browser broadcasts appeared on their own.
- Quote the Displayed count in the status bar, not an estimate.

## My mistakes
| Mistake | Fix |
|---|---|
| Pasted instruction text into the filter bar (bar turned red) | One filter at a time, wait for green |
| Open and closed screenshots had swapped names | Check the filter shown in each screenshot |
| First Telnet screenshot did not show the password | Use Follow > TCP Stream |
| Backspaced a typo during Telnet login | Restart the session instead |
| Ran the Nmap scan three times in one capture | One scan per capture file |
| Left captures in the temporary folder and lost them | Save with File > Save As, or use tshark -w |
| tshark could not write to my folder (permission denied) | Fix folder permissions, then rerun |
| Looked for screenshots in the wrong folder | They were in Pictures/Screenshots |

## Next
- Re-record clean captures with tshark
- Capture the same logins over SSH and HTTPS to compare
- Build an I/O Graph of the scan
