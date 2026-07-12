# Network Penetration Testing — CloudExify Cybersecurity Internship (Month 1, Project 1)

A hands-on network penetration testing lab performed against a **Metasploitable 2** virtual machine using **Kali Linux**, conducted as part of the CloudExify Cybersecurity Summer Internship 2026.

## Overview

This project simulates a real-world penetration test in an isolated virtual environment. The goal was to identify open ports, enumerate running services, detect known vulnerabilities, and analyze live network traffic — following the standard penetration testing methodology (Reconnaissance → Scanning → Enumeration → Vulnerability Assessment → Traffic Analysis → Reporting).

All testing was performed on an isolated VirtualBox internal network with no connection to the internet or any production system.

## Lab Environment

| Component | Details |
|---|---|
| Attacking Machine | Kali Linux (192.168.100.10) |
| Target Machine | Metasploitable 2 (192.168.100.20) |
| Network | VirtualBox Internal Network (`pentest-lab`, isolated) |
| Tools Used | nmap, Wireshark |

## Key Findings

- 22 open TCP ports identified on the target
- Backdoored FTP service (**vsftpd 2.3.4** — CVE-2011-2523)
- Unauthenticated root shell exposed on port 1524
- Vulnerable IRC service (**UnrealIRCd** — CVE-2010-2075)
- Multiple outdated/plaintext legacy services (Telnet, r-services)
- Weak/expired TLS configuration on SMTP and PostgreSQL
- Outdated Samba, MySQL, PostgreSQL, Apache, and Tomcat versions

Full details, severity ratings, and remediation recommendations are documented in the report.

## Repository Contents

| File | Description |
|---|---|
| `penetration_test_report.pdf` | Full penetration test report — methodology, findings, and recommendations |
| `nmap_output.txt` | Raw nmap scan output (open ports and services) |
| `wireshark_captures.pcapng` | Packet capture of live traffic during scanning |
| `Screenshots_of_lab.pdf` | Screenshots of VM setup, scans, and packet captures |

## How to View

Start with `penetration_test_report.pdf` for the full write-up. The raw scan output and packet capture can be opened with nmap/a text editor and Wireshark respectively for further inspection.

---
*Submitted as part of CloudExify Cybersecurity Internship: Month 1, Project 1. All testing was conducted in an authorized, isolated lab environment.*
