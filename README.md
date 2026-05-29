# CyberRangeX v1.0

Personal Web Application Security Lab built for practicing web application security testing in a controlled environment.

## Overview

CyberRangeX is a self-hosted security lab consisting of:

- Kali Linux Attacker VM
- Ubuntu Server VM
- Dockerized OWASP Juice Shop
- Burp Suite Community Edition

The lab is designed to simulate realistic web application security assessments and vulnerability validation workflows.

---

## Objectives

- Practice web application testing
- Analyze JWT authentication mechanisms
- Identify and validate IDOR vulnerabilities
- Learn request manipulation using Burp Suite
- Document findings and remediation recommendations

---

## Environment

### Attacker Machine
- Kali Linux

### Target Machine
- Ubuntu Server 26.04 LTS

### Application
- OWASP Juice Shop (Docker)

### Tools
- Burp Suite
- JWT.io
- Firefox
- Docker

---

## Findings

### JWT Analysis
- Extracted JWT token from authenticated session
- Decoded token payload
- Analyzed user information and role claims

### IDOR Testing
- Enumerated BasketItems endpoints
- Accessed object references directly
- Successfully modified requests in Burp Repeater
- Demonstrated unauthorized object access and deletion

---

## Screenshots

Screenshots are available in the Screenshots directory.

---

## Disclaimer

This project was performed entirely inside a personal isolated lab environment for educational and defensive security research purposes.