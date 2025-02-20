```
Design? Are you missing any crucial design points?

1a) Core features & non-functional requirements

* LT CRUDL resource items (api calls, actions), ...
* LT CRUDL policies
  * Token bucket (burst-friendly)
  * Leaky bucket (smooth-control)
  * Sliding window (precise, fairness)
* LS rate limit enforcement: HTTP 429 too many requests.
* LT search and view items and policies.

1b) Non-functional: Consistency, Freshness, ...

* Latency-sensitive (LS): p99 300ms, 99.99% availability
* Latency-tolerant (LT): p99 1s, 99.9% availability
* Best-effort (BE): p99 3s, 99% availability

1c) Scale/capacity estimate: DAU, RPS, ...

2. High level Design

* APIs: R. oriented REST, F. oriented RPC, ...
  * /v1/rl-items/1, /v1/rl-policies/1, /v1/r1-control:check.
* High-level System diagram: RDB & Redis data stores.
* Data models (schemas): R-W ratio, (no)SQL, and indices
  * Policies: {id, name, resource_id, algorithm, limit, period}
  * Items: {id, name, resource_uri}
  * Rates: Redis to tokens, buckets, windows, ...

3. Detailed Design -- bottlenecks? fault-tolerance?

* Scaling & HA options: redundancy? regional partition? shards? paginate? centralized DB? high-latency ops? stateless (externalize states to Redis)? loose-coupling (over dependencies)? async. ops (complexity cost: exception handling, debugging)? CDN? cache?

4. Cross-cutting Concerns? privacy, security

* System metrics: Prometheus, Grafana, O. Telemetry
* Real-time events: Flink, alerts & monitors
* Data and ML pipelines

----------------------------------------------------
Rules of thumb
* Redis p50 <1ms, p99 <10ms, 1M RPS, 500 RPS/cluster
* RDS and DynamoDB p50 <10ms, p99 <100ms
* Inference, & Recs: p50 <30ms, p99 <300ms

Auto-scale & Health checks: from control plane
* Liveness to restart unhealthy instances.
* Readiness to direct traffic to healthy ones.
```