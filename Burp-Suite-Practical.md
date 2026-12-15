# Burp Suite Practical

## 1. Objective
To understand HTTP request interception, forwarding and response analysis using Burp Suite Community Edition.

## 2. Tool Used
- Burp Suite Community Edition
- Burp Suite Built-in Browser

## 3. Practical Website
http://example.com

## 4. Procedure
1. Opened Burp Suite Community Edition.
2. Opened Proxy and enabled Intercept.
3. Launched the built-in browser.
4. Visited http://example.com.
5. Intercepted the HTTP GET request.
6. Examined the request details.
7. Forwarded the request to the destination server.
8. Opened HTTP History and examined the server response.

## 5. Request Analysis
- HTTP Method: GET
- Request Path: /
- Host: example.com
- Protocol: HTTP/1.1

## 6. Response Analysis
- Status Code: 200 OK
- Content Type: text/html
- Server: Cloudflare
- Page Title: Example Domain
- Response Length in HTTP History: 895 bytes
- Response Content-Length header: 577 bytes

## 7. Observations
The request was successfully intercepted and forwarded.
The server returned HTTP/1.1 200 OK.
The response contained the Example Domain documentation notice.

## 8. Learning Outcomes
- Understood HTTP request interception.
- Learned to forward intercepted requests.
- Explored Burp Suite HTTP History.
- Examined HTTP response headers and body.
- Understood HTTP status code 200 OK.

## 9. Conclusion
Successfully performed basic HTTP request interception and response analysis using Burp Suite Community Edition on example.com.
