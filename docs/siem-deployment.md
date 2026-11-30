# Wazuh SIEM Deployment Guide (Docker)

This guide documents the single-node Docker Compose deployment of Wazuh running on `siem-server` (`192.168.122.50`, Ubuntu Server 24.04 LTS).

---

## 1. Host Prerequisites & Kernel Tuning
The Wazuh Indexer relies on OpenSearch, which requires increasing the Linux kernel's virtual memory map limit (`vm.max_map_count`) before container startup so memory-mapped index files do not crash:

```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```

---

## 2. Container Architecture & Network Ports
The stack separates log analysis, indexing, and the web interface across three isolated containers:

| Container | Internal Role | Exposed Ports |
| :--- | :--- | :--- |
| `single-node-wazuh.manager-1` | Log parsing, rules engine, and agent management | `1514/tcp` (agent events), `1515/tcp` (enrollment), `55000/tcp` (API) |
| `single-node-wazuh.indexer-1` | OpenSearch-based event storage and search indexing | `9200/tcp` |
| `single-node-wazuh.dashboard-1` | Analyst web UI for alert triage and MITRE mapping | `443/tcp` (HTTPS) |

---

## 3. Deployment Steps
1. **Clone the official Wazuh Docker repository:**
   ```bash
   git clone [https://github.com/wazuh/wazuh-docker.git](https://github.com/wazuh/wazuh-docker.git) -b v4.9.2
   cd wazuh-docker/single-node
   ```
   *(Note: Update `-b v4.9.2` if you deployed a different `v4.x` release.)*

2. **Generate self-signed SSL certificates for internal node-to-node encryption:**
   ```bash
   docker compose -f generate-indexer-certs.yml run --rm generator
   ```

3. **Start the SIEM stack in detached mode:**
   ```bash
   docker compose up -d
   ```

4. **Verify container health:**
   ```bash
   docker compose ps
   ```
   Confirm all three containers (`manager`, `indexer`, and `dashboard`) show a status of `Up`, and access the dashboard at `https://192.168.122.50`.
