Proximity Service http://youtu.be/M4lR_Va97cQ

```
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
```