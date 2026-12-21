# Exercise 3: SSL/TLS Configuration and HTTPS Testing

## 1. Introduction

This exercise focused on configuring SSL/TLS on an Apache web server and analysing HTTPS traffic using Wireshark.

The main objective was to understand how HTTPS protects communication between a web browser and a web server through encryption.

## 2. Lab Environment

- **Operating System:** Kali Linux
- **Web Server:** Apache 2.4.72
- **Security Tool:** OpenSSL 3.6.2
- **Network Analysis Tool:** Wireshark
- **Browser:** Firefox
- **Web Server IP Address:** `10.0.2.15`
- **HTTPS URL:** `https://10.0.2.15`

## 3. SSL/TLS Certificate Generation

I generated a self-signed SSL certificate using OpenSSL.

Command used:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt
```

During certificate generation, I supplied the certificate information, including:

- Country: NG
- State: Lagos State
- Organization: mycolee-securetech
- Organizational Unit: SOC
- Common Name: 10.0.2.15

The certificate and private key were generated successfully.

**Screenshot 1: SSL Certificate Generation**

![SSL Certificate Generation](../screenshots/11-ssl-certificate-generation.png)

## 4. Certificate File Verification

I verified that both certificate files were created:

- Certificate: `/etc/ssl/certs/apache-selfsigned.crt`
- Private key: `/etc/ssl/private/apache-selfsigned.key`

The certificate file and private key had different permissions. The private key was restricted to protect it from unauthorized access.

**Security note:** The private key must remain confidential and should never be uploaded to GitHub.

**Screenshot 2: Certificate Files Verification**

![SSL Certificate Files Verified](../screenshots/12-ssl-certificate-files-verified.png)

## 5. Apache SSL Configuration

I configured Apache to use the generated certificate and private key.

The following configuration directives were used in the Apache SSL virtual host configuration:

```apache
SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
```

I enabled the Apache SSL module:

```bash
sudo a2enmod ssl
```

I then enabled the default SSL site:

```bash
sudo a2ensite default-ssl.conf
```

After enabling SSL, I restarted and reloaded Apache:

```bash
sudo systemctl restart apache2
sudo systemctl reload apache2
```

Apache successfully applied the SSL configuration.

**Screenshot 3: Apache SSL Configuration**

![Apache SSL Configuration](../screenshots/13-apache-ssl-configuration.png)

**Screenshot 4: Apache SSL Module Enabled**

![Apache SSL Module Enabled](../screenshots/14-apache-ssl-module-enabled.png)

**Screenshot 5: Apache Restart After SSL Configuration**

![Apache Restart After SSL](../screenshots/15-apache-restart-after-ssl.png)

**Screenshot 6: Apache SSL Site Enabled**

![Apache SSL Site Enabled](../screenshots/16-apache-ssl-site-enabled.png)

**Screenshot 7: Apache SSL Reload**

![Apache SSL Reload](../screenshots/17-apache-ssl-reload.png)

## 6. HTTPS Testing in Firefox

I opened the HTTPS address:

`https://10.0.2.15`

Firefox displayed a security warning because the certificate was self-signed and not issued by a publicly trusted Certificate Authority.

For this isolated practice lab, I accepted the certificate warning and continued to the Apache default page.

This confirmed that the web server was accessible over HTTPS.

**Important:** The self-signed certificate was used for educational testing. It is not a substitute for a trusted certificate in a production environment.

## 7. Wireshark TLS Traffic Analysis

I used Wireshark to capture the HTTPS traffic generated while accessing the Apache web server.

I applied the following display filter:

```text
tls
```

The capture showed TLS handshake packets and encrypted application data.

**Screenshot 8: HTTPS TLS Packet Capture**

![HTTPS TLS Packet Capture](../screenshots/18-https-tls-packet-capture.png)

### 7.1 Client Hello

The Client Hello packet showed information sent by the browser to begin the TLS handshake.

It included supported cipher suites and other TLS negotiation information.

**Screenshot 9: TLS Client Hello Details**

![TLS Client Hello Details](../screenshots/19-tls-client-hello-details.png)

### 7.2 Server Hello

The Server Hello packet showed the server's response during the handshake.

The packet contained the cipher suite:

`TLS_AES_128_GCM_SHA256`

The Supported Versions extension indicated TLS 1.3 (`0x0304`).

Although the legacy version field displayed `0x0303` (TLS 1.2), the Supported Versions extension confirmed that TLS 1.3 was negotiated.

**Screenshot 10: TLS Server Hello Details**

![TLS Server Hello Details](../screenshots/20-tls-server-hello-details.png)

### 7.3 Encrypted Application Data

After the TLS handshake, Wireshark displayed TLS Application Data packets.

The application payload appeared as encrypted hexadecimal data rather than readable webpage HTML.

This demonstrated how HTTPS protects application content during transmission.

**Screenshot 11: HTTPS Encrypted Application Data**

![HTTPS Encrypted Application Data](../screenshots/21-https-encrypted-application-data.png)

## 8. Key Observations

During this exercise, I observed that:

1. OpenSSL can generate SSL/TLS certificates and private keys.
2. Apache can be configured to support HTTPS using a certificate and private key.
3. A self-signed certificate can trigger a browser security warning.
4. Wireshark can identify TLS handshake packets.
5. The TLS negotiation in this lab confirmed TLS 1.3.
6. HTTPS application data was encrypted and not directly readable in the packet capture.

## 9. Security Lessons Learned

This exercise helped me understand the importance of SSL/TLS in securing web communication.

HTTPS helps protect data in transit by providing encryption and supporting communication integrity and server authentication when certificates are properly validated.

I also learned that self-signed certificates are suitable for controlled testing environments but should not be treated as trusted production certificates.

## 10. Conclusion

I successfully generated a self-signed certificate, configured Apache to support HTTPS, tested the HTTPS connection in Firefox, and analysed TLS traffic using Wireshark.

The exercise improved my understanding of certificate management, Apache SSL configuration, TLS negotiation, and encrypted network communication.

## 11. Project Information

**Project:** Apache Web Server, SSL/TLS Configuration and Wireshark Traffic Analysis

**Portfolio:** Mycolee SecureTech

**Role:** Cybersecurity Student | SOC Analyst in Training
