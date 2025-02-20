[Design Steps](http://youtu.be/i7twT3x5yv8) | [Scalability](http://youtu.be/EWS_CIxttVw) | [Scale Probs.](http://youtu.be/BTjxUS_PylA) | [LSTM](http://youtu.be/I6jB0nM9SKU) | [Pagination](http://youtu.be/14K_a2kKTxU) | [API styles](http://youtu.be/4vLxWqE94l4) | [noSQL?](http://youtu.be/kkeFE6iRfMM) | [Proximity S.](http://youtu.be/M4lR_Va97cQ) | [Webhooks](http://youtu.be/x_jjhcDrISk)

* [AirBnB design questions](https://www.designgurus.io/answers/detail/what-are-the-top-system-design-interview-questions-for-airbnb-interview)

---

* https://www.reddit.com/r/leetcode/comments/1e3ca3q/microsoft_senior_swe_interview_experience_with/
* https://www.geeksforgeeks.org/microsoft-system-design-interview-questions/
* [Netflix](https://youtu.be/Uu32ggF-DWg): ELB, ILB, CDN, storage (block, object, file system), ABR streaming, p13n, container orchestration, autoscale, monitoring, alerting, authentication, authorization, cache & session management, event streaming, A/B test & experiment framework, resilience & fault-toleranace, analysis & reporting, geo-replication, dev-ops.
* [Spark (driver, executor)](https://youtu.be/v_uodKAywXA): transformations (map, flatMap, filter), actions (reduce, collect, count, first, take),
* [Kafka usecases](https://youtu.be/Ajz6dBp_EB4): Log analysis, ML pipelines, Monitoring/alerting, Change data capture, Migration.

---

Rate Limiter Service Design -- are i missing crucial design points?

1a) Core features (in priority order) and non-functional requirements
* BE CRUDL rate limit resources: API calls, user actions, resources, ...
* LT CRUDL rate limit policies: 
  * token bucket (burst-friendly), leaky bucket (smooth control), sliding window (precise, fair control), or fixed windows.
* LS rate limit enforcement -- HTTP 429 Too Many Requests

1b) Non-functional: Latency, Availability, Consistency, Freshness.
* Weak, eventual consistency, freshness, and asynchronous replication sound all good.
* LS: p99 300ms, 99.99% availability.
* LT: p99 1,000ms, 99.9% availability.
* BE: p99 3,000ms, 99% availability.

1c) Capacity, scale estimate, DAU, RPS, ...
* Rules of thumb:
  * Redis: 1M RPS, p50: 1ms, p99 10ms, 500M RPS/cluster.
  * Amazon RDS. p50: 10ms, p99 100ms.

2a) High-level Design -- not gRPC, not websocket.
* REST api: /v1/rl-policies/1, /v1/rl-policies:search, /v1/rl-resources/1, /v1/r1-control:enforce.
* Diagram: ELB - API G/W - ILB - RL service - RDB & Redis data stores.
* Data models: read-write ratio, SQL, noSQL, and indices
  * Policies: {id, name, resource_id, algorithm, limit, period}
  * Resources: {id, name, resource_uri}
  * Rate limit counters: redis key value store, ...

3a) Design Deep Dives
* Scaling and HA options (bottlenecks, fault-tolerance)
  * Should handle increased demand without a steep rise in response time.
  * Bottlenecks? centralized components (a single DB)? long-running, high-latency operations?
  * shard-ing, redundancy, regional partitions, paginate,
  * stateless (to say, externalize states to Redis), loose-coupling (over dependencies), asynchronous proc (complexity cost: exception handling, debugging).
   * LB, cache, CDN, shard-ing, 
* Flows: RL flow questions, ...

4a) Cross-cutting Concerns: Privacy, Security
* Data store with redundancy, primary, and replicas: us-central1, europe-west4 (NL), asia-east1 (TW).
  * Weak, eventual consistency sounds good; Asynchronous replication sounds good.
* Prometheus (logs, metrics), Grafana (visualize), OpenTelemetry (profiling), Monitor, Alerts, PagerDuty.

---

Rate Limiter by Redis ZREMRANGEBYSCORE, and ZADD -- score: seconds, name: a concat of seconds and micros:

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

