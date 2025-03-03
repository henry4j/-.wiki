[Design Steps](http://youtu.be/i7twT3x5yv8) | [Scalability](http://youtu.be/EWS_CIxttVw) | [Scale Probs.](http://youtu.be/BTjxUS_PylA) | [LSM tree](http://youtu.be/I6jB0nM9SKU) | [Pagination](http://youtu.be/14K_a2kKTxU) | [API styles](http://youtu.be/4vLxWqE94l4) | [noSQL?](http://youtu.be/kkeFE6iRfMM) | [Proximity S.](http://youtu.be/M4lR_Va97cQ) | [Webhooks](http://youtu.be/x_jjhcDrISk) | [Kafka](http://youtu.be/-RDyEFvnTXI) -- Questions: [AirBnb](https://www.designgurus.io/answers/detail/what-are-the-top-system-design-interview-questions-for-airbnb-interview), [Msft](https://www.geeksforgeeks.org/microsoft-system-design-interview-questions/)

* [Kafka](http://youtu.be/Ajz6dBp_EB4) (consumer groups, brokers): Log analysis, Monitoring/alerting, Change data capture (CDC), Migration, ...
* LSM tree (log structured merge tree) uses memtable (B-tree in memory), while SQL uses B-tree on disk.
* [Spark (driver, executor)](https://youtu.be/v_uodKAywXA): transformations (map, flatMap, filter), actions (reduce, collect, count, first, take).
* [CDN](http://youtu.be/RI9np1LWzqw) – edge servers at PoP (point of presence); **DNS-based routing** returns an IP, or **anycast network (same ip)** directs the requests to the closest PoP; transform JS and images.

```
Design? Are you missing any crucial design points?

1a) Core features (in priority order)
* LT CRUDL items (resources, api calls, actions), ...
* LT CRUDL policies
  * Token bucket (burst-friendly)
  * Leaky bucket (smooth-control)
  * Sliding window (precise, fairness)
* LS rate enforcement: HTTP 429 too many requests.
* LT search and view items and policies.

1b) Non-functional: SLOs (reliability, consistency, freshness)
* Latency-sensitive (LS): p99 300ms, 99.99% availability
* Latency-tolerant (LT): p99 1s, 99.9% availability
* Best-effort (BE): p99 3s, 99% availability

1c) Scale/capacity/peak RPS estimates (86400s/day): DAU?

2. High level Design
* APIs: R. oriented REST, F. oriented RPC, ...
  * /v1/re-items/1, /v1/re-policies/1, /v1/re-control:check.
* High-level System diagram: RDB & Redis data stores.
* Data models (schemas): access patterns, (no)SQL, indices.
  * Policies: {id, name, resource_id, algorithm, limit, period}
  * Items: {id, name, resource_uri}
  * Rates: Redis to tokens, buckets, windows, ...

3. Detailed Design -- scaling bottlenecks? fault-tolerance?
* Scaling & HA options: redundancy? regional partition? shards? pagination? centralized components?  
  high-latency ops? can externalize states? loose-coupled (for dependencies)?  
  async. ops (complexity cost: exception handling, debugging)? cache and cdn?

4. Cross-cutting Concerns? privacy, security, observability?
* System metrics: Prometheus, Grafana, O. Telemetry
* Real-time alerts and monitors: Flink
* Spark data and ML pipelines

----------------------------------------------------
Rules of thumb
* Redis p50 <1ms, p99 <10ms, 1M RPS, 500 RPS/cluster
* RDS and DynamoDB p50 <10ms, p99 <100ms
* ML inference: p50 <30ms, p99 <300ms

Enable auto-scaling & health checks from control plane:
* Liveness to restart unhealthy instances.
* Readiness to direct traffic to healthy ones.
```

```
How to work with 3rd party dependencies
* Retries with exponential backoff.
* Circuit breaker: the circuit trips after a certain number of failures;  
  the circuit half-opens after a time period allowing a limited number of requests,  
  the circuit closes, when successful.
* Fallback: a. secondary 3rd party service. b. serving locally with degraded experience.
* System monitors & alerts
  * reliability: p99 latency and 99.99% availability (500 status code ratio)
  * quality: Utility score (clicks, conversions)? Accuracy? Word error rate (WER)?
```

---

[Rate Limiting Middleware](https://redis.io/learn/develop/dotnet/aspnetcore/rate-limiting/middleware) by Redis ZREMRANGEBYSCORE, and ZADD 
* score: seconds, name: a concat of seconds and micros:

```
local current_time = redis.call('TIME')
local num_windows = ARGV[1]
for i=2, num_windows*2, 2 do
    local window = ARGV[i]
    local max_requests = ARGV[i+1]
    local curr_key = KEYS[i/2]
    local trim_time = tonumber(current_time[1]) - window
    redis.call('ZREMRANGEBYSCORE', curr_key, 0, trim_time)
    local request_count = redis.call('ZCARD',curr_key)
    if request_count >= tonumber(max_requests) then
        return 1
    end
end
for i=2, num_windows*2, 2 do
    local curr_key = KEYS[i/2]
    local window = ARGV[i]
    redis.call('ZADD', curr_key, current_time[1], current_time[1] .. current_time[2])
    redis.call('EXPIRE', curr_key, window)
end
return 0
```

---
Redis leaderboard on 1.5TiB RAM; p50, and p99

* https://redis.io/learn/howtos/leaderboard#how-the-data-is-accessed
  * ZREVRANGE leaderboard_2025_w01 0 10 WITH SCORES
  * ZADD, ZRANK leaderboard_2025_w01 henrylee 
  * ZINCRBY leaderboard_2025_w01 1234 henrylee
  * ZCOUNT, ZPOPMIN, ZPOPMAX, ZMPOP for 1+ keys.
* [How to sort a leaderboard with multiple fields](https://redis.io/kb/doc/1p7wk5is89/how-can-i-sort-a-leaderboard-on-multiple-fields)  
  a) Encode multiple scores into a score, b) FT.CREATE and FT.AGGREGATE

---

Proximity Service http://youtu.be/M4lR_Va97cQ

```
1a Core-features (in priority order)
* LT CRUDL businesses by an owner.
* LS Search businesses given filters (location, radius).
* LS Get business details.
* LT Cross-cutting concerns (authn, authz, logging).

1b. Non-functional: SLOs (reliability, consistency, freshness)
* Latency-sensitive (LS): p99 300ms, 99.99% availability
* Latency-tolerant (LT): p99 1s, 99.9% availability
* Best-effort (BE): p99 3s, 99% availability

1c. Capacity/Scale/Peak RPS estimates
* 200m businesses, 100m DAU, 5Q/day, 500m Q/86,400s = 5k QPS (peak: 20k).
* 200m businesses x 500 bytes/business = 100 GiB.
* 200m businesses x geospatial indices (24B) = 5GiB.

2. High-level design diagram with APIs, data models.
* /v1/search latitude, longitude, radius (5km, 3miles). {"count": 100, "businesses": [{"name": "KFC"}]}
* /v1/businesses/1/reviews/2
* businesses {PK id, address, city, state, country, latitude, longitude}
* geospatial_index {location, business_id}

Behind LB - envoy g/w 
* search svc - db.
* business svc - cache - db.
* search svc - read-heavy, stateless, 20 QPS, ...
* business svc - read-heavy, occassional writes, cache-friendly, 

3. Deep Dive
* db with redundancy (primary, replicas), us-central1, europe-west4 (NL), asia-east1 (TW).
  * weak, eventual consistency sounds good, asynchronous replication sounds good.
* geospatial indexing -- geohash or quadtree
  * to avoid a table scan `SELECT * FROM business WHERE latitude BETWEEN ... AND longitude BETWEEEN ...`
  * geohash evenly divide the world into smaller grids; further divide dense business areas.
  * let's fetch the current grid and 8 adjacent grids for boundary issues.

4. Cross-cutting concerns (observability, privacy, security).
* api g/w: authn, authz, logging, caching, ...
```

---

#### Booking.com System Design http://youtu.be/m67Mjbx6DMY

Design in scope: Core features / functional requirements

1. Core features and non-functional requirements (latency-sensitive, -tolerant, best-effort).

* BE CRUDL properties with rooms (availability, rates), and optional facilities (P2).
* LS CRUDL hosts and guests.
* LS CRUDL bookings -- upcoming, inactive, past bookings.
* LT Search with filters (location, dates, rates, # guests, # beds) -- pagination (offset, cursor, token)
* LT Notifications of important events: reserved, confirmed, cancelled.

Non-functional: Latency, Availability, Consistency, Freshness.
* Capacity, scale estimate: nn DAU, nn bookings, nn properties/rooms.

High-level Design Diagram
* REST api: /v1/hotels, /v1/hotels/1/room_types, /v1/hotels/1/rooms, /v1/search, /v1/bookings
* Diagram:
  * API g/w (authn, authz, logging) - host svc - obj storage {CDN} - publish to Kafka pubsub.
    * pubsub - property svc consumer into entity db storages, and Elasticsearch (eventually consistent).
  * API g/w (authn, authz) - guest svc - Elasticsearch - property svc {inventory, pricing} - redis/entity db.
    * idempotency key - booking svc - commit or rollback a transaction - when the payment is successful.
* Data model
  * guests, hosts {id, name, email}
  * properties {id, host_id, name, description, address}
  * room types {propert_id, num_beds, bed_types, max_occupancy, base_price}
  * room pricing {{composite key:= room_type_id, date}, price}
  * room inventory {{composite key:= room_type_id, date}, available_qty}
  * booking {id, guest_id, property_id, check_in_date, check_out_date, total_price, status}
  * amenities {id, name, description}

---

#### [Booking.com System Design](http://youtu.be/YyOXt2MEkv4) 

Functional requirements for a rental property booking system
* List a property, edit property details (room, price, images), and manage bookings.
  * Messaging between guests and property owners.
  * Payments, wallets, property reviews, **analytics**, etc.
  * Automated messaging (welcome, reminder, check-in/check-out).
* Search and book a property given filters (location, price range), and manage bookings.

Non-functional requirements: Latency, Availability, Consistency, Freshness.
* Capacity: 500k hotels, 10m rooms, 20 rooms/hotel, and max 7.5k room/hotel.

System Design (Components and Flow) -- best effort, latency tolerant, latency sensitive.
* ELB - property mangement page - ILB - property svc - mySQL cluster (replicas, shards) -- publish to kafka.
  * Let's cache static contents (images) at CDN -- source in object storage.
  * REST-ful interface: /properties/1/rooms/2
* ELB - property search page - ILB - search svc - elasticsearch cluster - search consumer -- subscribe to Kafka.
  * Let's fuzzy search with typos. similar keywords. tags: 5star ratings, beach front, etc.
* ELB - property booking page - ILB - booking svc - mySQL cluster (replicas, shards) -- publish to kafka.
  * payment svc, that marks a booking `booked`, when successful -- publish to kafka - notification svc (guests, hosts).
  * archive svc - that archives canceled, completed bookings to Cassandra.
* ELB - property booking page - ILB - booking mangement svc - redis, mySQL and Cassandra (past bookings).
* Hadoop cluster behind Spark streaming consumer for analytics and reports.

Data Models (Schema)
* hotels {id, name, locality id, display image, is_active}
* rooms {id, hotel_id, display_name, is_active, quantity, prine_min, price_max}
  * hotel facilities, room facilities, facilities, etc.
* available rooms: {room_id, date, initial_qty, available_qty}
* bookings: {booking_id, room_id, user_id, start_date, end_date, no_rooms, status, invoice_id}
* POST /book -- guest_id, start_date, end_date, {room_id, quanity}+}

Payment flow
* Successful, mark it booked.
* Failed, mark it canceled. Get available_qty reverted.
* Redis key expired, (same as failed).
* Successful, and redis key expired, racy conditions. a) or b). 

---

[Payment service](https://newsletter.pragmaticengineer.com/p/designing-a-payment-system) on top of compliance checks such as anti-money laundering, combating financing terrorism (AML/CFT)

/v1/payments, payment: {checkout_id, buyer_id, PSP-specific token, payment_order_id..., done}, a payment order each seller.
* payment order: {payment_order_id, checkout_id, seller_id, amount, currency, status, wallet_done, ledger_done}
  * payment order has a global id (idempotency key) helps dedupe requests, has status {undone, in-flight, success, failed}. 
* Reconciliation: machine or human corrects discrepancies -- internal ledger and wallet, and PSP's settlement file.
* PSP tracks payment delays and status updates on its own, and calls the webhooks when the payment process is completed. 
* For greater reliability, let **retry** and **dead letter** queues keep transient, retryable errors and repeated errors.

---

* [Netflix](https://youtu.be/Uu32ggF-DWg): ELB, ILB, CDN, storage (block, object, file system), ABR streaming, p13n, container orchestration, autoscale, monitoring, alerting, authentication, authorization, cache & session management, event streaming, A/B test & experiment framework, resilience & fault-toleranace, analysis & reporting, geo-replication, dev-ops.

---

[Kubernetes Key Components](https://prakashkumar0301.medium.com/kubernetes-key-component-and-concept-68c18e21cb95) -- liveness (for a container restart) and readiness probes (for a traffic assignment)
* Deployment (manages ReplicaSet for stateless app) - ReplicaSet (manages pod) - Pod (unit).
* StatefulSet, DaemonSet, Job, CronJob, Service (access point), Volume, PersistentVolume, and PersistentVolumeClaim.
* StatefulSet https://medium.com/@junxie2/kubernetes-statefulset-for-db-applications-7fd186c6ccb9
* Postgres https://spacelift.io/blog/kubernetes-statefulset
* ZK https://kubernetes.io/docs/tutorials/stateful-application/zookeeper/ - PodDisruptionBudgets, PodAntiAffinity.
