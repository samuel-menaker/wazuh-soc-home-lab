```powershell
1..10 | ForEach-Object { cmd /c "echo wrongpass | runas /user:FakeAttacker cmd.exe" }
```

### What Wazuh Detected
* **Individual Events:** Each failed login generated Windows Event ID `4625` (*An account failed to log on*), which Wazuh logged under its internal **Rule `60122`** (Severity Level 5).
* **Escalated Alert (`Rule 60204`):** As shown in the alert inspection below, once the failure frequency hit `8` attempts (`rule.frequency: 8`), Wazuh correlated them into a single high-severity alert (**Rule `60204`** — *Multiple Windows Logon Failures*, `rule.level: 10`).
* **Alert Categorization:** Wazuh automatically tagged the event under the `authentication_failures` rule group and mapped it to standard brute-force behavior (`T1110` — *Credential Access*).

![Rule 60204 Alert Details](screenshots/02-alert-rule-60204-brute-force.png)

---

## Troubleshooting & Issues Resolved

1. **Windows 11 VM Failing to Obtain an IP via DHCP (`169.254.x.x`):**
   * **Cause:** Fresh Windows 11 installations lack VirtIO paravirtualized network drivers, leaving the virtual network adapter uninitialized and unable to reach `virbr0` DHCP.
   * **Resolution:** Mounted the `virtio-win.iso` image, installed the VirtIO network drivers via Device Manager, and configured a static IP (`192.168.122.60/24`, Gateway `192.168.122.1`) so the address stays consistent across VM snapshots.
2. **VM Clock Drift Hiding Live Alerts in the Dashboard:**
   * **Cause:** Pausing and resuming VMs caused `siem-server`'s clock to fall four days behind real time (`2026-11-25` vs. `2026-11-29`), causing Wazuh's default *Last 24 hours* filter to hide newly ingested events even though they were arriving in `alerts.json`.
   * **Resolution:** Set the `Asia/Jerusalem` timezone, installed `chrony` with `chronyc makestep` to step the clock immediately, and restarted the Wazuh Docker containers.
3. **Windows Update Contention Prior to Snapshotting:**
   * **Cause:** Background `wuauserv` update tasks spiked CPU usage and queued updates during clean shutdowns.
   * **Resolution:** Disabled automatic updates via Registry policy (`NoAutoUpdate=1`) and permanently stopped/disabled `wuauserv` before capturing the baseline snapshot.

---

## Roadmap
- [x] Deploy Dockerized single-node Wazuh SIEM stack on Ubuntu Server
- [x] Enroll Windows 11 endpoint agent and verify Event ID `4625` / Rule `60204` alerting
- [ ] Install **Sysmon** for granular process creation and network connection logs
- [ ] Deploy Arch Linux attacker VM (`192.168.122.70`) for Nmap scans and credential simulations
- [ ] Write custom Wazuh detection rules (`local_rules.xml`) and tune false positives
