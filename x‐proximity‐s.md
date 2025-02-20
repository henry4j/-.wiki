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

3. Deep Dive -- * db with redudancy, primary and replicas, us-central1, europe-west4 (NL), asia-east1 (TW).
  * weak, eventual consistency sounds good, asynchronous replication sounds good.
* geospatial indexing -- geohash or quadtree
  * to avoid a table scan `SELECT * FROM business WHERE latitude BETWEEN ... AND longitude BETWEEEN ...`
  * geohash evenly divide the world into smaller grids; further divide dense business areas.
* Boundary and pagination options
  * let it fetch the current grid and 8 adjacent grids.

4. Cross-cutting concerns. Scaling bottlenecks/hotspots.
* api g/w: authn, authz, logging, caching, ...
```