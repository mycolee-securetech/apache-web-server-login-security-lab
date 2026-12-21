# Exercise 4: HTTP vs HTTPS Traffic Analysis and Security Comparison

## 1. Introduction

In this exercise, I compared HTTP and HTTPS network traffic using Wireshark.

The objective was to understand the security differences between HTTP and HTTPS by examining how data is transmitted between a web browser and an Apache web server.

I focused on identifying readable HTTP traffic and encrypted HTTPS application data.

## 2. Lab Environment

- **Operating System:** Kali Linux
- **Web Server:** Apache 2.4.72
- **Network Analysis Tool:** Wireshark
- **Browser:** Firefox
- **Web Server IP Address:** `10.0.2.15`
- **HTTP URL:** `http://10.0.2.15`
- **HTTPS URL:** `https://10.0.2.15`

## 3. HTTP Traffic Analysis

I accessed the Apache web server using HTTP:

`http://10.0.2.15`

I opened Wireshark and captured the network traffic generated while accessing the webpage.

I applied the following display filter:

```text
http
```

The capture showed an HTTP GET request and an HTTP response with status code:

`HTTP/1.1 200 OK`

I used the Follow TCP Stream feature to inspect the communication.

The HTTP request, response headers and returned webpage HTML were visible in readable text.

This demonstrated that HTTP does not encrypt application data during transmission.

### Screenshot 1: HTTP Follow TCP Stream Comparison

![HTTP Follow TCP Stream Comparison](../screenshots/22-http-follow-tcp-stream-comparison.png)

## 4. HTTPS Traffic Analysis

Next, I accessed the Apache web server using HTTPS:

`https://10.0.2.15`

I used Wireshark to capture the HTTPS traffic and applied the following display filter:

```text
tls
```

The capture displayed TLS communication, including encrypted Application Data.

Unlike the HTTP capture, the HTTPS application payload was not directly readable as webpage HTML. Instead, Wireshark displayed encrypted hexadecimal data.

This demonstrated how HTTPS uses TLS encryption to protect application content during transmission.

### Screenshot 2: HTTPS Encrypted Traffic Comparison

![HTTPS Encrypted Traffic Comparison](../screenshots/23-https-encrypted-traffic-comparison.png)

## 5. HTTP vs HTTPS Comparison

The following table summarizes the observations from the practical exercise.

| Feature | HTTP | HTTPS |
|---|---|---|
| Encryption | Not encrypted | Uses TLS encryption |
| Default Port | 80 | 443 |
| Data Visibility | Application content can be readable | Application content is encrypted |
| Security | Does not provide transport encryption | Provides encryption and integrity protection |
| Certificate | Not required | Uses digital certificates for authentication |

## 6. Key Observations

During the comparison, I observed that:

1. HTTP requests and responses were visible in readable text in Wireshark.
2. The HTTP response included the status code `200 OK`.
3. Follow TCP Stream displayed the HTTP headers and webpage HTML.
4. HTTPS traffic contained TLS Application Data.
5. HTTPS application content appeared encrypted rather than readable.
6. TLS protects application data in transit, although some connection metadata can still be visible.

## 7. Security Lessons Learned

This exercise helped me understand why HTTPS is important for web security.

HTTP does not encrypt communication, making application content vulnerable to interception when transmitted over an untrusted network.

HTTPS uses TLS to encrypt application data and protect communication integrity. Proper certificate validation also helps clients authenticate the server they are communicating with.

As a cybersecurity student training towards a SOC Analyst role, understanding these differences is useful when investigating network traffic and identifying potentially insecure communication.

## 8. Conclusion

I successfully compared HTTP and HTTPS traffic using Wireshark.

The HTTP capture revealed readable request and response information, while the HTTPS capture showed encrypted TLS Application Data.

This practical exercise strengthened my understanding of network traffic analysis, web communication security, and the importance of encryption in protecting data in transit.

## 9. Project Information

**Project:** Apache Web Server, SSL/TLS Configuration and Wireshark Traffic Analysis

**Portfolio:** Mycolee SecureTech

**Role:** Cybersecurity Student | SOC Analyst in Training
