# Apache Web Server, SSL/TLS Configuration and Wireshark Traffic Analysis

![Apache](https://img.shields.io/badge/Web_Server-Apache-red)
![Kali Linux](https://img.shields.io/badge/OS-Kali_Linux-blue)
![OpenSSL](https://img.shields.io/badge/Security-OpenSSL-green)
![Wireshark](https://img.shields.io/badge/Network_Analysis-Wireshark-blue)
![Status](https://img.shields.io/badge/Project-Completed-success)

## Project Overview

This project demonstrates the installation and configuration of an Apache web server, basic login application testing, SSL/TLS configuration, and network traffic analysis using Wireshark.

The practical exercises were completed in a Kali Linux virtual machine. I investigated how web communication works over HTTP and HTTPS, configured Apache to support encrypted connections, and examined the differences between readable HTTP traffic and encrypted HTTPS application data.

This project strengthened my practical understanding of web server administration, certificate management, network security, and traffic analysis.

## Project Objectives

The main objectives of this project were to:

- Install and configure an Apache web server.
- Create and test a basic login application.
- Understand HTTP requests and responses.
- Capture and analyse network traffic using Wireshark.
- Generate a self-signed SSL/TLS certificate using OpenSSL.
- Configure Apache to support HTTPS.
- Inspect TLS handshake packets.
- Identify encrypted application data.
- Compare HTTP and HTTPS from a security perspective.

## Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Web Server | Apache 2.4.72 |
| Cryptography Tool | OpenSSL 3.6.2 |
| Network Analysis | Wireshark |
| Web Browser | Firefox |
| Web Server IP | `10.0.2.15` |
| HTTP Address | `http://10.0.2.15` |
| HTTPS Address | `https://10.0.2.15` |

## Tools and Technologies

- **Kali Linux:** Used as the practical laboratory operating system.
- **Apache HTTP Server:** Used to host the web pages and serve HTTP/HTTPS requests.
- **OpenSSL:** Used to generate the self-signed SSL/TLS certificate and private key.
- **Wireshark:** Used to capture, inspect, and analyse network traffic.
- **Firefox:** Used to access and test the hosted web application.
- **VirtualBox:** Used to run the Kali Linux virtual machine.

## Practical Exercises

### Exercise 1: Apache Web Server and Login Application

**Activities performed:**

- Installed and started the Apache web server.
- Verified the Apache default webpage.
- Created a basic login application.
- Tested successful and unsuccessful login attempts.
- Verified the application behaviour in the browser.

**Key learning:** Understanding basic web server installation, configuration, and application testing.

**Documentation:** [View Exercise 1 – Apache and Login Application](documentation/01-apache-and-login-application.md)

### Exercise 2: HTTP Traffic Analysis

**Activities performed:**

- Captured HTTP traffic using Wireshark.
- Applied the HTTP display filter.
- Inspected HTTP GET requests.
- Examined HTTP response headers and the `200 OK` response.
- Used Follow TCP Stream to inspect the returned webpage HTML.

**Key learning:** HTTP application content can be readable during transmission because HTTP does not provide transport encryption.

**Documentation:** [View Exercise 2 – HTTP Traffic Analysis](documentation/02-http-traffic-analysis.md)

### Exercise 3: SSL/TLS Configuration and HTTPS Testing

**Activities performed:**

- Generated a self-signed SSL certificate using OpenSSL.
- Verified the certificate and private key files.
- Enabled the Apache SSL module.
- Configured Apache to use the generated certificate.
- Enabled the default SSL site.
- Tested HTTPS access using Firefox.
- Captured TLS traffic using Wireshark.
- Inspected Client Hello and Server Hello packets.
- Examined encrypted TLS Application Data.

**Key findings:**

- Successfully configured Apache to serve HTTPS traffic.
- Identified the negotiated TLS 1.3 version.
- Observed the cipher suite `TLS_AES_128_GCM_SHA256`.
- Confirmed that HTTPS application data was encrypted in the packet capture.

**Documentation:** [View Exercise 3 – SSL/TLS Configuration](documentation/03-ssl-tls-configuration.md)

### Exercise 4: HTTP vs HTTPS Traffic Analysis and Security Comparison

**Activities performed:**

- Captured HTTP traffic using Wireshark.
- Inspected readable HTTP requests and responses.
- Used Follow TCP Stream to examine webpage content.
- Captured HTTPS traffic.
- Inspected encrypted TLS Application Data.
- Compared the security characteristics of HTTP and HTTPS.

**Key learning:** HTTP communication was readable in the packet capture, while HTTPS application data was encrypted and not directly readable.

**Documentation:** [View Exercise 4 – HTTP vs HTTPS Comparison](documentation/04-https-analysis-and-comparison.md)

## HTTP vs HTTPS Security Comparison

| Feature | HTTP | HTTPS |
|---|---|---|
| Default Port | 80 | 443 |
| Encryption | No transport encryption | Uses TLS encryption |
| Data Visibility | Application content can be readable | Application content is encrypted |
| Data Integrity Protection | Not provided by HTTP itself | Provided by TLS |
| Server Authentication | No certificate-based authentication | Uses certificates when properly validated |

## Key Security Findings

During the practical exercises, I observed the following:

1. Apache can host web applications and serve web pages over HTTP and HTTPS.
2. HTTP requests and responses can expose readable application content in packet captures.
3. OpenSSL can generate certificates and private keys for HTTPS configuration.
4. A self-signed certificate can trigger a browser security warning because it is not issued by a publicly trusted Certificate Authority.
5. Wireshark can reveal important details about TLS handshake communication.
6. TLS 1.3 was identified during the HTTPS handshake analysis.
7. HTTPS encrypts application data, making the captured application payload unreadable without the appropriate decryption capability.

## Security Lessons Learned

This project improved my understanding of:

- Web server installation and administration.
- HTTP request and response analysis.
- SSL/TLS certificate generation and configuration.
- HTTPS communication and encryption.
- TLS handshake inspection.
- Network traffic analysis using Wireshark.
- The importance of encryption in protecting information in transit.

I also learned that a self-signed certificate is suitable for a controlled learning environment but should not be treated as a trusted production certificate.

## Project Structure

```text
apache-web-server-login-security-lab/
│
├── README.md
│
├── screenshots/
│   ├── Exercise 1 screenshots
│   ├── Exercise 2 screenshots
│   ├── Exercise 3 screenshots
│   └── Exercise 4 screenshots
│
└── documentation/
    ├── 01-apache-and-login-application.md
    ├── 02-http-traffic-analysis.md
    ├── 03-ssl-tls-configuration.md
    └── 04-https-analysis-and-comparison.md
```

## Screenshots and Evidence

The `screenshots/` directory contains the practical evidence collected during the four exercises.

The documentation files also include links to their corresponding screenshots, allowing readers to review the practical activities and findings.

[View all project screenshots](screenshots/)

## Conclusion

Through this project, I gained hands-on experience installing and configuring an Apache web server, testing a basic login application, analysing HTTP traffic, configuring HTTPS with SSL/TLS, and inspecting encrypted network communication using Wireshark.

The comparison between HTTP and HTTPS helped me understand the importance of encryption in protecting application data during transmission.

These practical exercises have strengthened my foundational skills in web security, network traffic analysis, and security monitoring as I continue developing towards a career as a SOC Analyst.

## Author

**Abayomi Michael Adehunmeji**

**Mycolee SecureTech**

Cybersecurity Student | SOC Analyst in Training

- **GitHub:** [Mycolee SecureTech](https://github.com/mycolee-securetech)
- **LinkedIn:** [Connect with me](https://www.linkedin.com/in/abayomi-adehunmeji-499174371/)

---

*This project was completed as part of my hands-on cybersecurity learning and portfolio development journey.*
