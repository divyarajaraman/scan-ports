# Task 1: Scan Local Network for Open Ports

## Objective
Discover open ports on a device in my local network using Nmap, and understand how exposed network services can create security risks.

## Tools Used
- Nmap 7.993 (TCP SYN scan)

## Scope and Permission
The scan was run only on my own device on my own network. No other person's device or public network was scanned.

## Steps Followed
1. Installed Nmap from the official website.
2. Found my IP address using `ipconfig`.
3. Ran a TCP SYN scan and saved the output:
   ```
   nmap -sS -oN task-1 scan_results.txt 
   ```
4. Noted the open and filtered ports from the results.
5. Researched the services running on those ports.
6. Identified the security risks of each open port.

## Scan Summary
- Host status: **up** (latency 0.0008 s)
- Ports scanned: 1000 (Nmap default top 1000)
- Closed ports: 984
- Open ports: 4
- Filtered ports: 12
- Scan time: 2.48 seconds

The full raw output is in [`task-1 scan_results.txt`](task-1 scan_results.txt).

## Open Ports Found

| Port | Service | What it is | Potential risk |
|------|---------|-----------|----------------|
| 135/tcp | msrpc | Microsoft RPC, used by Windows for remote procedure calls | Historically exploited by worms; can leak system information if exposed |
| 139/tcp | netbios-ssn | NetBIOS session service, used for older Windows file sharing | Can expose shared resources and system information; legacy protocol |
| 445/tcp | microsoft-ds | SMB, Windows file and printer sharing | Common attack target (e.g. WannaCry/EternalBlue exploited SMB); risk of unauthorized file access |
| 3306/tcp | mysql | MySQL database server | If reachable by others, attackers can try password guessing or exploit database vulnerabilities |

## Filtered Ports
These ports did not respond as open or closed, which usually means a firewall is blocking or dropping the packets (a good sign):

`25 (smtp), 110 (pop3), 119 (nntp), 143 (imap), 465 (smtps), 548 (afp), 563 (snews), 587 (submission), 800 (mdbs_daemon), 993 (imaps), 995 (pop3s), 1433 (ms-sql-s)`

## Security Analysis
- **SMB (445) and NetBIOS (139)** are the most important findings. They should not be reachable from untrusted networks; the firewall should allow them only on trusted private networks, or they should be disabled if file sharing is not needed.
- **MySQL (3306)** should listen only on `localhost` (`bind-address = 127.0.0.1`) unless remote access is really required, and should use strong passwords.
- **MSRPC (135)** is needed by Windows itself, but should be blocked from outside the local network.
- The many **filtered** ports show that the firewall is blocking common mail-related and database ports.

## How Open Ports Can Be Secured
- Close or disable services that are not needed.
- Use a firewall to allow only required ports.
- Keep the operating system and software updated.
- Use strong passwords and restrict services to trusted IP addresses.
- Prefer encrypted services (SSH instead of Telnet, HTTPS instead of HTTP).

## What I Learned
- How a TCP SYN scan works: Nmap sends a SYN packet; a SYN/ACK reply means the port is open, and an RST reply means it is closed. Nmap does not complete the handshake, so it is called a "half-open" scan.
- The difference between open, closed and filtered ports.
- How to connect a port number to its service and judge its security risk.
- Why attackers perform port scans (reconnaissance) and why defenders should scan their own systems first.

## Files in This Repository
- `README.md` : this report
- `task-1 scan_results.txt` : raw Nmap scan output
- `screenshots/` : screenshots of the scan (add here)
