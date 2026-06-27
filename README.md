# 🐽 Snort 3 IDS Lab

> Network Intrusion Detection System detecting 4 attack types against Metasploitable 2

![Snort](https://img.shields.io/badge/Snort-3.x-red?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Linux-orange?style=flat-square&logo=linux)
![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-E95420?style=flat-square&logo=ubuntu)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)

---

## 📌 Overview

This lab demonstrates a fully configured **Snort 3 Intrusion Detection System** built from source on Ubuntu, deployed in a three-VM Host-Only network environment.

The IDS successfully detected **4 distinct attack types** launched from a Kali Linux attacker against a Metasploitable 2 victim machine, generating an **87MB alert log** with detailed threat records.

---

## 🎯 Objectives

- Build and configure Snort 3 from source on Ubuntu
- Set up a three-VM Host-Only network lab
- Write custom detection rules for real attack scenarios
- Detect and log 4 different attack types in real time

---

## 🖥️ Lab Environment

| Machine | OS | Role |
|---------|-----|------|
| IDS Machine | Ubuntu | Runs Snort 3, monitors traffic |
| Attacker Machine | Kali Linux | Launches attacks |
| Victim Machine | Metasploitable 2 | Target of attacks |

All three machines connected via **VMware Host-Only Network**.

---

## ⚔️ Attacks Detected

| # | Attack Type | Tool Used | Detection Method |
|---|------------|-----------|-----------------|
| 1 | Port Scanning | Nmap SYN scan | TCP SYN threshold rule |
| 2 | Brute Force | Hydra (Telnet) | Multiple failed login attempts |
| 3 | DoS Attack | hping3 | ICMP/TCP flood threshold |
| 4 | Web Scanning | Nikto | HTTP suspicious request patterns |

---

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| Snort 3 | Intrusion Detection System |
| Ubuntu | IDS host operating system |
| Kali Linux | Attacker machine |
| Metasploitable 2 | Vulnerable victim machine |
| VMware Workstation | Virtualization platform |
| Nmap | Port scan attack simulation |
| Hydra | Brute force attack simulation |
| hping3 | DoS attack simulation |
| Nikto | Web vulnerability scanner |

---

## ⚙️ Snort 3 Setup

### Build from Source

```bash
# Install dependencies
sudo apt update && sudo apt install -y build-essential libpcap-dev \
libpcre3-dev libdumbnet-dev bison flex zlib1g-dev liblzma-dev \
openssl libssl-dev

# Download and build Snort 3
./configure_cmake.sh --prefix=/usr/local
cd build
make
sudo make install
```

### Verify Installation

```bash
snort --version
```

### Run Snort in IDS Mode

```bash
sudo snort -c /usr/local/etc/snort/snort.lua \
           -i eth0 \
           -A alert_fast \
           -l /var/log/snort
```

---

## 📝 Custom Rules Example

```
# Detect Nmap SYN scan
alert tcp any any -> $HOME_NET any \
(msg:"Nmap SYN Scan Detected"; flags:S; \
threshold:type threshold, track by_src, count 20, seconds 1; \
sid:1000001; rev:1;)

# Detect Hydra Telnet brute force
alert tcp any any -> $HOME_NET 23 \
(msg:"Telnet Brute Force Detected"; \
threshold:type threshold, track by_src, count 10, seconds 5; \
sid:1000002; rev:1;)
```

---

## 📊 Results

- ✅ All 4 attack types successfully detected
- ✅ 87MB alert log generated during testing
- ✅ Custom rules triggered correctly for each attack
- ✅ Zero missed detections in controlled lab environment

---

## 📁 Project Structure

```
snort3-ids-lab/
├── README.md                  # Project documentation
├── rules/
│   └── custom.rules           # Custom Snort detection rules
├── report/
│   └── Snort3_Lab_Report.pdf  # Full lab report
└── screenshots/
    ├── nmap_detection.png     # Nmap scan detected
    ├── hydra_detection.png    # Hydra brute force detected
    ├── dos_detection.png      # hping3 DoS detected
    └── nikto_detection.png    # Nikto scan detected
```

---

## 📜 Academic Context

| Detail | Info |
|--------|------|
| Module | Network Security |
| Institution | UCLan / NCC Education |
| Level | Undergraduate |
| Year | 2025–2026 |

---

## ⚠️ Disclaimer

This project was developed strictly for educational purposes in a controlled lab environment. Do not use against systems you do not own or have explicit permission to test.

---

## 👤 Author

**Ahmad** — Cybersecurity & Networking Student

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fadi-morad-775384381)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Ahmad-Cyber8)
