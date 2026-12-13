# Codomax Module 02 - Lab Report

## 1. Environment
- Operating System: Ubuntu 26.04.1 LTS
- Environment: Windows 11 WSL2
- Linux Username: adarshubuntu

## 2. Linux Practical
- Practiced basic Linux commands.
- Created, copied, renamed and deleted files.
- Practiced file permissions using chmod.
- Checked system memory, disk usage and user groups.

## 3. Networking Practical
- IP Address: 192.168.39.218
- Default Gateway: 192.168.32.1
- Network Interface: eth0
- Internet Connectivity: Successful
- Ping Result: 4 packets received, 0% packet loss.

## 4. Reconnaissance Practical
- Checked listening ports using ss -tuln.
- Identified running network interfaces.
- Installed Nmap 7.98.
- Performed TCP SYN scan on localhost (127.0.0.1).
- Result: Host was up; 1000 default TCP ports were closed.
- Saved scan output in nmap-report.txt.

## 5. Conclusion
Practiced Linux system administration, networking basics and introductory network reconnaissance using authorized localhost testing.

## 6. UDP Scan
- Performed UDP scan on localhost (127.0.0.1).
- Command: sudo nmap -sU --top-ports 20 127.0.0.1
- Result: All 20 scanned UDP ports were closed.
- Scan completed successfully in 0.21 seconds.
