# OWASP ZAP Practical – Local Security Testing

## 1. Objective
The objective of this practical was to understand and perform basic web application security testing using OWASP ZAP (Zed Attack Proxy) on a locally hosted test website. The exercise helped in identifying common security configuration issues and understanding automated web application scanning.

## 2. Tools and Technologies Used
- Operating System: Ubuntu 26.04.1 LTS (WSL2 on Windows 11)
- Security Tool: OWASP ZAP 2.17.1
- Programming Language: Python 3
- Web Server: Python HTTP Server
- Testing Interface: ZAP API
- Target Website: http://127.0.0.1:8000

## 3. Lab Environment
A simple HTML test website was created for authorized security testing. The website contained a heading, a descriptive paragraph and a GET search form.

The local Python HTTP server hosted the website on 127.0.0.1 at port 8000. OWASP ZAP was configured to run in daemon mode on 127.0.0.1 at port 8080.

All scanning activities were restricted to the locally created test website.

## 4. Practical Steps Performed

### Step 1: OWASP ZAP Installation
OWASP ZAP version 2.17.1 was installed in the Ubuntu environment. Since the WSL environment did not support launching the graphical interface, ZAP was started in daemon mode.

### Step 2: Local Website Creation
A simple HTML webpage was created with a search form. The Python HTTP server was started using the following command:

`python3 -m http.server 8000 --bind 127.0.0.1`

### Step 3: Website Verification
The local website was checked using:

`curl http://127.0.0.1:8000`

The server returned the expected HTML content successfully.

### Step 4: ZAP Spider Scan
The ZAP Spider tool was used to discover the pages and resources available on the local test website.

The scan was initiated through the ZAP API and completed successfully with a reported status of 100%.

### Step 5: Security Alert Analysis
After the spider scan, the ZAP Alerts API was used to retrieve security observations associated with the local website. Duplicate alert entries were grouped to identify unique findings.

## 5. Scan Results

The scan returned 12 alert entries representing 4 unique findings.

| Security Finding | Risk Level |
|---|---|
| Missing Anti-clickjacking Header | Medium |
| Content Security Policy (CSP) Header Not Set | Medium |
| Server Leaks Version Information via Server HTTP Response Header | Low |
| X-Content-Type-Options Header Missing | Low |

### Summary
- Total alert entries: 12
- Unique findings: 4
- Medium-risk findings: 2
- Low-risk findings: 2
- Spider scan completion: 100%

These findings indicate missing or insufficient HTTP security headers and server information disclosure in the practice environment.

## 6. Recommendations

1. Configure the X-Frame-Options header or CSP frame-ancestors directive to help prevent clickjacking.
2. Implement an appropriate Content Security Policy to control permitted content sources.
3. Avoid unnecessarily
