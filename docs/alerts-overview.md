# ⚠️ Alert Severity Levels & Observations

> An explanation of the Wazuh alert severity framework and what the observed alert counts mean from a SOC perspective.

---

## 🎚️ Wazuh Alert Severity Levels

Wazuh classifies alerts on a **0–15 scale**, grouped into four severity bands. Each rule in the Wazuh ruleset is assigned a level that determines where the alert falls.

| Level Range | Severity   | Color   | Meaning |
|-------------|------------|---------|---------|
| 0–4         | **Low**    | 🔵 Blue | Informational — routine events, no action needed alone |
| 5–8         | **Medium** | 🟡 Yellow| Suspicious activity — policy violations, repeated failures |
| 9–12        | **High**   | 🟠 Orange| Clear malicious indicators — exploitation attempts |
| 13–15       | **Critical** | 🔴 Red | Emergency — confirmed compromise, root access gained |

---

## 📊 Observed Alert Counts (24-hour window)

| Severity | Count | % of Total |
|----------|------:|-----------:|
| Critical  | 0     |  0.0% |
| High      | 0     |  0.0% |
| Medium    | 26    | 51.0% |
| Low       | 25    | 49.0% |
| **Total** | **51** | **100%** |

```
Low      ██████████████████████████████████████▋░░░░░░░░░░░░░░░░░░░░  25
Medium   █████████████████████████████████████████████▌░░░░░░░░░░░░░  26
High     ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   0
Critical ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   0
```

---

## 🔍 Alert Analysis

### Critical (0) — No Critical Events
No rule matches at levels 13–15 were triggered. In a lab environment this is expected, since no deliberate exploitation or privilege-escalation activity was conducted. **In a production SOC**, a single critical alert would warrant immediate investigation and possible incident response escalation.

### High (0) — No High-Severity Events
No exploitation attempts (e.g., SQL injection, remote code execution patterns) were detected. This aligns with the lab's goal of establishing a **baseline monitoring posture** rather than simulating attacks.

### Medium (26) — Notable Events
Medium-severity alerts (levels 5–8) are **the most actionable tier** in a SOC context — they are not emergencies, but they are where an analyst spends most of their time.

Common medium-severity events observed:

- **Multiple authentication failures** — Repeated `sudo` failures or SSH login attempts from unknown users may indicate a brute-force attempt or misconfiguration.
- **File integrity changes** — Wazuh's FIM module detected changes to monitored file paths. In a lab, this often reflects package updates (`yum update`) or config editing.
- **Policy violations** — SCA rules flagging non-compliant settings (e.g., password policy, open ports, firewall state).
- **Service state transitions** — Unexpected restarts of critical services.

> **SOC Triage Guidance**: Medium alerts are triaged daily. A single medium alert with no context is often informational; clusters of medium alerts from the same source (same host, same user, same time window) warrant escalation.

### Low (25) — Informational
Low-severity alerts (levels 0–4) cover the **steady-state noise** of an operating system:

- User login/logout events (`sshd`, `systemd-logind`)
- Cron job execution logs
- Process start/stop notifications
- Network connection logging (accepted sessions, DNS lookups)

> **SOC Triage Guidance**: Low alerts are aggregated into baselines. A sudden spike in low alerts from one host (e.g., 10× the daily average logins) could indicate lateral movement — the volume change is the signal, not the individual alert.

---

## 📈 What This Tells a Hiring Manager

The alert distribution — **zero critical/high, a healthy mix of medium and low** — is entirely normal for a freshly deployed lab monitoring a single, well-administered Rocky Linux VM. It demonstrates that:

1. ✅ The lab is **functioning correctly**: events are flowing, rules are firing, and the dashboard is displaying results.
2. ✅ The environment has a **stable baseline**: no unexpected service issues or false-positive storms.
3. ✅ The analyst (you) can **distinguish noise from signal**: you recognize that medium alerts are the SOC's working queue and low alerts are baseline activity.

To simulate higher-severity alerts in future iterations, consider:
- Running atomic red-team simulations (e.g., using [Atomic Red Team](https://atomicredteam.io/))
- Triggering known-IOC tests with tools like [Nemesis](https://github.com/Unit-259/Nemesis) or custom scripts
- Configuring Wazuh's **virustotal** integration for suspicious file hash lookups

---

## 🔗 Related Reading

- [Wazuh Rule-Level Classification](https://documentation.wazuh.com/current/user-manual/ruleset/rules/rule-level.html)
- [Wazuh File Integrity Monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)
- [Wazuh Security Configuration Assessment](https://documentation.wazuh.com/current/user-manual/capabilities/security-configuration-assessment/index.html)
