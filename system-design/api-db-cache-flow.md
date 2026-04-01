# API + DB + Cache Flow

> Optimizing the request lifecycle for performance and consistency.

## Prerequisites
- [REST API Design](backend/rest-api-design.md)
- [Redis Caching](backend/redis-caching.md)
- [Scalable App Design](system-design/scalable-app-design.md)

## What Is It?
The standard architectural pattern for handling high-traffic web requests by utilizing an in-memory layer to shield the primary database from redundant load.

## How It Works: The Expert View

### 1. Caching Strategies (Beyond Cache-Aside)
- **Cache-Aside (Lazy Loading)**: Application checks cache, then DB. Most common.
- **Write-Through**: Application writes to cache and DB simultaneously. **Pros**: Cache is never stale. **Cons**: Higher write latency.
- **Write-Behind (Write-Back)**: Application writes to cache only; cache asynchronously flushes to DB. **Pros**: Ultra-fast writes. **Cons**: Data loss risk if the cache crashes before the flush.

### 2. Cache Invalidation (The Hard Part)
- **TTL (Time To Live)**: The simplest way. Data eventually expires.
- **Event-Driven Invalidation**: When a "User Update" event happens, the API server explicitly deletes the `user:123` key from Redis.
- **Versioning**: Include a version in the key (`user:123:v1`). To invalidate, just increment the version to `v2`.

### 3. Advanced Failure Modes
- **Cache Penetration**: Malicious users request keys that **do not exist** (e.g., `user:9999999`). This bypasses the cache and hits the DB every time.
  - **Solution**: Cache the "Null" result or use a **Bloom Filter**.
- **Cache Avalanche**: When many keys expire at the exact same time, causing a massive surge of DB traffic.
  - **Solution**: Add a **Random Jitter** to the TTL (e.g., `3600 + rand(0, 300)` seconds).

## Key Concepts (Expert Depth)

### Distributed Locking (Dogpile Effect)
When a popular cache key expires (e.g., "latest_news"), multiple concurrent requests might see the "Miss" and all trigger the expensive DB query.
- **Solution**: The first request to see the Miss acquires a **Redis Lock**. Other requests wait or return a "stale" version while the first one updates the cache.

### Hot Keys
In a cluster, if one key (like "celebrity_profile") is extremely popular, it might overwhelm a single Redis node.
- **Solution**: Use **Local Caching** (in the API server's RAM) for the most frequent 0.1% of keys, or replicate the hot key across multiple nodes.

## When To Use It
- Any application with more than 100 Requests Per Second (RPS).
- Read-heavy systems (Social media, Dashboards, Catalogs).

## Tradeoffs
- **Stale Data**: In eventually consistent systems, users might see old data for a few seconds.
- **Complexity**: You now have two sources of truth to keep in sync.

## Interview Angles
- **How to handle a DB migration with a cache?**: Always clear or version your cache keys after a schema change to prevent the API from trying to parse old data formats.
- **Explain the "Thundering Herd" problem**: Discuss how `SETNX` (distributed lock) can prevent multiple workers from doing the same expensive task.
- **Monitoring**: What metrics matter? **Cache Hit Ratio**. If it's below 80%, your caching strategy might be inefficient.

## Diagram: Failure Handling
```mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant B as Bloom Filter
    participant C as Redis
    participant D as Postgres

    U->>A: GET /user/999
    A->>B: Is user 999 in set?
    alt No (Bloom Filter Miss)
        A-->>U: 404 Not Found (Fast!)
    else Yes (Could be there)
        A->>C: GET user:999
        alt Cache Miss
            A->>D: SELECT * FROM users...
            D-->>A: User Data
            A->>C: SET user:999 (TTL + Jitter)
        end
        A-->>U: JSON Response
    end
```

## Further Reading
- [Redis: Caching Strategies](https://redis.io/docs/manual/client-side-caching/)
- [High Scalability: The Thundering Herd Problem](http://highscalability.com/blog/2012/4/16/strategy-break-the-thundering-herd-with-a-distributed-lock.html)
