```
Rate Limiter Service Design

1a) Core features and non-functional requirements
* BE CRUDL rate limit resources: API calls, user actions, resources, ...
* LT CRUDL rate limit policies: 
  * token bucket (burst-friendly) vs. leaky bucket (smooth control), sliding window (precise, fair control), vs. fixed windows.
* LS rate limit enforcement -- HTTP 429 Too Many Requests

1b) Non-functional: Latency, Availability, Consistency, Freshness.
* Weak, eventual consistency, freshness, and asynchronous replication sound all good.
* LS: 300ms p99, 99.99% availability.
* LT: 1,000ms p99, 99.9% availability.
* BE: 3,000ms p99, 99% availability.

1c) Capacity, scale estimate
* Rules of thumb:
  * Redis: 1M RPS, p50: 1ms, p99 10ms, 500M RPS/cluster.
  * Amazon RDS. p50: 10ms, p99 100ms.

2a) High-level Design
* REST api: /v1/rl-policies/1, /v1/rl-resources/1, /v1/r1-control:enforce.
* Diagram: ELB - API G/W - ILB - RL service - RDB & Redis data stores.
* Data models
  * Policies: {id, name, resource_id, algorithm, limit, period}
  * Resources: {id, name, resource_uri}
  * Rate limit counters: redis key value store, ...

3a) Design Deep Dives
* Scaling Bottlenecks: ...
* Diagram: RL service questions, ...
* Flows: RL flow questions, ...

4a) Cross-cutting Concerns
* Data store with redundancy, primary, and replicas: us-central1, europe-west4 (NL), asia-east1 (TW).
  * Weak, eventual consistency sounds good; Asynchronous replication sounds good.
* Prometheus (logs, metrics), Grafana (visualize), OpenTelemetry (profiling), Monitor, Alerts, PagerDuty.

Auto-scale & Health checks: from control plane
* Liveness to restart unhealthy instances.
* Readiness to direct traffic to healthy ones.
```