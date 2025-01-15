1. Core features & Non-function requirements

* LS
* LT
* Latency-sensitive (LS):
* Latency-tolerant (LT):
* Best-effort (BE): fresh, consistency

Rules of thumb
* Redis 1M RPS/node, 500M RPS/cluster [1]
* Redis p50 <1ms, p99 <10ms
* RDS and DynamoDB p50 <10ms, p99 <100ms

2. High level Design

* APIs: R. oriented REST, F. oriented RPC, ...
* High-level System diagram
* Data models (schemas)
* Scale estimate

3. Detailed Design

* Scaling bottlenecks
* HA options: redundancy

Regional partitions
* us-central1, east1, west1
* europe-west1 (NL)
* asia-east1 (TW)

4. Cross-cutting Concerns

* System metrics: Prometheus, Grafana
* Real-time events: Flink, alerts & monitors
* Data pipelines
* ML pipelines

---

Auto-scale & Health checks: from control plane
* Liveness to restart unhealthy instances.
* Readiness to direct traffic to healthy ones.