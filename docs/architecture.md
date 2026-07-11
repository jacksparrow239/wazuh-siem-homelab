# Architecture

## Overview

This lab runs a Wazuh SIEM manager as a virtual machine on a Proxmox VE host. Endpoints  -  a mix of physical laptops and additional VMs  -  run the Wazuh agent and forward logs and telemetry to the manager for analysis, correlation, and alerting.

## Network Layout

> IPs below are placeholders  -  real addresses are not published in this repo.

| Device                | Role            | IP (placeholder) |
|-----------------------|-----------------|-------------------|
| Proxmox Host          | Hypervisor      | 192.168.1.10      |
| Wazuh Manager VM      | SIEM Manager (static IP) | 192.168.1.20 |
| Physical Laptop       | Agent           | 192.168.1.30      |
| VM Agent(s)           | Agent           | 192.168.1.4x      |

## Design Decisions

- **Why Proxmox:** Used as the hypervisor to keep the Wazuh manager isolated from other homelab services on its own VM, with the ability to snapshot before making changes
- **Static IP for the manager:** The Wazuh manager was assigned a static IP rather than relying on DHCP. Since every agent needs to be pointed at the manager's address (`WAZUH_MANAGER=<IP>`), a static IP means agents never lose their connection to the manager due to an address change  -  this was the one piece of the setup that needed manual configuration beyond following the standard install steps
- **Physical vs. virtual agents:** Including a physical laptop alongside VM agents ensured the lab wasn't just monitoring virtual traffic  -  it validated that the manager could reliably collect from a real endpoint on the network, not only guests on the same Proxmox host

## Data Flow

1. Agents collect logs, file integrity events, and system telemetry
2. Agents forward data to the Wazuh manager over the agent-manager encrypted channel
3. The manager analyzes and correlates events against Wazuh's ruleset
4. Alerts are indexed and surfaced in the Wazuh dashboard
5. _(optional/future)_ Alerts forwarded to email/Slack/other notification channel
