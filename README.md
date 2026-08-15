# 🚨 Network Intrusion Detection System (NIDS) using Snort

A practical network-security project completed during my **CodeAlpha internship**, demonstrating Snort installation, configuration, custom IDS rules, alert generation, and basic network-event analysis.

> **Portfolio note:** The original work was completed as part of the CodeAlpha internship. Any additional experiments documented here should be clearly identified as personal extensions.

## 🎯 Objectives

- Understand how a network-based intrusion detection system observes traffic.
- Configure Snort on Linux.
- Write a custom detection rule.
- Generate controlled traffic and observe IDS alerts.
- Understand the relationship between network traffic, detection rules, and security alerts.
- Practice documenting reproducible defensive-security experiments.

## 🧪 Lab Scope

All testing should be performed on a **self-owned or explicitly authorized network/lab**. This repository is for defensive learning and IDS validation, not unauthorized monitoring or access.

## 🗺️ Architecture

```text
                    Test / Lab Traffic
                           |
                           v
                 +-------------------+
                 |   Linux Host      |
                 |     Snort NIDS    |
                 +---------+---------+
                           |
                    Detection Rules
                           |
                           v
                    Alerts / Logs
                           |
                           v
                    Analyst Review
```

## 🛠️ Prerequisites

- Ubuntu/Debian-based Linux environment
- Sudo/root privileges
- Snort
- Basic networking knowledge (IP addresses, ports, protocols)
- A self-owned or authorized test environment

## 📥 Installation

```bash
sudo apt update
sudo apt install snort -y
snort -V
```

## ⚙️ Custom Detection Rule

One of the original internship exercises was an ICMP detection rule:

```text
alert icmp any any -> any any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)
```

This rule demonstrates the basic structure of a Snort signature:

- **Action:** `alert`
- **Protocol:** `icmp`
- **Source:** any host/port
- **Destination:** any host/port
- **Message:** human-readable alert text
- **SID:** local rule identifier
- **Revision:** rule revision

## 🚀 Running Snort

Example console mode:

```bash
sudo snort -A console -q -c /etc/snort/snort.conf -i <INTERFACE>
```

Replace `<INTERFACE>` with the interface used by your authorized lab. Avoid hard-coding a personal interface name because it differs between systems.

## 📝 Alert Logging

Create the log directory with restricted ownership/permissions appropriate to the Snort service instead of using world-writable permissions such as `chmod 777`.

For example, after determining the service/user configuration on your system:

```bash
sudo mkdir -p /var/log/snort
sudo chown <snort-user>:<snort-group> /var/log/snort
sudo chmod 750 /var/log/snort
```

Then run Snort with logging enabled according to the local Snort configuration.

## 🔎 Example Detection Results

The original project documented alerts including:

- ICMP ping detection
- UPnP-related scan/discovery activity
- Suspicious TCP connection attempts

Screenshots and configuration files in the repository provide the original evidence where available.

## 📈 How I Would Extend This Lab

Future personal extensions can include:

1. Controlled port-scan detection in an isolated lab.
2. SSH brute-force detection and correlation with SOC/SIEM telemetry.
3. Additional custom Snort signatures.
4. False-positive testing and rule tuning.
5. Comparison of Snort alerts with Wazuh or another SIEM.
6. A short experiment report documenting traffic, detection logic, results, limitations, and lessons learned.

These are **future extensions**, not claims that the experiments have already been completed.

## 📚 Learning Outcomes

This project strengthened my understanding of:

- Network traffic monitoring
- IDS concepts
- Snort rule syntax
- Linux security tooling
- Network protocols
- Security-alert generation
- Defensive security experimentation

## 👤 Author

**Shakir Ullah**  
BS Information Technology | Cybersecurity-focused portfolio

- GitHub: https://github.com/ShakiUllah
- LinkedIn: https://www.linkedin.com/in/shakir-ullah-161273377/

## 📜 License

This project is licensed under the MIT License.
