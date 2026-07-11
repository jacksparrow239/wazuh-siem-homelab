# Agent Deployment

## Overview

Agents were deployed to a mix of endpoint types to simulate a realistic mixed environment: physical laptops and additional VMs, all reporting into the single Wazuh manager VM on Proxmox. Enrollment for all endpoints followed the [official Wazuh agent installation process](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html), pointing each agent at the manager's static IP.

Because the manager was given a static IP during setup, every agent could be pointed at one fixed address (`WAZUH_MANAGER="<STATIC_MANAGER_IP>"`) without worrying about that address changing later and breaking the connection.

## Linux Agents (VMs)

Installed using the package manager with the manager's static IP passed as an environment variable, per Wazuh's official install instructions:

```bash
WAZUH_MANAGER="<STATIC_MANAGER_IP>" yum install wazuh-agent
# (or apt install wazuh-agent on Debian/Ubuntu-based systems, after adding the Wazuh repo)

sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

## Windows Agents (Physical Laptop)

Installed using the official `.msi` package, again pointing the agent at the manager's static IP:

```powershell
wazuh-agent-<version>.msi /q WAZUH_MANAGER="<STATIC_MANAGER_IP>"
NET START WazuhSvc
```

## Enrollment Verification

For every agent, the process was:
1. Install the agent package with the manager's static IP specified
2. Start (or enable + start) the agent service
3. Check the **Agents** view in the Wazuh dashboard to confirm the new agent appears
4. Confirm status shows **Active** rather than "Never connected" or "Disconnected"
5. Watch for incoming events/log data from that agent to confirm it wasn't just "connected" but actually forwarding data

## Notes

- Because the manager had a static IP set up front, agent enrollment across both the physical laptop and the VMs was consistent  -  no re-enrollment was needed due to a shifting manager address
- Total time to install the manager and get all agents (physical + virtual) enrolled and reporting: **approximately 1 hour**

## Resources Used

- Official Wazuh agent installation guide: https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html
