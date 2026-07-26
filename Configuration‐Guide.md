[🏠 Home](Home) > **🔐 Configuration Guide**
---

# 🔐 Configuration Management & Security Standards

> **Protocol Overview:** `esp-fusion-sense` implements a **Zero-Leak Credential Standard**. Sensitive operating parameters are strictly decoupled from source code using structured TOML configuration profiles.

---

## 📂 1. Configuration Paradigm
To prevent accidental exposure of network credentials, private API keys, and node-specific identifiers, the firmware relies on a local configuration file that is explicitly ignored by version control.

* **Template File:** `config.toml.example` (Committed to repository for structural reference)
* **Active Profile:** `config.toml` (Ignored via `.gitignore`; deployed locally on the development host)

---

## 📝 2. Reference Schema (`config.toml.example`)

```toml
[wifi]
ssid = "SOHO_LAN_SECURE"
password = "CHANGE_ME_TO_ACTUAL_PASSWORD"
hostname_prefix = "esp-fusion-node"

[mqtt]
broker_ip = "192.168.1.100"
broker_port = 1883
telemetry_topic = "telemetry/fusion-sense/heartbeat"
keep_alive_interval = 60

[sensors.mmwave]
enabled = true
baud_rate = 115200
sensitivity_threshold = 75

[sensors.environmental]
enabled = true
polling_rate_ms = 5000