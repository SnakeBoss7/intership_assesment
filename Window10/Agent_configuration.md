# Wazuh Agent — Windows 10 Setup

## Agent Installation

Wazuh agents can be installed manually, but the easier route is using the **Deploy new agent** wizard built into the Wazuh dashboard. That's what I did here.

### Step 1 — Open the Deploy Agent wizard

From the Wazuh dashboard, go to **Agents → Deploy new agent**. Select the target OS (Windows in my case) and fill in the server address. `10.10.10.1` (IP of Wazuh server)

![Wazuh Deploy Agent Tab](./img/Screenshot%202026-05-02%20210816.png)

### Step 2 — Run the generated command on the Windows machine

The wizard gives you a PowerShell one-liner that downloads the agent MSI, installs it, and registers it with the Wazuh manager — all in one go. I ran it in an **Administrator PowerShell** on my Win10 VM:

![Win10](./img/Screenshot%202026-05-02%20211230.png)

After installation, start the agent service:

```powershell
net start WazuhSvc
```

### Step 3 — Verify the agent is connected

Back on the Wazuh dashboard, the **Win10** agent shows up as **active** with full coverage:

![Wazuh Agents tab showing the Win10 agent connected and active](./img/Screenshot%202026-05-02%20211201.png)
