# Wazuh SIEM Homelab

A self-hosted Security Information and Event Management (SIEM) deployment built on Proxmox, using Wazuh to centralize log collection, file integrity monitoring, and threat detection across physical and virtual endpoints.

## Project Summary

I deployed a Wazuh SIEM manager on a Proxmox virtual machine and enrolled agents across a mix of physical laptops and additional VMs. The goal was to build hands-on experience with SIEM architecture, agent management, log ingestion, and alert triage  -  the same fundamentals used in SOC analyst and security engineering roles.

## Why I Built This

- Learn how a SIEM ingests, normalizes, and correlates log data in practice, not just in theory
- Get hands-on with agent deployment across different OS types and endpoint types (bare metal vs. virtualized)
- Build a home detection lab I can use to generate, observe, and investigate real alerts
- Produce a documented project for my security portfolio

## Tech Stack

| Component        | Details                          |
|-------------------|-----------------------------------|
| Hypervisor        | Proxmox VE                        |
| SIEM Platform     | Wazuh  -  all-in-one install (manager + indexer + dashboard on one VM) |
| Manager OS        | Ubuntu Server (64-bit), configured with a static IP |
| Agents            | Physical laptop(s) + additional VMs |
| Install method     | Wazuh's official assisted installer (`wazuh-install.sh -a`) |

## Architecture

See [docs/architecture.md](docs/architecture.md) for the full network layout and design decisions.

```
[Physical Laptop Agent]   [VM Agent 1]   [VM Agent 2]
            \                  |                /
             \                 |               /
              v                v              v
                    [Wazuh Manager VM]
                     (Proxmox-hosted)
                            |
                            v
                  [Wazuh Dashboard / UI]
```

## Documentation

- [Architecture](docs/architecture.md)  -  network layout and design rationale
- [Installation](docs/installation.md)  -  Proxmox VM + Wazuh manager setup
- [Agent Deployment](docs/agent-deployment.md)  -  enrolling physical and virtual endpoints
- [Use Cases / Detections](docs/use-cases.md)  -  real alerts observed and what they mean

## Screenshots

See [screenshots/](screenshots/) for dashboard views, alert examples, and agent status.

## Lessons Learned

- Giving the Wazuh manager VM a **static IP** up front paid off immediately  -  every agent (laptop or VM) could be pointed at one fixed address for enrollment, with no risk of the manager's address changing later and breaking agent connectivity
- The official all-in-one installer (`wazuh-install.sh -a`) made the manager/indexer/dashboard setup fast and low-friction compared to a manual, component-by-component install
- End-to-end  -  provisioning the manager VM, installing Wazuh, and enrolling all agents (physical + virtual)  -  took about **1 hour**

## Next Steps

- [ ] Add custom detection rules
- [ ] Integrate threat intel feed
- [ ] Set up email/Slack alerting
- [ ] Expand agent coverage

---

**Note:** All configuration files in this repo have been sanitized. Real IP addresses, hostnames, and credentials have been replaced with placeholders.
