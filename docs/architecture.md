# 🏗️ Architecture — Wazuh Agent, Manager & Dashboard

> An overview of how the three core Wazuh components communicate and the data flow from endpoint to analyst.

---

## 📐 High-Level Architecture

```
┌─────────────────────────┐          ┌──────────────────────────────┐       ┌─────────────────────┐
│   🖥️ Rocky Linux VM     │          │      ☁️ Wazuh Manager         │       │   📊 Wazuh Dashboard │
│    (Wazuh Agent)        │          │    (Central Collector)       │       │    (Analyst UI)     │
│                         │  1514/TCP │                              │       │                      │
│  ● Log collection       │──────────▶  ● Event parsing & decoding  │──────▶│  ● Alert viewer     │
│  ● File integrity (FIM) │   agent   │  ● Rule engine & alerting   │  API  │  ● Agent management │
│  ● Security scanning    │  data     │  ● Log indexing (Opensearch) │       │  ● Compliance dash  │
│  ● Config assessment    │          │  ● Agent key management      │       │  ● Reporting        │
│                         │          │  ● Vulnerability detection   │       │                      │
└─────────────────────────┘          └──────────────────────────────┘       └─────────────────────┘
                                              │
                                              │ 1515/TCP (optional)
                                              │
                                              │ Agent enrollment
                                              ▼
                                     ┌──────────────────┐
                                     │  Agent Keys DB   │
                                     │ (client.keys)    │
                                     └──────────────────┘
```

---

## 🔄 Data Flow

### 1. Agent-Side Collection
The Wazuh agent runs on the monitored Rocky Linux VM and collects:
- **System logs** — `/var/log/messages`, `/var/log/secure` (auth), `/var/log/maillog`
- **File Integrity Monitoring (FIM)** — hashes and checksums of monitored files, checked periodically
- **Security Configuration Assessment (SCA)** — compares system configuration against CIS benchmarks
- **Process and network state** — running processes, open ports, listening services

### 2. Agent → Manager Communication
- The agent sends **compressed, encrypted** event data to the manager over **TCP port 1514**
- Each message is signed using a pre-shared key stored in `/var/ossec/etc/client.keys`
- The manager acknowledges received events and can request additional data (e.g., FIM scans)

### 3. Manager Processing
The Wazuh manager:
- **Decodes** incoming logs using predefined and custom decoders
- **Applies rules** from `/var/ossec/ruleset/` — each rule maps to a severity level (0–15)
- **Generates alerts** when event patterns match suspicious activity
- **Indexes** alerts into OpenSearch (internal or external)
- **Manages agent keys** — enrolls new agents via port `1515` (authd)

### 4. Dashboard Visualization
The Wazuh Dashboard connects to the manager via its **RESTful API** (port `55000` by default) and:
- Queries alert data from the OpenSearch index
- Renders dashboards, agent status tables, and severity charts
- Provides administrative interfaces for agent management and rule tuning

---

## 🧩 Component Details

### Wazuh Agent (`wazuh-agent`)
- **Service**: `wazuh-agent.service` (systemd)
- **Config**: `/var/ossec/etc/ossec.conf`
- **Binaries**: `/var/ossec/bin/` — agentd, execd, syscheckd, logcollector, etc.
- **Key file**: `/var/ossec/etc/client.keys`
- **Logs**: `/var/ossec/logs/ossec.log`
- **Enrollment port**: 1515/TCP (one-time registration)
- **Data port**: 1514/TCP (continuous event forwarding)

### Wazuh Manager (`wazuh-manager`)
- **Service**: `wazuh-manager.service` (systemd)
- **Config**: `/var/ossec/etc/ossec.conf` (manager context)
- **Rule set**: `/var/ossec/ruleset/rules/`
- **Decoders**: `/var/ossec/ruleset/decoders/`
- **Alert output**: `/var/ossec/logs/alerts/alerts.json`
- **Default ports**: 1514/TCP (agent data), 1515/TCP (enrollment), 55000/TCP (API)

### Wazuh Dashboard
- **Web UI** served by the Wazuh dashboard plugin (OpenSearch Dashboards based)
- **Access**: `https://<DASHBOARD_IP>` (default port 443)
- **Backend**: Wazuh API (port 55000) + OpenSearch (port 9200)

---

## 🛡️ Security Considerations in This Lab

- Network is **NAT + Host-Only** on VirtualBox — the manager is not exposed to the internet
- Agent keys are stored encrypted; the `client.keys` file should have restricted permissions (`640`)
- Dashboard access is HTTPS with a self-signed certificate
- Logs are retained inside the VM (no external forwarding configured in this lab)

---

## 📚 References

- [Wazuh Architecture Overview](https://documentation.wazuh.com/current/getting-started/architecture.html)
- [Wazuh Agent/Manager Communication](https://documentation.wazuh.com/current/user-manual/agent-enrollment/index.html)
