## 📄 Module 04: Dashboard Metrics (/src/air_quality/04_dashboard_metrics/)
This final module consolidates all sensor telemetry into structured interfaces, connecting individual sensor nodes into an enterprise-ready observability cluster.

### 📄 Exercise 4.1: [Local Web Server & REST API](api_server) (api_server.cpp)
* **Concepts**: Embedded HTTP server routing, JSON payload serialization, REST client polling.
* **Description**: Implements an on-device web server that formats environmental telemetry into structured JSON documents for local web dashboards and application clients.

### 📄 Exercise 4.2: [Prometheus Metrics Exporter](prometheus_metrics) (prometheus_metrics.cpp)
* **Concepts**: Prometheus text exposition format, metric types, automated cluster scraping.
* **Description**: Exposes live sensor measurements using standard Prometheus gauge metrics, allowing centralized infrastructure monitoring engines to scrape node telemetry directly.