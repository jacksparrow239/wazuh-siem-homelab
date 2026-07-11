# Installation

## 1. Proxmox VM Provisioning

The Wazuh manager was deployed as a virtual machine on a Proxmox VE host rather than bare metal, to keep it isolated from other homelab services and to take advantage of Proxmox snapshots in case anything needed to be rolled back during setup.

- **Hypervisor:** Proxmox VE
- **OS:** Ubuntu Server (64-bit)  -  required for the Wazuh central components, which need a 64-bit Intel/AMD/ARM Linux host
- **Networking:** Configured with a **static IP** on the local network so agents would always have a consistent, predictable address to report to (rather than relying on DHCP, which could change the manager's address and break agent connectivity)

Steps taken:
1. Created a new VM in Proxmox and installed Ubuntu Server as the guest OS
2. Applied OS updates (`sudo apt update && sudo apt upgrade -y`)
3. Configured a static IP address for the VM so the Wazuh server would have a fixed address on the network
4. Confirmed the VM could reach the internet (needed to pull Wazuh packages)

## 2. Wazuh Manager Installation (All-in-One Quickstart)

Per the [official Wazuh quickstart guide](https://documentation.wazuh.com/current/quickstart.html), the manager, indexer, and dashboard were all installed on the same VM using Wazuh's assisted installer. This is the officially recommended method for single-host deployments monitoring up to ~100 endpoints, which fits a homelab use case well.

```bash
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

The `-a` flag tells the installer to deploy all three central components (indexer, server, dashboard) together on one host.

Once complete, the installer prints the dashboard URL and the auto-generated `admin` password:

```
INFO: --- Summary ---
INFO: You can access the web interface https://<WAZUH_DASHBOARD_IP>
User: admin
Password: <ADMIN_PASSWORD>
```

**Retrieving credentials again later:** all indexer/API passwords are stored in `wazuh-passwords.txt` inside `wazuh-install-files.tar`, retrievable with:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

> Credentials were saved securely outside this repo  -  never commit `wazuh-passwords.txt` or any file containing the admin password.

## 3. Dashboard Access

- Dashboard URL: `https://<manager-ip>` (placeholder  -  real IP not published)
- On first access, the browser shows a certificate warning because the installer generates a self-signed certificate  -  this is expected behavior, not an error
- Logged in with the `admin` account using the generated password

## 4. Post-Install Notes

- Disabled the Wazuh package repositories after installation to prevent unattended/accidental upgrades, per Wazuh's own recommendation
- Total setup time for the manager + agent enrollment: **about 1 hour**

## Resources Used

- Official Wazuh quickstart: https://documentation.wazuh.com/current/quickstart.html
- Official Wazuh installation guide: https://documentation.wazuh.com/current/installation-guide/index.html
