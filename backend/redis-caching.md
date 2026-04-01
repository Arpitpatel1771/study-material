# Redis Caching

> High-performance, in-memory data structures for state management and caching.

## Prerequisites
- [DSA Fundamentals](../problem-solving/dsa-fundamentals.md) — specifically Hash Maps and Sorted Sets.
- [API + DB + Cache Flow](../system-design/api-db-cache-flow.md)

## What Is It?
**Redis** (Remote Dictionary Server) is a multi-model, in-memory data store that supports various data structures (Strings, Hashes, Lists, Sets, Sorted Sets, Bitmaps, HyperLogLogs).

## Why Does It Exist?
While relational databases are optimized for durability and complex queries, they are limited by disk I/O. Redis provides sub-millisecond latency by keeping all data in RAM and using a single-threaded event loop to avoid context-switching overhead.

## How It Works: The Expert View

### 1. The Event Loop
Redis is primarily **single-threaded**. It uses a non-blocking I/O multiplexing mechanism (like `epoll` or `kqueue`) to handle thousands of concurrent connections. This design eliminates the need for locks and makes operations predictable.
*Note: Since Redis 6.0, threaded I/O is used for network parsing, but the command execution remains single-threaded.*

### 2. Persistence Strategies
- **RDB (Redis Database)**: Point-in-time snapshots of the dataset at specified intervals.
  - **Pros**: Fast restarts, compact file size.
  - **Cons**: Potential data loss between snapshots.
- **AOF (Append Only File)**: Logs every write operation received by the server.
  - **Pros**: Minimal data loss (can be configured to sync every second).
  - **Cons**: Larger files, slower restarts compared to RDB.
- **Hybrid**: Use RDB for fast restarts and AOF for data integrity.

### 3. Eviction Policies (When Memory is Full)
When the `maxmemory` limit is reached, Redis uses an eviction policy:
- **LRU (Least Recently Used)**: Evicts keys that haven't been accessed recently.
- **LFU (Least Frequently Used)**: Evicts keys with the lowest access frequency.
- **TTL-based**: Evicts keys with the shortest time-to-live.

## Key Concepts (Expert Depth)

### Redis Sentinel vs. Cluster
- **Sentinel**: Provides high availability. It monitors master-replica setups and performs automatic failover if the master dies. Clients connect to Sentinel to find the current master.
- **Cluster**: Provides **Horizontal Scaling**. Data is automatically sharded across multiple nodes using **hash slots** (16,384 slots). It provides both high availability (via replicas) and increased throughput.

### Memory Optimization
- **ZipLists & IntSets**: Redis uses memory-efficient internal representations for small collections. For example, a Hash with few fields is stored as a `ZipList` instead of a true Hash Table to save memory.

## When To Use It
- **Session Management**: Fast, temporary storage for user state.
- **Real-time Leaderboards**: Using `Sorted Sets` (`ZSET`).
- **Distributed Locking**: Using the `Redlock` algorithm to coordinate between microservices.
- **Rate Limiting**: Using fixed or sliding window counters.

## Tradeoffs
- **Cost**: RAM is significantly more expensive than SSD storage.
- **Data Loss**: Unless strictly configured with AOF, a crash can lead to data loss.
- **Single-thread Bottleneck**: A single long-running command (like `KEYS *` or `FLUSHALL`) can block the entire server.

## Interview Angles
- **How to handle Cache Stampede?**: Discuss **locking** (only one request hits the DB) or **probabilistic early expiration**.
- **Cold Cache Problem**: How to "warm up" a cache before a high-traffic event.
- **Consistency**: Explain the **Cache Aside** pattern and the tradeoff between **Write-through** and **Write-behind**.

## Code Example: Distributed Lock (Conceptual)
```python
import redis
import uuid
import time

r = redis.Redis(host='localhost', port=6379, db=0)

def acquire_lock(lock_name, acquire_timeout=10, lock_timeout=10):
    identifier = str(uuid.uuid4())
    end = time.time() + acquire_timeout
    
    while time.time() < end:
        # NX = Only set if not exists
        # EX = Set expiration in seconds
        if r.set(lock_name, identifier, nx=True, ex=lock_timeout):
            return identifier
        time.sleep(0.001)
    return False

def release_lock(lock_name, identifier):
    # Use Lua script to ensure atomicity: only release if ID matches
    lua_script = """
    if redis.call("get", KEYS[1]) == ARGV[1] then
        return redis.call("del", KEYS[1])
    else
        return 0
    end
    """
    return r.eval(lua_script, 1, lock_name, identifier)
```

## Further Reading
- [Redis Persistence Demystified](https://redis.io/docs/management/persistence/)
- [Redis Cluster Specification](https://redis.io/docs/reference/cluster-spec/)
