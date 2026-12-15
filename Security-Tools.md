# Security Tools

## 1. Introduction
Security tools help cybersecurity professionals analyze networks, monitor traffic, and identify potential vulnerabilities.

## 2. Nmap
Nmap is a network scanning tool used to discover hosts and identify open ports and services.

Common uses:
- Host discovery
- Port scanning
- Service detection

## 3. Wireshark
Wireshark is a network protocol analyzer used to capture and inspect network traffic.

Common uses:
- Packet analysis
- Network troubleshooting
- Protocol inspection

## 4. Burp Suite
Burp Suite is a web application security testing platform.

Common uses:
- Intercepting HTTP requests
- Inspecting web traffic
- Testing web application security

## 5. OWASP ZAP
OWASP ZAP (Zed Attack Proxy) is an open-source tool for finding security issues in web applications.

Common uses:
- Passive scanning
- Web application testing
- Identifying potential vulnerabilities

## 6. Conclusion
These tools help security professionals understand network activity and assess systems for security weaknesses.

**Safety Note:** Use these tools only on systems you own or have explicit permission to test.

## 7. Wireshark and TShark Practical

- Installed Wireshark 4.6.4 and TShark.
- Listed available network interfaces using `sudo tshark -D`.
- Selected the loopback interface (`lo`) for packet capture.
- Generated ICMP traffic using `ping -c 4 127.0.0.1`.
- Captured and analyzed localhost traffic using TShark.
- Result: Successfully captured 8 ICMP packets (4 Echo Requests and 4 Echo Replies).
- Command used: `sudo tshark -i lo -f icmp -a duration:10`
