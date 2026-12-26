# TermuxSploit
![TermuxSploit Banner](https://raw.githubusercontent.com/Whomrx666/TermuxSploit/main/termuxsploit_banner.png)

<p align="center">
  <strong>Advanced Legal Exploitation Framework – 40+ Powerful Security Modules</strong><br>
  <em>"Empower ethical hacking & cybersecurity automation with simplicity and depth." – Mr.X</em>
</p>

## Introduction
TermuxSploit is a comprehensive, modular security exploitation framework designed for **authorized penetration testers** and security professionals. It comes packed with **40 advanced modules** for vulnerability scanning, reconnaissance, enumeration, analysis, and exploitation. Written in Python and optimized for **Termux (Android)** as well as Linux and Windows, it requires **no root**.

The rich terminal UI leverages the `rich` library for an intuitive, colorful experience with tables, progress bars, and prompts. Data is persistently stored in a lightweight SQLite3 database for targets, sessions, and scan results, which can be exported in multiple formats.

**TermuxSploit** covers diverse security areas including HTTP/S scanning, DNS, JWT analysis, CORS misconfigurations, honeypot detection, IoT device identification, default credentials testing, and more.

## Features
- **40+ Security Modules** - Wide range of exploits, scanners, and analyzers covering HTTP headers, DNS, tokens, web apps, IoT, and SSL.
- **Modular Architecture** - Easily select, configure, and run modules interactively.
- **Persistent Storage** - SQLite3 database to save targets, scan results, and sessions.
- **Multiple Export Formats** - Export scan data as TXT, JSON, CSV, HTML, Markdown, or XML.
- **Rich Terminal UI** - Interactive prompts, status bars, color-coded output using Rich.
- **Legal Disclaimer & Authorization Check** - Ensures the user confirms authorization before scanning.
- **Cross-Platform** - Fully compatible with Termux (Android), Linux, and Windows.
- **Easy installation and usage** - Python based with only a few dependency requirements (`requests`, `rich`).

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/Termuxsploit.git
$ cd Termuxsploit
$ python3 install.py
```
## Run manually
```
$ python3 termuxsploit.py
```

> **Note:** Make sure you have installed all Python dependencies listed above for full functionality.

## Usage
1. **Run** `python3 termuxsploit.py`
2. **Give permission** Confirm you have explicit permission to test targets.
3. **See module** From the main menu, you can:
   - View all available security modules.
   - Select a module via `use <module_name>`.
   - Configure module parameters using `set <OPTION> <value>`.
   - Run scans or exploits with `run`.
   - Manage saved targets, sessions, and scan results.
   - Export your data in various formats (`export` command).
   - Reset database tables as needed.
   - Access the inbuilt help system for a list of commands.
4. **Exit** safely using `exit`.

## Available Modules Overview
| #  | Module Name                             | Description                                                     |
|-----|--------------------------------------|-----------------------------------------------------------------|
| 1   | auxiliary/scanner/honeypot/detect    | Detect honeypots by analyzing banner responses                   |
| 2   | auxiliary/analyzer/jwt                | Decode and analyze JWT tokens                                   |
| 3   | auxiliary/scanner/http/hsts_preload  | Check if domain is in HSTS Preload list                         |
| 4   | auxiliary/gather/metadata_extract     | Extract metadata from PDF/DOCX documents                        |
| 5   | auxiliary/scanner/http/api_endpoints  | Find API endpoints (REST/GraphQL)                              |
| 6   | auxiliary/scanner/http/security_headers | Audit HTTP Security headers                                   |
| 7   | auxiliary/scanner/http/cors_misconfig | Detect Cross-Origin Resource Sharing misconfigurations          |
| 8   | auxiliary/scanner/fingerprint/service | Identify service banners and versions                            |
| 9   | auxiliary/scanner/dns/zone_transfer   | Attempt DNS zone transfer (AXFR)                                |
| 10  | auxiliary/scanner/dns/subdomain_takeover | Check for subdomain takeover possibilities                   |
| 11  | auxiliary/gather/email_spoof          | Analyze email domain SPF, DKIM, DMARC for spoofing prevention   |
| 12  | auxiliary/scanner/http/cms_fingerprint | Detect CMS platforms like WordPress, Joomla, Drupal          |
| 13  | auxiliary/scanner/http/backup_files   | Find exposed backup files on servers                            |
| 14  | auxiliary/scanner/http/param_tamper   | Test HTTP parameters with unusual values                        |
| 15  | auxiliary/gather/link_extract         | Extract and analyze links from web pages                        |
| 16  | auxiliary/scanner/http/methods        | Check allowed HTTP methods (OPTIONS, TRACE, PUT, etc.)          |
| 17  | auxiliary/scanner/http/websocket      | Test WebSocket security and origin validation                   |
| 18  | auxiliary/scanner/http/cookie_security | Analyze security attributes of cookies                         |
| 19  | auxiliary/scanner/http/dir_listing    | Detect if directory listing is enabled                          |
| 20  | auxiliary/scanner/http/error_info     | Find information leaks via error pages                          |
| 21  | auxiliary/scanner/http/clickjacking   | Check for clickjacking vulnerabilities (X-Frame-Options, CSP)   |
| 22  | auxiliary/scanner/http/server_status  | Check for exposed server-status/info pages                      |
| 23  | auxiliary/scanner/default_creds       | Test for default credentials on SSH and other services          |
| 24  | auxiliary/scanner/service_version     | Retrieve detailed service version from banners                 |
| 25  | auxiliary/scanner/ipv6_check          | Verify IPv6 connectivity                                        |
| 26  | auxiliary/scanner/ssl/heartbleed      | Passive Heartbleed vulnerability check                         |
| 27  | auxiliary/scanner/ssl/cert_info       | Display detailed SSL certificate info                           |
| 28  | auxiliary/scanner/http/hsts           | Check for HSTS header implementation                            |
| 29  | auxiliary/scanner/http/csp            | Analyze Content Security Policy header                          |
| 30  | auxiliary/scanner/http/referrer_policy| Check Referrer-Policy header                                    |
| 31  | auxiliary/scanner/http/feature_policy | Check Permissions-Policy (Feature-Policy) header              |
| 32  | auxiliary/scanner/dns/dnssec          | DNSSEC support detection                                       |
| 33  | auxiliary/scanner/http/http2           | Check HTTP/2 protocol support                                  |
| 34  | auxiliary/scanner/webapp/ssrf_detect  | Detect SSRF vulnerable parameters (passive)                    |
| 35  | auxiliary/scanner/webapp/xxe_detect   | Detect possible XXE vulnerabilities (passive)                 |
| 36  | auxiliary/scanner/webapp/deserialization | Detect suspicious deserialization parameters                  |
| 37  | auxiliary/scanner/webapp/ssti_detect  | Detect Server-Side Template Injection (SSTI) params (passive) |
| 38  | auxiliary/scanner/http/graphql         | Enumerate GraphQL endpoints and test accessibility            |
| 39  | auxiliary/scanner/http/webdav           | Detect WebDAV support and dangerous HTTP methods             |
| 40  | auxiliary/scanner/iot/identify         | Identify IoT devices by banner or MAC OUI                      |


## Legal Disclaimer
**TermuxSploit is intended strictly for authorized security testing and educational use only.**
Unauthorized scanning, exploitation, or data gathering on systems without explicit permission is illegal and unethical. The author assumes no responsibility or liability for any damage or misuse resulting from this tool.
Always obtain **written permission** before conducting any security testing on any systems.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrx.pages.dev)
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)

**If you want to donate, click on the button**
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-Termuxsploit-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>