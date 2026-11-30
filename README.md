# Home SOC SIEM Lab — Wazuh Detection & Monitoring

A virtualized Security Operations Center (SOC) home lab built on **Arch Linux** using **QEMU/KVM** (`virt-manager`) to practice endpoint log collection, centralized SIEM monitoring, and alert verification.

## Lab Architecture & Network Topology
All virtual machines communicate over an isolated `192.168.122.0/24` NAT virtual bridge (`virbr0`):

| Hostname | OS / Platform | IP Address | Role |
| :--- | :--- | :--- | :--- |
| `arch-host` | Arch Linux (QEMU/KVM) | `192.168.122.1` | Hypervisor & Analyst Workstation |
| `siem-server` | Ubuntu Server 24.04 LTS | `192.168.122.50` | Wazuh Manager, Indexer & Dashboard (Docker) |
| `win11-endpoint` | Windows 11 | `192.168.122.60` | Monitored Endpoint (Wazuh Agent) |
| `attacker-vm` *(Planned)* | Arch Linux | `192.168.122.70` | Attack Simulation Node |

---

### SIEM Stack Deployment (Docker)
The Wazuh platform runs as a multi-container Docker Compose stack on `siem-server` (Ubuntu 24.04 LTS), separating log ingestion, indexing, and visualization into three services:
* **`wazuh.manager`:** Receives encrypted endpoint telemetry (`TCP 1514`) and handles agent enrollment (`TCP 1515`).
* **`wazuh.indexer`:** OpenSearch-based engine that indexes and stores parsed security events.
* **`wazuh.dashboard`:** Web UI (`HTTPS 443`) for alert triage, threat hunting, and MITRE ATT&CK mapping.
---
> 📄 **Full Deployment Guide:** See [docs/siem-deployment.md](docs/siem-deployment.md) for host prerequisites, kernel tuning, and container setup steps.
---

## Detection Test #1: Multiple Windows Logon Failures

### What I Did
To verify that Windows Security logs were forwarding properly to the Wazuh server and triggering alerts, I ran a PowerShell loop on `win11-endpoint` to simulate 10 rapid failed login attempts using a non-existent user (`FakeAttacker`):
```powershell
1..10 | ForEach-Object { cmd /c "echo wrongpass | runas /user:FakeAttacker cmd.exe" }
```

### What Wazuh Detected
* **Individual Events:** Each failed login generated Windows Event ID `4625` (*An account failed to log on*), which Wazuh logged under its internal **Rule `60122`** (Severity Level 5).
* **Escalated Alert (`Rule 60204`):** As shown in the alert inspection below, once the failure frequency hit `8` attempts (`rule.frequency: 8`), Wazuh correlated them into a single high-severity alert (**Rule `60204`** — *Multiple Windows Logon Failures*, `rule.level: 10`).
* **Alert Categorization:** Wazuh automatically tagged the event under the `authentication_failures` rule group and mapped it to standard brute-force behavior (`T1110` — *Credential Access*).

![Rule 60204 Alert Details](screenshots/02-alert-rule-60204-brute-force.png)

---

## Infrastructure & Telemetry Challenges Solved

Building a reliable SIEM pipeline required diagnosing and fixing several real-world environment issues:

1. **Host Firewall Forwarding for Virtual Bridge (`virbr0`)**
   * **Problem:** Virtual machines on the `192.168.122.0/24` NAT network could communicate locally with the host, but outbound internet access and routed traffic were blocked by the Arch Linux host firewall.
   * **Fix:** Added explicit firewall forwarding rules allowing routed traffic to and from the `virbr0` virtual network interface.
   * **Why It Matters:** Demonstrates practical Linux networking and firewall configuration (`FORWARD` chain / NAT routing) required for VMs to pull security packages, threat feeds, and updates safely.

2. **Endpoint Network Connectivity & Static Addressing**
   * **Problem:** The Windows 11 VM failed to pull a DHCP address (`169.254.x.x`) because fresh Windows installs lack VirtIO virtual network drivers.
   * **Fix:** Installed the VirtIO network drivers (`virtio-win.iso`) and assigned a static IP (`192.168.122.60/24`).
   * **Why It Matters:** Ensures the Wazuh agent maintains a stable, predictable connection to the SIEM server across VM reboots and snapshots.

3. **SIEM Clock Synchronization & Alert Visibility**
   * **Problem:** Pausing and resuming VMs caused the Ubuntu SIEM server's clock to fall behind real time, hiding live incoming alerts from the dashboard's *Last 24 hours* view.
   * **Fix:** Configured the `Asia/Jerusalem` timezone and used `chrony` (`chronyc makestep`) to force immediate time synchronization.
   * **Why It Matters:** Accurate time sync (NTP) across endpoints and SIEM servers is critical in SOC operations so log timestamps align during incident investigation.

---

## Roadmap
- [x] Deploy Dockerized single-node Wazuh SIEM stack on Ubuntu Server
- [x] Enroll Windows 11 endpoint agent and verify Event ID `4625` / Rule `60204` alerting
- [ ] Install **Sysmon** for granular process creation and network connection logs
- [ ] Deploy Arch Linux attacker VM (`192.168.122.70`) for Nmap scans and credential simulations
- [ ] Write custom Wazuh detection rules (`local_rules.xml`) and tune false positives