[Payment service](https://newsletter.pragmaticengineer.com/p/designing-a-payment-system) on top of compliance checks such as anti-money laundering, combating financing terrorism (AML/CFT)

/v1/payments, payment: {checkout_id, buyer_id, PSP-specific token, payment_order_id..., done}, a payment order each seller.
* payment order: {payment_order_id, checkout_id, seller_id, amount, currency, status, wallet_done, ledger_done}
  * payment order has a global id (idempotency key) helps dedupe requests, has status {undone, in-flight, success, failed}. 
* Reconciliation: machine or human corrects discrepancies -- internal ledger and wallet, and PSP's settlement file.
* PSP tracks payment delays and status updates on its own, and calls the webhooks when the payment process is completed. 
* For greater reliability, let **retry** and **dead letter** queues keep transient, retryable errors and repeated errors.

---

Proximity Service https://www.youtube.com/watch?v=M4lR_Va97cQ

1. Core-features and non-functional requirements
* LT CRUDL businesses by an owner.
* LS Search businesses given a radius, and filters.
* LS Get business details by a reviewer.
* BE Cross-cutting concerns (authn, authz, logging).

SLOs (latency, availability, consistency, freshness)
* LS: 300ms p99 latency, 99.99% availability.
* LT: 1,000ms p99 latency, 99.9% availability.
* BE: 3,000ms p99 latency, 99% availability.

Capacity / Scale / Request estimate
* 200m businesses, 100m DAU, 5Q/day, 500m Q/86,400s = 5k QPS (peak: 20k).
* 200m businesses x 500 bytes/business = 100 GiB.
* 200m businesses x geospatial indices (24B) = 5GiB.

2. High-level design diagram, APIs, data models.

* /v1/search latitude, longitude, diameter (5km, 3miles). {"count": 100, "business": [{"KFC", ...}, ...]}
* /v1/businesses/1/reviews/2
* businesses {PK id, address, city, state, country, latitude, longitude}
* geospatial_index {location, business_id}

Behind LB - envoy g/w 
* search svc - db.
* business svc - cache - db.
* search svc - read-heavy, no-write requests, stateless, 20 QPS, ...
* business svc - read-heavy, occassional writes, cache-friendly, 

3. Deep Dive

* db with redudancy, primary and replicas, us-central1, europe-west4 (NL), asia-east1 (TW).
  * weak, eventual consistency sounds good, asynchronous replication sounds good.
* geospatial indexing -- geohash or quadtree
  * to avoid a table scan `SELECT * FROM business WHERE latitude BETWEEN ... AND longitude BETWEEEN ...`
  * geohash evenly divide the world into smaller grids; further divide dense business areas.
* Pagination options 

4. Cross-cutting concerns. Scaling bottlenecks/hotspots.

* api g/w: authn, authz, logging, caching, ...

---

1. Core features and non-functional requirements (latency-sensitive, -tolerant, best-effort).

* BE CRUDL properties, rooms, and optional facilities (P2).
* LS CRUDL hosts and guests.
* LS CRUDL bookings.
* LT Search with filters (location, price, # guests, # beds) -- pagination (offset, cursor, token)

SLO (service-level objective)
* LS:   300ms p99 latency, 99.99% availability.
* LT: 1,000ms p99 latency, 99.9% availability.
* BE: 3,000ms p99 latency, 99% availability.

Capacity / Scale estimate / Request rate: 50M rooms, 0.5M properties, 100M guests.

2. High-level Design: REST api, RPC api, data models, diagram.

* Create a property: API g/w (authn, authz, log) | Property svc | Property storage {block/SQL, object/S3} -- CDN {edges in PoPs}.
* Search a property: ...

3. Deep Details

* Write-heavy property svc: Async. processing / Karfa vs. LSTM tree-based DB / Cassandra.
* Read-heavy booking svc: Redis, or memcached.
* Read-heavy booking mgnt svc: Redis, or memcached.
* Redundancy/failover: multi-primary and replicas in regions, us-central1, europe-west4 (NL), asia-east1 (TW).
* Database tune-up: (composite) indices. range- and hash-based sharding.
* Fault-tolerant inventory: ...
* Stateless, or stateful? Should you externalize a state to a session in distributed Redis?

4. Cross-cutting Concerns
* Load-Balancing algorithms: (Sticky, Weighted) Round-Robin, IP hash, Least Connection, Least Response Time.
* Rate-limitting, Circuit-breaker.
* Prometheus (logs, metrics), Grafana (visualize), OpenTelemetry (profiling), Monitor, Alerts, PagerDuty.
* ~~Try noSQL for fail-over, re-sharding, net-partitions, benchmark {denormalized data, guarantees relaxed}.~~
* Consistent hashing, Geohash/Quadtree, Leaky- Token- bucket/Sliding-window counter, BloomFilter, Consensus, Gossip?

---

#### Booking.com System Design http://youtu.be/m67Mjbx6DMY

Design in scope: Core features / functional requirements
* CRUDL properties, rooms of a type in availability and rates.
* Search hotels and rooms of filters (location, beds, rates, dates).
* CRUDL, or cancel bookings (upcoming, and inactive, past bookings).
* Notifications of important events: reserved, confirmed, cancelled.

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

[Kubernetes Key Components](https://prakashkumar0301.medium.com/kubernetes-key-component-and-concept-68c18e21cb95) -- liveness (for a container restart) and readiness probes (for a traffic assignment)
* Deployment (manages ReplicaSet for stateless app) - ReplicaSet (manages pod) - Pod (unit).
* StatefulSet, DaemonSet, Job, CronJob, Service (access point), Volume, PersistentVolume, and PersistentVolumeClaim.
* StatefulSet https://medium.com/@junxie2/kubernetes-statefulset-for-db-applications-7fd186c6ccb9
* Postgres https://spacelift.io/blog/kubernetes-statefulset
* ZK https://kubernetes.io/docs/tutorials/stateful-application/zookeeper/ - PodDisruptionBudgets, PodAntiAffinity.
