# KAVACH: Find, Fix and Guard

**KAVACH** (meaning "armour") is a network security tool written in Python. It scans a network, finds vulnerabilities, **fixes them automatically**, proves each fix worked, and then **guards the machine against live attacks**, blocking the attacker and sending an email alert.

> Final project for the Penetration Testing module of the MSc Cyber Security and Emerging Threats at Middlesex University London (2026).
> Built by a two-person team: **Yash Thakor** and his project partner.

---

## Why KAVACH?

Well-known tools like Nmap, Nessus and OpenVAS **find** problems and stop there. KAVACH covers the whole cycle:

| Step | Typical scanner | KAVACH |
|---|:---:|:---:|
| Find open ports and vulnerabilities | Yes | Yes |
| Fix them automatically | No | Yes |
| Scan again to prove each fix worked | No | Yes |
| Catch and block live attacks | No | Yes |
| Alert you by email | No | Yes |

---

## What it does

1. **Discover and scan**: finds every live machine on the local network (ping, plus a common-port check for machines that ignore ping) and scans 1,047 TCP ports on each one. It compares each scan with the last one and alerts on any change.
2. **Find vulnerabilities**: rule-based checks plus safe proof tests: SQL injection login bypass, cross-site scripting (XSS), missing security headers, anonymous FTP login, Redis with no password and open root shells. Every machine gets a **security score out of 100**.
3. **Fix automatically and verify**: closes risky ports with firewall rules (iptables on Linux, Windows Firewall on Windows) and switches on security settings in the demo website. Then it **scans again** to show the score before and after.
4. **Report**: creates a clear HTML report (`results/report.html`).
5. **Live guard**: detects port scans (by reading raw packets), website attacks (SQL injection, XSS, path traversal, command injection and hacking-tool user agents), password guessing and visitors to honeypot trap ports. It **fingerprints** the attacker (TTL and TCP window size), **blocks** them for 30 minutes, sends a **Gmail alert** and shows everything on a **live dashboard**.
6. **Main + Agents**: every employee PC (Linux or Windows) can run a KAVACH Agent that scans, fixes and guards that PC and reports to KAVACH Main. Every message is signed with **HMAC-SHA256** and checked for faking, impersonation and replay. If an agent goes quiet for 90 seconds, Main raises an alert.

---

## Skills shown in this project

- Network discovery and port scanning (sockets, multi-threading)
- Vulnerability assessment with safe proof tests (SQL injection, XSS, FTP, Redis)
- Automatic hardening with firewall rules (iptables and Windows Firewall)
- Intrusion detection: signature rules, raw packet parsing and attacker fingerprinting
- Deception: honeypot trap ports (Telnet, Remote Desktop, VNC)
- Message integrity with HMAC-SHA256 and replay protection
- Alerting by email (SMTP over TLS) and a live web dashboard
- Cross-platform Python for Kali Linux and Windows 10/11

## Built with

Python 3 (built-in modules only, so there is nothing to install) · Kali Linux · VirtualBox lab · iptables · Windows Firewall

---

## Project files

| File | Job |
|---|---|
| `main.py` | Runs everything (start here) |
| `network.py`, `scanner.py`, `changes.py` | Step 1: find machines, scan ports, spot changes |
| `checker.py` | Step 2: find vulnerabilities and give a score |
| `fixer.py`, `windows.py` | Step 3: fix automatically (Linux and Windows) |
| `report.py` | Step 4: HTML report |
| `guard.py`, `honeypot.py`, `dashboard.py`, `alert.py` | Step 5: live guard, traps, dashboard, email |
| `agent.py`, `receiver.py`, `seal.py` | Main + Agents with HMAC-signed messages |
| `website.py` | Demo website with security holes **on purpose** |
| `config.py` | All settings in one place |
| `screen.py` | Coloured text on screen |
| `Start KAVACH Agent.bat`, `Undo KAVACH.bat` | Double-click files for Windows |

---

## Run it (on the defender Kali machine)

```
cd KAVACH
sudo python3 main.py
```

- Report: `results/report.html`
- Live dashboard: open `http://127.0.0.1:9090` in Firefox on the same Kali machine
- Stop: `Ctrl+C`
- Reset the demo (removes firewall rules, unblocks everyone): `sudo python3 main.py undo`

### Run an agent on a Windows 10/11 PC

1. Install Python from python.org and tick **"Add python.exe to PATH"** on the first screen.
2. Copy the KAVACH folder to the PC.
3. Double-click **Start KAVACH Agent.bat**, then click **Yes** when Windows asks for admin rights.
4. The first time, type KAVACH Main's IP address. The agent remembers it.
5. If Windows asks "Allow access?" for Python, click **Allow**.

To reset: double-click **Undo KAVACH.bat**.

### Run an agent on a Linux PC

1. Copy the KAVACH folder to the PC.
2. Run `sudo python3 main.py agent` and type KAVACH Main's IP address the first time.

`AGENT_KEY` in `config.py` must be the same on Main and every agent.

### Gmail alerts (optional)

Fill in `GMAIL_ADDRESS`, `GMAIL_APP_PASSWORD` and `ALERT_TO` in `config.py`. Use a Google **App Password**, not your normal password. **Never upload a config.py with a real App Password to GitHub.**

---

## Demo: live attacks from an attacker machine

- **Port scan:** `nmap DEFENDER-IP` (caught as a scan that looks like `nmap -sS`)
- **Honeypot:** `nc DEFENDER-IP 23`, then type any username
- **SQL injection:** open `http://DEFENDER-IP:8080/login` and type `admin' --` as the username
- **XSS:** search for `<script>alert(1)</script>`
- **Password guessing:** enter a wrong password 5 times

---

## Legal and ethical use

KAVACH is for learning, and for networks **you own or have written permission to test**. Scanning other people's computers without permission is a crime under the UK Computer Misuse Act 1990.
`website.py` is deliberately vulnerable. Run it only inside an isolated lab, never on the internet.

## Future work

- Encrypt agent messages with TLS (today they are signed, but not hidden)
- Keep firewall rules after a reboot (iptables rules currently live in memory)

---

## Author

**Yash Thakor**, MSc Cyber Security and Emerging Threats, Middlesex University London
GitHub: [@yashthakor00](https://github.com/yashthakor00)
