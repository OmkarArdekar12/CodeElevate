# Performance Metrics & Caching Optimization

## 1. Intelligent 2-Layer Cache

Implemented a MongoDB-backed, two-layer caching system to improve API response times and avoid unnecessary external API requests.

### Layer 1: StatsCache

Caches individual coding-platform statistics with platform-specific TTLs.

| Platform   |  Cache TTL |
| ---------- | ---------: |
| LeetCode   | 30 minutes |
| Codeforces | 30 minutes |
| GitHub     |     1 hour |

- Reuses cached statistics until they expire.
- Uses `expiresAt` to validate cache freshness.
- MongoDB TTL index automatically removes expired documents.

### Layer 2: RankingCache

Caches computed platform rankings for 24 hours.

- Serves cached rankings while they remain valid.
- Recomputes rankings when the cache expires.
- Reuses `StatsCache` during recomputation to avoid unnecessary external API requests.

## 2. Performance Benchmarks

Measured API response times using Chrome DevTools Network on the deployed application.

| API        | Without Cache | With Cache | Improvement |
| ---------- | ------------: | ---------: | ----------: |
| LeetCode   |        919 ms |     467 ms |      49.18% |
| Codeforces |        3.45 s |     474 ms |      86.26% |
| GitHub     |        1.20 s |     488 ms |      59.33% |
| Rankings   |        9.04 s |     823 ms |  **90.90%** |

### Ranking API Improvement

- **Time saved:** 8.217 seconds
- **Cached response:** Approximately 10.98× faster
- **Response-time reduction:** 90.90%

**Calculation:**

```text
Improvement (%) = ((Original Time - Cached Time) / Original Time) * 100

               = ((9040 - 823) / 9040) * 100

               = 90.90%
```

<!-- _These are observed response-time comparisons, not a measurement of external API-call reduction._ -->

## 3. Screenshots

![API response times](./screenshots/image1.png)

![API response times](./screenshots/image2.png)

![API response times](./screenshots/two-layer-caching.png)
