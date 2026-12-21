# Exercise 1: Apache Web Server and Login Application

## 1. Objective

The objective of this exercise was to install and configure an Apache web server, create a simple login application, and test its functionality in a Kali Linux virtual machine.

## 2. Lab Environment

- Operating System: Kali Linux
- Virtualization: Oracle VirtualBox
- Web Server: Apache HTTP Server 2.4.72
- Web Browser: Mozilla Firefox
- Server IP Address: `10.0.2.15`
- Application Technologies: HTML, CSS and JavaScript

## 3. Apache Web Server Installation

Apache HTTP Server was installed on Kali Linux using the package manager.

```bash
sudo apt install apache2 -y
```

The Apache service was enabled and started:

```bash
sudo systemctl enable apache2
sudo systemctl start apache2
```

The service status was checked:

```bash
sudo systemctl status apache2
```

The Apache default webpage was accessed through the browser using:

```text
http://10.0.2.15
```

The successful display of the Apache default page confirmed that the web server was running.

## 4. Login Application Creation

A simple login application was created inside Apache's default web directory:

```text
/var/www/html/
```

The application was saved as:

```text
login.html
```

The demonstration login application used HTML, CSS and JavaScript to provide a username and password input interface.

The demonstration credentials were:

- Username: `admin`
- Password: `password123`

JavaScript was used to validate the entered credentials locally in the browser.

**Security note:** This was a demonstration application, not a production authentication system. The credentials were checked locally by JavaScript rather than being securely authenticated by a server-side application.

## 5. Login Application Testing

The application was opened in Firefox using:

```text
http://10.0.2.15/login.html
```

Two tests were performed:

### Test 1: Successful Login

The correct demonstration credentials were entered.

**Result:** The application displayed a successful login message.

### Test 2: Failed Login

Incorrect credentials were entered.

**Result:** The application displayed a failed login message.

These tests confirmed that the demonstration application's JavaScript validation was working as expected.

## 6. Screenshot Evidence

### Apache Default Webpage

![Apache Default Page](../screenshots/03-apache-default-page.png)

### Login Application Interface

![Login Application](../screenshots/04-login-application.png)

### Successful Login Test

![Successful Login](../screenshots/05-login-successful-test.png)

### Failed Login Test

![Failed Login](../screenshots/06-login-failed-test.png)

## 7. Skills Acquired

- Installing and managing Apache HTTP Server.
- Starting, enabling and checking Linux services.
- Understanding the Apache web directory.
- Creating a basic web application.
- Testing application functionality.
- Understanding basic client-side JavaScript validation.

## 8. Conclusion

This exercise provided practical experience installing and configuring Apache HTTP Server and hosting a simple login application.

It also introduced basic web application testing and demonstrated the importance of understanding the difference between client-side validation and secure server-side authentication.

**Exercise 1 completed successfully.**
