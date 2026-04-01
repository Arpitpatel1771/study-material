# Message Queues

> Architecting resilient, decoupled, and event-driven systems.

## Prerequisites
- [Async/Await](../python/async-await.md)
- [System Design Fundamentals](../system-design/scalable-app-design.md)

## What Is It?
A **Message Queue (MQ)** or **Message Broker** is an intermediary system that enables asynchronous communication between services. It allows a producer to send a message without knowing when or how it will be processed.

## Why Does It Exist?
In synchronous REST communication, failure in the recipient service causes failure in the sender. MQs introduce **Temporal Decoupling**: the sender and receiver don't need to be active at the same time. This improves reliability, allows for load leveling (buffering spikes), and enables complex event-driven workflows.

## How It Works: The Expert View

### 1. RabbitMQ (Push-based)
- Uses the **AMQP** protocol.
- **Exchanges**: Producers send messages to exchanges. The exchange routes messages to queues based on "Binding Rules" (Direct, Topic, Fanout).
- **Push Model**: The broker pushes messages to consumers as they become available.
- **Best for**: Complex routing, low latency, and per-message acknowledgments.

### 2. Kafka (Pull-based / Log-based)
- **Append-only Log**: Kafka treats messages as an immutable log on disk.
- **Partitions**: Topics are split into partitions across multiple brokers for horizontal scaling.
- **Consumer Groups**: Multiple consumers can read from the same topic. Each partition is assigned to exactly one consumer in a group, ensuring parallel processing without duplicate work.
- **Pull Model**: Consumers pull data at their own pace and track their "offset" (position in the log).
- **Best for**: High throughput, log aggregation, and "Replaying" events.

## Key Concepts (Expert Depth)

### Delivery Guarantees
- **At-most-once**: Messages may be lost but never duplicated.
- **At-least-once**: Messages are never lost but may be duplicated (requires **Idempotent** consumers).
- **Exactly-once**: The "holy grail." Achieved via transactional producers and consumers (Kafka supports this via its Transactional API).

### Poison Pill & Retries
- When a message causes a consumer to crash repeatedly, it's called a **Poison Pill**.
- **Solution**: Use a **Dead Letter Queue (DLQ)**. After $N$ failed retries, move the message to a separate queue for manual inspection.

## When To Use It
- **Asynchronous Workflows**: Email notifications, image processing.
- **Event Sourcing**: Storing the history of state changes as a sequence of events.
- **Microservice Integration**: Notifying Service B when Service A's data changes.

## Tradeoffs
- **Complexity**: Monitoring queues, handling partial failures, and managing offsets.
- **Latency**: Adding an MQ introduces a delay (usually milliseconds) compared to direct memory-to-memory communication.
- **Consistency**: Systems become **Eventually Consistent**. You must design the UI to handle the delay between action and result.

## Interview Angles
- **RabbitMQ vs. Kafka**: This is a classic. RabbitMQ is a "smart broker/dumb consumer" (broker handles routing/delivery state). Kafka is a "dumb broker/smart consumer" (broker just stores logs; consumers track their own state).
- **How to handle out-of-order messages?**: In Kafka, messages within a single **partition** are guaranteed to be in order. Design your "Partition Key" (e.g., `user_id`) to ensure related messages hit the same partition.
- **Scalability**: How do you scale consumers? In Kafka, you increase the number of partitions. In RabbitMQ, you simply add more consumers to the same queue.

## Code Example: Kafka Producer (Conceptual)
```python
from confluent_kafka import Producer

p = Producer({'bootstrap.servers': 'localhost:9092'})

def delivery_report(err, msg):
    if err is not None:
        print(f'Message delivery failed: {err}')
    else:
        print(f'Message delivered to {msg.topic()} [{msg.partition()}]')

# Send message with a Key (e.g., user_id) to ensure ordering
p.produce('user_events', key='user_123', value='{"action": "signup"}', callback=delivery_report)

# Wait for any outstanding messages to be delivered
p.flush()
```

## Further Reading
- [Kafka Internals: The Log](https://kafka.apache.org/documentation/#design_log)
- [RabbitMQ: Reliable Delivery Guide](https://www.rabbitmq.com/reliability.html)
