
# Aruba 2930f Network Automation (Ansible & Python/Netmiko)

Automated network management, configuration deployment, and state verification for **HPE Aruba 2930f (AOS-Switch)** switches using **Ansible** and **Python (Netmiko)**.

---

## Overview

Managing campus and access switches manually via CLI is slow and prone to human error. This repository provides repeatable automation workflows to connect to Aruba 2920 switches, collect operational state, and apply standardized changes safely.

### Key Workflows
* **Inventory & Connectivity:** Target Aruba 2920 switches over SSH (`network_cli`) or REST API (`local`) depending on the task.
* **Automated Changes & Validation:** Push VLAN, interface, and service configurations cleanly and verify device state afterward.

---

## Tech Stack & Tools

* **Hardware Target:** HPE Aruba 2920 Switch Series (AOS-Switch)
* **Automation Frameworks:** [Ansible](https://docs.ansible.com/) & [Python](https://www.python.org/)
* **SSH Automation Library:** [Netmiko](https://github.com/ktbyers/netmiko)
* **Aruba Ansible Collection:** [`arubanetworks.aos_switch`](https://github.com/aruba/aos-switch-ansible-collection)
* **Version Control:** Git & GitHub

---

## Repository Structure

```text
.
├── ansible/
│   ├── inventory/
│   │   └── hosts.yml          # Switch IPs, groups, and connection variables
│   ├── group_vars/
│   │   └── aruba2920.yml      # Platform/group settings & vault-encrypted vars
│   └── playbooks/
│       └── configure.yml      # Apply switch configurations
├── scripts/
│   └── ...                    # Python / Netmiko helper scripts
└── README.md
