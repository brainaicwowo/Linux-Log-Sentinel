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

Linux-Log-Sentinel/
├── sentinel.py       # Main detection and monitoring script
├── alerts.json       # Generated security alerts (created at runtime)
├── .gitignore        # Git ignore configuration
└── README.md         # Project documentation

---

## ⚙️ Requirements

Before installing and running the project, make sure you have:

- A Linux-based operating system (tested on Kali Linux).
- Python 3 installed (uses standard-library modules only — no external `pip` packages required).
- `iptables` installed and available on the system.
- Root / `sudo` privileges (required for reading auth logs and modifying firewall rules).
- An active authentication log file (default: `/var/log/auth.log`; on RHEL/CentOS-based distributions, commonly `/var/log/secure`).

---

## 📦 Installation

### 1. Clone the Repository

git clone https://github.com/brainaicwowo/Linux-Log-Sentinel.git
cd Linux-Log-Sentinel

### 2. Verify Python & `iptables`

python3 --version
sudo iptables --version

### 3. Enable `rsyslog` for `/var/log/auth.log` (Debian / Kali Linux)

Many modern Linux distributions rely primarily on `systemd-journald`, so `/var/log/auth.log` may not exist until `rsyslog` is installed and running:

sudo apt update && sudo apt install -y rsyslog
sudo systemctl enable --now rsyslog

Verify that `/var/log/auth.log` exists and is receiving events:

systemctl status rsyslog --no-pager
ls -la /var/log/auth.log
sudo tail -n 10 /var/log/auth.log

### 4. Optional: Install & Enable OpenSSH Server (For Local Loopback Testing)

If you want to test failed SSH attempts locally against `127.0.0.1`:

sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager

### 5. Optional: Make the Script Executable

chmod +x sentinel.py

---

## ▶️ Usage

### Default Run

sudo python3 sentinel.py

Default configuration:

| Parameter | Default Value |
| --- | --- |
| Authentication Log | `/var/log/auth.log` |
| Failed Attempt Threshold | `3` attempts |
| Detection Time Window | `60` seconds |
| IP Ban Duration | `30` seconds |
| JSON Alert File | `alerts.json` |
| Default Whitelisted IP | `10.0.0.1` |

### Custom Configuration

You can override defaults using command-line arguments:

sudo python3 sentinel.py \
  --log /var/log/auth.log \
  --threshold 5 \
  --window 60 \
  --ban-time 120 \
  --whitelist 127.0.0.1

### Available Command-Line Arguments

| Argument | Description |
| --- | --- |
| `--log` | Authentication log file path |
| `--json` | JSON alert output file |
| `--threshold` | Number of failed attempts before blocking |
| `--window` | Detection time window in seconds |
| `--ban-time` | IP blocking duration in seconds (`0` disables auto-unblock) |
| `--whitelist` | Trusted IP address(es) excluded from blocking |

Important: Setting `--ban-time 0` disables automatic unblocking, leaving a persistent `iptables` `DROP` rule that must be removed manually.

---

## 🧪 Local Testing

To safely test detection in two terminals side by side:

Terminal 1 — Start Sentinel:
cd ~/Linux-Log-Sentinel
sudo python3 sentinel.py

Terminal 2 — Simulate failed SSH attempts:
ssh wronguser@127.0.0.1

Enter an incorrect password 3 times. Sentinel will log `(1/3)`, `(2/3)`, `(3/3)`, block `127.0.0.1` via `iptables`, write an alert to `alerts.json`, and automatically unblock after 30 seconds.

Inspect generated alerts:
cat alerts.json | jq

---

## 🔧 Troubleshooting

- `[ERROR] Log file /var/log/auth.log does not exist.`
  Install and enable `rsyslog` (`sudo apt install -y rsyslog && sudo systemctl enable --now rsyslog`), or pass an alternate log path with `--log`.
- `ssh: connect to host 127.0.0.1 port 22: Connection timed out`
  Because `127.0.0.1` is not in the default whitelist (`10.0.0.1`), a previous test or interrupted run may have left a `DROP` rule in `iptables`. Inspect and remove it:
  sudo iptables -L INPUT -n -v --line-numbers
  sudo iptables -D INPUT <rule-number>
- Check SSH service status:
  sudo systemctl status ssh --no-pager
  ss -tlnp | grep :22

---

## 📊 Security Alert Format

Whenever a suspicious IP address is blocked, Linux Log Sentinel appends a structured JSON alert to `alerts.json`:

{
  "@timestamp": "2026-11-06T10:30:00+00:00",
  "event_type": "ssh_brute_force_detected",
  "source_ip": "192.168.1.50",
  "target_user": "admin",
  "failed_attempts": 3,
  "time_window_seconds": 60,
  "action_taken": "iptables_drop",
  "ban_duration_seconds": 30
}

---

## 🔮 Future Improvements

- Add email notifications for detected security events.
- Develop a web-based monitoring dashboard.
- Integrate with Elasticsearch and the ELK Stack.
- Add support for additional authentication attack patterns (and `systemd-journald` / `sshd-session` formats).
- Implement persistent IP tracking across program restarts.
- Add graphical reports and security statistics.

---

## 👨‍💻 Author

**Prathamesh Shingade**
- GitHub: https://github.com/brainaicwowo
- LinkedIn: https://linkedin.com/in/prathameshshingade

---

⭐ If you find this project useful, consider giving the repository a star!

**Built with Python and Linux for practical defensive cybersecurity monitoring.**
