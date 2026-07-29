# 🛡️ Wazuh SIEM Lab — Endpoint Monitoring & Threat Detection

![Wazuh Dashboard](screenshots/dashboard-overview.png)

> **A hands-on SIEM lab built on Rocky Linux demonstrating agent-based endpoint monitoring, centralized log collection, and security alert triage using the open-source Wazuh platform.**

---

## 📋 Project Summary

This project deploys a **Wazuh SIEM** environment (Manager + Dashboard + Agent) inside Oracle VirtualBox to showcase core SOC capabilities:

- **Agent deployment** — Installing and enrolling a Wazuh agent on a Rocky Linux VM
- **Centralized log collection** — Forwarding system events, authentication logs, and file integrity data to the Wazuh manager
- **Alert triage & severity analysis** — Reviewing real-time security alerts in the Wazuh dashboard and categorizing them by risk level
- **Service lifecycle management** — Managing the Wazuh agent via `systemd` and verifying its operational status

![Wazuh Agent Status](screenshots/agent-status.png)

## 🧰 Tech Stack

| Component       | Detail                       |
|-----------------|------------------------------|
| **OS**          | Rocky Linux (RHEL-based)     |
| **Hypervisor**  | Oracle VirtualBox            |
| **SIEM Platform** | Wazuh v4.14.6             |
| **Components**  | Wazuh Manager, Dashboard, Agent |
| **Architecture** | Agent → Manager → Dashboard |

## 🔧 Setup Overview

1. **Install the Wazuh agent** on your Rocky Linux VM using the official Wazuh repository
2. **Configure** `/var/ossec/etc/ossec.conf` with the manager IP address
3. **Start & verify** the agent with `systemctl start wazuh-agent`
4. **Confirm enrollment** — the agent appears as **Active** in the Wazuh Dashboard

📄 Full step-by-step instructions → [docs/setup.md](docs/setup.md)

## 📊 Alert Findings

Over a 24-hour observation period, the Wazuh dashboard reported:

| Severity | Count | Interpretation |
|----------|-------|----------------|
| 🔴 **Critical** | 0 | No immediate system compromise indicators |
| 🟠 **High**     | 0 | No direct exploitation attempts detected |
| 🟡 **Medium**   | 26 | Policy violations, repeated auth failures, minor FIM changes |
| 🔵 **Low**      | 25 | Informational events, system logs, normal user activity |

**Medium** alerts in this lab environment typically include repeated `sudo` failures, unexpected file integrity changes, and configured policy violations that warrant a SOC analyst's review.

**Low** alerts cover routine system events such as user logins/logouts, cron job executions, and service state transitions — valuable for establishing a baseline of "normal" behavior.

> 📊 Detailed alert severity breakdown → [docs/alerts-overview.md](docs/alerts-overview.md)

## 🧠 Skills Demonstrated

- ✅ **SIEM Configuration & Administration** — Installing and tuning the Wazuh platform
- ✅ **Agent–Manager Architecture** — Understanding how endpoints communicate with a central collector
- ✅ **Log Collection & Forwarding** — Configuring agent log collection policies via `ossec.conf`
- ✅ **Systemd Service Management** — Starting, enabling, and verifying the Wazuh agent
- ✅ **Alert Triage & Analysis** — Classifying security events by severity and identifying actionable signals
- ✅ **File Integrity Monitoring (FIM)** — Detecting changes to critical system files
- ✅ **SOC Workflow Readiness** — Building a repeatable monitoring lab for blue-team skill development

## 📁 Repository Structure

```
wazuh-siem-lab/
├── README.md
├── docs/
│   ├── setup.md
│   ├── architecture.md
│   └── alerts-overview.md
├── screenshots/
│   ├── agent-status.png
│   └── dashboard-overview.png
└── configs/
    └── ossec.conf
```

## 📌 Notes

- All IP addresses, hostnames, and credentials in configuration files have been replaced with placeholders for security.
- This lab runs **inside Oracle VirtualBox** — adjust firewall rules and networking if deploying on bare metal or a cloud VM.

---

> Built for portfolio and learning purposes. Part of ongoing SOC / blue-team training.
