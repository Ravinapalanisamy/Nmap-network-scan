Nmap Network Scanning Project

Objective

To discover active hosts and identify network services using Nmap in my own VirtualBox lab.

Tools Used

- Kali Linux 2025
- Nmap 7.991
- Oracle VirtualBox

1. Host Discovery

Command:
"nmap -sn 10.0.2.0/24"

Result:

- 256 IP addresses scanned.
- 3 hosts found active.

2. Service Scan

Command:
"nmap -sV 127.0.0.1"

Result:

- Target: localhost (127.0.0.1)
- 1000 TCP ports scanned.
- All 1000 scanned ports were closed.
- No open ports were found in this scan.

3. Open Port Demonstration

A temporary Python HTTP server was started on localhost using port 8000.

Command:
"nmap -sV -p 8000 127.0.0.1"

Result:

- Port 8000 was detected as open.
- Python HTTP service was identified.

Conclusion

I learned how to perform host discovery, service detection, identify open ports, and save scan results using Nmap in a local lab environment.
