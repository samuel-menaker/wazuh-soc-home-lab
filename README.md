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

## Detection Test #1: Multiple Windows Logon Failures

### What I Did
To verify that Windows Security logs were forwarding properly to the Wazuh server and triggering alerts, I ran a PowerShell loop on `win11-endpoint` to simulate 10 rapid failed login attempts using a non-existent user (`FakeAttacker`):
```powershell
1..10 | ForEach-Object { cmd /c "echo wrongpass | runas /user:FakeAttacker cmd.exe" }
