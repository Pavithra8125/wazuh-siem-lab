# 🛠️ Setup Guide — Wazuh Agent Installation & Configuration

> Step-by-step instructions for installing, configuring, and verifying the Wazuh agent on Rocky Linux after the Wazuh manager and dashboard are already deployed.

---

## Prerequisites

- A running **Wazuh manager** instance (reachable from the agent VM)
- A running **Wazuh dashboard** (for verifying enrollment)
- Root or `sudo` access on the Rocky Linux agent VM
- Network connectivity between the agent and the manager (default port: `1514` TCP/UDP, `1515` TCP for enrollment)

---

## Step 1 — Install the Wazuh Agent

Connect to your Rocky Linux VM and run:

```bash
# Import the Wazuh GPG key
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && chmod 644 /usr/share/keyrings/wazuh.gpg

# Add the Wazuh repository
cat << EOF | tee /etc/yum.repos.d/wazuh.repo
[wazuh]
gpgcheck=1
gpgkey=https://packages.wazuh.com/key/GPG-KEY-WAZUH
enabled=1
name=EL-\$releasever - Wazuh
baseurl=https://packages.wazuh.com/4.x/yum/
protect=1
EOF

# Install the agent
dnf install -y wazuh-agent
```

> ⚠️ Wazuh agent version should match your manager version (v4.14.6 in this lab).

---

## Step 2 — Configure the Agent

Edit the main configuration file at `/var/ossec/etc/ossec.conf`:

```bash
vim /var/ossec/etc/ossec.conf
```

Locate the `<client>` section and set the manager IP address:

```xml
<client>
  <server>
    <address><YOUR_MANAGER_IP></address>          <!-- Replace with your Wazuh manager IP -->
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
</client>
```

If the agent needs to connect through a specific interface or behind NAT, you can also configure:

```xml
<client>
  <server>
    <address><YOUR_MANAGER_IP></address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
  <config-profile>rocky</config-profile>
</client>
```

> 🔒 A fully sanitized example `ossec.conf` is available in the [`configs/`](../configs/ossec.conf) directory of this repo.

### (Optional) Add Custom Log Locations

Wazuh monitors standard system logs by default. To add additional log sources, append entries inside `<syscheck>` and `<localfile>`:

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/messages</location>
</localfile>

<localfile>
  <log_format>command</log_format>
  <command>df -h</command>
  <frequency>360</frequency>
</localfile>
```

---

## Step 3 — Enroll the Agent

The agent registers with the manager either automatically (if `agent-auth` is enabled) or manually:

```bash
/var/ossec/bin/agent-auth -m <YOUR_MANAGER_IP> -p 1515
```

If successful you'll see:
```
INFO: Connected to <YOUR_MANAGER_IP>:1515
INFO: Request received correctly
INFO: Agent key generated
```

> On the manager side, ensure ` agents` in `/var/ossec/etc/ossec.conf` is configured to listen on port `1515` and the API is running.

---

## Step 4 — Start and Enable the Service

Enable and start the Wazuh agent via `systemd`:

```bash
systemctl daemon-reload
systemctl enable wazuh-agent
systemctl start wazuh-agent
```

Check the service status:

```bash
systemctl status wazuh-agent
```

Expected output:

```
● wazuh-agent.service - Wazuh agent
   Loaded: loaded (/usr/lib/systemd/system/wazuh-agent.service; enabled; preset: disabled)
   Active: active (running) since ...
 Main PID: <PID> (wazuh-agentd)
    Tasks: 4 (limit: <limit>)
   Memory: ...
   CGroup: /system.slice/wazuh-agent.service
           ├─<PID> /var/ossec/bin/wazuh-agentd
           └─<PID> /var/ossec/bin/wazuh-agentd
```

---

## Step 5 — Verify on the Dashboard

1. Open your Wazuh Dashboard in a browser at `https://<YOUR_DASHBOARD_IP>`
2. Navigate to **Agents** → **Manage Agents**
3. Confirm the new agent appears with status **Active** and a green check mark

> If the agent shows as **Disconnected** or **Never connected**, verify:
> - Firewall rules allow outbound traffic on ports `1514/TCP` and `1515/TCP`
> - The manager IP in `ossec.conf` is correct
> - The agent key is properly registered (`/var/ossec/etc/client.keys`)

![Agent Status Screenshot](../screenshots/agent-status.png)

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Agent won't start | SELinux / AppArmor | Check `ausearch -m avc` for denials; temporarily setenforce 0 to test |
| Dashboard shows "Disconnected" | Port 1514 blocked | `firewall-cmd --add-port 1514/tcp --permanent && firewall-cmd --reload` |
| Authentication fails | Manager not listening on 1515 | Ensure `<auth>` block exists in manager's ossec.conf |
| Agent shows "Pending" | Key not accepted | Run `agent-auth` or manually add the key to `/var/ossec/etc/client.keys` |

---

## References

- [Wazuh 4.x Installation Guide](https://documentation.wazuh.com/current/installation-guide/index.html)
- [Wazuh Agent Configuration Reference](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/index.html)
