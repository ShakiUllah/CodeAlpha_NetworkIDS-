# 🚨 Network Intrusion Detection System (NIDS) using Snort

## 📌 Overview
This project is part of my internship with **CodeAlpha**.  
It demonstrates the installation, configuration, and usage of **Snort**, a network-based intrusion detection system, to monitor network traffic and detect suspicious or malicious activities.

---

## 📑 Table of Contents
- [Overview](#-overview)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Running Snort](#-running-snort)
- [Logging Alerts](#-logging-alerts)
- [Example Alerts](#-example-alerts)
- [Optional Visualization](#-optional-visualization)
- [Author](#-author)
- [License](#-license)

---

## 🛠 Prerequisites
- Ubuntu/Debian-based Linux OS
- Sudo/root privileges
- Active network connection
- Snort installed on your system
- Basic knowledge of networking concepts (IP, ports, protocols)

---

## 📥 Installation

**1️⃣ Update system packages:**
```bash
sudo apt update && sudo apt upgrade -y
```

**2️⃣ Install Snort:**
```bash
sudo apt install snort -y
```

**3️⃣ Verify Snort installation:**
```bash
snort -V
```
*screenshot: `images/snort_version.png`*

---

## ⚙ Configuration

**1️⃣ Identify your network interface:**
```bash
ip link
```
Example: `wlp2s0` (Wi-Fi) or `enp1s0` (Ethernet)  
*screenshot: `images/ip_link.png`*

**2️⃣ Add a custom detection rule:**
```bash
sudo nano /etc/snort/rules/local.rules
```
Add this rule to detect ICMP ping requests:
```
alert icmp any any -> any any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)
```
📸 *screenshot: `images/snort_rules.png`*

**3️⃣ Ensure snort.conf points to local.rules:**
```bash
sudo nano /etc/snort/snort.conf
```
Find and ensure the following line is present and uncommented:
```
include $RULE_PATH/local.rules
```
*screenshot: `images/snort_conf.png`*

---

## 🚀 Running Snort

Run Snort in console alert mode:
```bash
sudo snort -A console -q -c /etc/snort/snort.conf -i wlp2s0
```
📸 *screenshot: `images/snort_logs.png`*

---

## 📝 Logging Alerts

**1️⃣ Create a log directory:**
```bash
sudo mkdir /var/log/snort
sudo chmod 777 /var/log/snort
```

**2️⃣ Run Snort with logging enabled:**
```bash
sudo snort -A console -q -c /etc/snort/snort.conf -i wlp2s0 -l /var/log/snort
```

**3️⃣ View alerts:**
```bash
cat /var/log/snort/alert
```
*screenshot: `images/snort_alert1.png`*



---

## 📊 Example Alerts
- ICMP Ping Detected
- SCAN UPnP service discover attempt
- Suspicious TCP connection attempts  
*screenshot: `images/snort_alert2.png`*

---

## 📊 Optional Visualization
For better analysis, Snort alerts can be visualized using:
- BASE (Basic Analysis and Security Engine)
- Snorby
- ELK Stack (Elasticsearch, Logstash, Kibana)

---

## 📌 Author
**Shakirullah**  
Intern at CodeAlpha  
GitHub Repo: [CodeAlpha_NetworkIDS](https://github.com/ShakiUllah/CodeAlpha_NetworkIDS)  
LinkedIn Post: [Your LinkedIn Post Link]()

---

## 📜 License
This project is licensed under the **MIT License**.
