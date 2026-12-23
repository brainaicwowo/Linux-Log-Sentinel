# 🛡️ Linux Log Sentinel

### Real-Time SSH Brute-Force Detection & Automated IP Blocking System

**Linux Log Sentinel** is a Python-based security monitoring tool that continuously monitors Linux authentication logs to detect suspicious SSH login activities and potential brute-force attempts.

It identifies repeated failed login attempts, tracks suspicious IP addresses, and automatically applies temporary firewall blocks via `iptables`. It also generates structured JSON alerts suitable for security monitoring and log analysis.

---

## 📌 Project Overview

SSH brute-force attacks involve repeated login attempts to gain unauthorized access to a Linux system. Linux Log Sentinel monitors authentication logs in real time and automates initial containment.

When an IP address exceeds the configured failed-login threshold within the detection window, the system:

1. Detects repeated failed SSH login attempts.
2. Identifies the source IP address and targeted username.
3. Checks whether the IP address is whitelisted.
4. Automatically blocks suspicious IP addresses using `iptables`.
5. Generates structured JSON security alerts.
6. Automatically removes the temporary firewall block after the configured duration.

---

## ✨ Key Features

- **Real-Time Log Monitoring:** Continuously tails Linux authentication logs for failed SSH login attempts.
- **Brute-Force Detection:** Matches failed SSH login patterns using regular expressions (Regex).
- **IP Address Tracking:** Tracks failed login attempts per source IP address within a rolling time window.
- **Configurable Detection Threshold:** Customize failed-attempt threshold, time window, and ban duration via CLI arguments.
- **Automated IP Blocking & Unblocking:** Adds temporary `iptables` `DROP` rules and automatically removes them after the ban timer expires.
- **IP Whitelisting:** Prevents trusted IP addresses from being blocked automatically.
- **SIEM-Friendly JSON Alerts:** Logs structured JSON security events for downstream analysis.

---

## 🛠️ Technology Stack

| Technology | Purpose |
| --- | --- |
| Python 3 | Main programming language |
| Regular Expressions (Regex) | Detecting failed SSH login patterns |
| Linux Authentication Logs | Source of security events (`/var/log/auth.log`) |
| `iptables` | Firewall rule management |
| JSON | Structured security alert storage |
| Linux | Operating system environment |

---

## 📂 Project Structure

```text
Linux-Log-Sentinel/
│
├── sentinel.py       # Main detection and monitoring script
├── alerts.json       # Generated security alerts (created at runtime)
├── .gitignore        # Git ignore configuration
└── README.md         # Project documentation
