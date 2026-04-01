# Scalable App Design

> Architecting for massive scale, high availability, and fault tolerance.

## Prerequisites
- [API + DB + Cache Flow](system-design/api-db-cache-flow.md)
- [Message Queues](../backend/message-queues.md)
- [Redis Caching](../backend/redis-caching.md)

## What Is It?
Scalable design is the ability of a system to handle a growing amount of work by adding resources. Beyond just "adding servers," it involves managing data consistency, network latency, and partial failures in a distributed environment.

## The Theory: CAP and PACELC (Expert Depth)

### 1. CAP Theorem
In a distributed system, you can only have two out of three:
- **Consistency**: Every read receives the most recent write.
- **Availability**: Every request receives a (non-error) response.
- **Partition Tolerance**: The system continues to operate despite network failures between nodes.
*Note: In the real world, you MUST choose Partition Tolerance, so the choice is actually between CP (Consistency) and AP (Availability).*

### 2. PACELC Theorem
An extension of CAP. **P**artitioned? If so, choose between **A**vailability and **C**onsistency. **E**lse (no partition)? Choose between **L**atency and **C**onsistency.
*Example: Even when the system is healthy, do you wait for all replicas to sync (Consistency) or respond immediately (Latency)?*

## How It Works: Scaling Strategies

### 1. Database Sharding
Splitting a large dataset into multiple smaller databases (shards).
- **Horizontal Sharding**: Different rows in different shards.
- **Vertical Sharding**: Different columns in different shards.
- **Sharding Keys**: Choosing a good key (e.g., `user_id`) is critical to avoid "hot spots."

### 2. Consistency Models
- **Strong Consistency**: Users always see the latest data. (Slow, high latency).
- **Eventual Consistency**: Users will eventually see the latest data, but may see stale data briefly. (Fast, high throughput).
- **Causal Consistency**: Guarantees that related events are seen in the correct order.

### 3. High Availability (HA)
- **Active-Passive**: One server handles traffic; the other is a standby.
- **Active-Active**: Both servers handle traffic. Requires complex synchronization.
- **Multi-Region Deployment**: Deploying across different geographic locations to reduce latency and survive total region outages.

## Key Concepts
- **Load Balancing Algorithms**: Round Robin, Least Connections, IP Hash.
- **Gossip Protocol**: How nodes in a distributed system (like Cassandra or Redis Cluster) communicate state without a central leader.
- **Quorum**: The minimum number of nodes that must agree on an operation (e.g., $N/2 + 1$).

## When To Use It
- When your application serves millions of global users.
- When you have "Zero Downtime" requirements.
- When your data grows beyond the capacity of a single high-end server.

## Tradeoffs
- **Complexity**: Distributed systems are notoriously hard to debug and test.
- **Cost**: Redundancy requires paying for idle or under-utilized resources.
- **Developer Overhead**: Engineers must handle edge cases like "Split Brain" scenarios and partial failures.

## Interview Angles
- **SQL vs. NoSQL at Scale**: SQL is great for consistency (ACID); NoSQL (Cassandra, DynamoDB) is designed for horizontal scaling and high availability (BASE).
- **Service Discovery**: How do microservices find each other? Discuss **Consul**, **Etcd**, or **Kubernetes DNS**.
- **Circuit Breaker Pattern**: How to prevent a failing service from cascading and crashing the entire system (Netflix Hystrix).

## Diagram: Advanced Scalable Architecture
```mermaid
graph TD
    User((User)) --> CDN[CDN / Edge]
    CDN --> LB[Load Balancer]
    LB --> API1[API Server 1]
    LB --> API2[API Server 2]
    API1 --> Cache[Redis Cluster]
    API2 --> Cache
    API1 --> MQ[Message Queue]
    MQ --> Worker[Background Worker]
    API1 --> DB[(Sharded DB)]
    API2 --> DB
    Worker --> DB
```

## Further Reading
- [Designing Data-Intensive Applications (DDIA)](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/) — The "gold standard" for this topic.
- [The CAP Theorem (Original Paper)](https://users.ece.cmu.edu/~adrian/731-s04/readings/GL-cap.pdf)
