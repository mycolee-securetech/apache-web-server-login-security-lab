# Apache Web Server, Login Security, SSL/TLS Configuration and Wireshark Traffic Analysis

## Project Overview

This project demonstrates the practical setup of an Apache web server, a simple login application, SSL/TLS configuration, HTTPS testing, and network traffic analysis using Wireshark.

The project explores the security differences between HTTP and HTTPS and demonstrates how TLS encryption protects application data during transmission.

## Project Objectives

- Install and configure an Apache web server.
- Create and test a simple login application.
- Capture and analyse HTTP traffic using Wireshark.
- Generate and configure a self-signed SSL certificate.
- Enable HTTPS on Apache.
- Inspect TLS handshakes and encrypted application data.
- Compare HTTP and HTTPS traffic from a security perspective.

## Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Web Server | Apache HTTP Server 2.4.72 |
| Network Analysis Tool | Wireshark |
| Encryption Tool | OpenSSL |
| Browser | Mozilla Firefox |
| Server IP | 10.0.2.15 |
| HTTPS Protocol | TLS 1.3 |

## Practical Exercises

### Exercise 1: Apache Web Server and Login Application

- Installed and configured Apache.
- Verified the Apache default webpage.
- Created a simple login application using HTML, CSS and JavaScript.
- Tested successful and unsuccessful login attempts.

Documentation: `documentation/01-apache-and-login-application.md`

### Exercise 2: HTTP Traffic Analysis

- Captured HTTP traffic using Wireshark.
- Applied the HTTP display filter.
- Inspected HTTP GET requests.
- Identified HTTP 200 OK responses.
- Used Follow TCP Stream to inspect readable HTTP communication.

Documentation: `documentation/02-http-traffic-analysis.md`

### Exercise 3: SSL/TLS Configuration and HTTPS Testing

- Generated a self-signed SSL certificate using OpenSSL.
- Configured Apache to use the certificate and private key.
- Enabled the Apache SSL module and HTTPS virtual host.
- Tested HTTPS access using Firefox.
- Analysed TLS Client Hello and Server Hello packets.
- Identified the negotiated TLS 1.3 version.
- Identified the cipher suite `TLS_AES_128_GCM_SHA256`.
- Inspected encrypted Application Data using Wireshark.

Documentation: `documentation/03-ssl-tls-configuration.md`

### Exercise 4: HTTP vs HTTPS Traffic Analysis and Security Comparison

- Captured HTTP traffic and inspected readable communication.
- Used Follow TCP Stream to examine HTTP requests and responses.
- Captured HTTPS traffic.
- Inspected TLS Application Data.
- Compared encrypted and unencrypted network communication.

Documentation: `documentation/04-https-analysis-and-comparison.md`

## Key Findings

| Area | Observation |
|---|---|
| HTTP | Application content was readable in the packet capture. |
| HTTPS | Application data was protected using TLS encryption. |
| TLS Version | TLS 1.3 was negotiated. |
| Cipher Suite | TLS_AES_128_GCM_SHA256 |
| Wireshark | Successfully identified HTTP and TLS traffic. |

## Tools and Technologies

- Kali Linux
- Apache HTTP Server
- OpenSSL
- Wireshark
- Mozilla Firefox
- HTML, CSS and JavaScript
- Oracle VirtualBox

## Security Lessons Learned

1. HTTP does not encrypt application data in transit.
2. HTTPS uses TLS to protect data exchanged between a browser and a web server.
3. Wireshark helps security analysts inspect and understand network traffic.
4. TLS handshakes establish the security parameters used to protect communication.
5. Proper certificate validation is important for establishing trust in HTTPS connections.

## Important Lab Notes

- This project used a self-signed certificate for educational purposes.
- The certificate is not intended for production websites.
- The login application is a demonstration and does not implement production-grade authentication.
- All practical activities were performed in a virtual lab environment.

## Project Structure

```text
apache-web-server-login-security-lab/
│
├── README.md
│
├── screenshots/
│
└── documentation/
    ├── 01-apache-and-login-application.md
    ├── 02-http-traffic-analysis.md
    ├── 03-ssl-tls-configuration.md
    └── 04-https-analysis-and-comparison.md
```

## Author

**Mycolee SecureTech**

Cybersecurity Student | SOC Analyst in Training

GitHub: https://github.com/mycolee-securetech

LinkedIn: https://www.linkedin.com/in/abayomi-adehunmeji-499174371/
