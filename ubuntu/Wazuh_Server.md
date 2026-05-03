# Wazuh Server — Setup & Configuration

## Installation

### Downloading and running the installer

First, I downloaded the official Wazuh installation script and made it executable:

```bash
cd Downloads
curl -so wazuh-install.sh https://packages.wazuh.com/4.x/wazuh-install.sh
sudo chmod +x wazuh-install.sh
sudo ./wazuh-install.sh -a -i
```

- `-a` — runs the all-in-one installation (Wazuh manager, indexer, and dashboard on a single node)
- `-i` — ignores the OS version check (more on why below)

![Wazuh installation output](./img/Screenshot%202026-05-02%20203632.png)

### Issues I ran into

**1. OS version not whitelisted**
My Ubuntu version (latest at the time) wasn't on Wazuh's supported list, so the installer refused to proceed. I used the `-i` flag to force the installation past that check.

**2. Installation failed due to low RAM**
Even after bypassing the OS check, the install still failed. To figure out what went wrong, I checked the installation logs:

```bash
sudo cat /var/log/wazuh-install.log
```

Turns out the machine didn't have enough RAM for the all-in-one setup. *(Wazuh recommends at least 4 GB for this configuration.)*

![Installation log showing the error](./img/Screenshot%202026-05-02%20203918.png)

---

## Accessing the Wazuh Dashboard

Once the installation succeeds, the Wazuh dashboard is available over HTTPS on port 443:

```
https://localhost:443
```

Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.5-1.msi -OutFile
${env. tmp}\wazuh-agent; msiexec.exe /i ${env.tmp}\wazuh-agent /q WAZUH_MANAGER='10.10.10.1'
WAZUH_AGENT_NAME='windows_agent' WAZUH_REGISTRATION_SERVER='10.10.10.1'