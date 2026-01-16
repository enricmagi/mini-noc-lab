#Operational & Chaos Scripts

This directory contains automation and chaos engineering scripts used to validate the reliability of the monitoring stack.

The goal of these scripts is to **simulate production failures** (CPU saturation, Network latency, Service downtime) to verify that Prometheus alerts trigger correctly and notifications reach Alertmanager.

---

## 📂 Available Tools

### 1. CPU Stress Test (`cpu_stress.py`)
A Python script designed to generate synthetic load on all available CPU cores using the `multiprocessing` library.

* **Operational Use Case:** Triggers the `HighCPULoad` alert in Prometheus.
* **Target Metric:** `node_load1` and `node_cpu_seconds_total`.
* **Usage:**
    ```bash
    python3 scripts/cpu_stress.py
    ```
* **Safety Mechanism:** The script captures `SIGINT`. Press **CTRL+C** to immediately terminate all child processes and restore system stability.

---

## ⚠️ Disclaimer
These scripts are intended for **educational and laboratory use only**. Do not execute them in a production environment without proper isolation (cgroups/namespaces) or authorization.
