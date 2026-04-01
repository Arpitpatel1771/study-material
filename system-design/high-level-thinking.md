# High-Level Thinking

> The mindset of a Senior Engineer: Thinking in tradeoffs, patterns, and business value.

## Prerequisites
- All previous topics in this Knowledge Base.

## What Is It?
In senior/mid-level interviews, you aren't just judged on *what* you know, but *how* you think. High-level thinking is about seeing the big picture and understanding that there is no "best" solution—only solutions with different tradeoffs.

## Core Mental Models

### 1. It Depends (The Consultant's Answer)
Never give a definitive answer without context. If asked "Should we use Microservices?", the answer is "It depends. For a small team, a monolith is faster to build. For a large organization, microservices allow for independent scaling."

### 2. Tradeoffs (The "No Free Lunch" Theorem)
Every technical choice has a cost.
- **Redis**: Faster reads, but added complexity and cost.
- **JWT**: Scalable, but harder to revoke.
- **SQL**: Reliable and structured, but harder to scale horizontally than NoSQL.

### 3. Build vs. Buy
Don't reinvent the wheel. If a problem is solved by a reliable service (Auth0 for auth, Stripe for payments, AWS SQS for queues), mention that as an option. A senior engineer saves the company time and money.

### 4. KISS (Keep It Simple, Stupid)
Simple code is easier to debug, test, and maintain. Propose the simplest solution that meets the requirements before jumping to "Over-engineering" (e.g., don't suggest Kafka when a simple Redis queue will do).

## Interview Strategy
- **Clarify the Business Goal**: "Is the goal to minimize latency or maximize data consistency?"
- **State Your Assumptions**: "I'm assuming we have 1 million daily active users and the data fits in memory."
- **Mention Monitoring**: A senior engineer cares about how the system is monitored (Logging, Metrics, Tracing).
- **Think About Security**: Proactively mention encryption, CSRF, and input validation.

## The "Senior" Phrasebook
- *"In my experience, the bottleneck is usually the database, so I'd start with indexing..."*
- *"We could use K8s here, but for this scale, it might be over-engineering. A managed service like AWS App Runner would be simpler..."*
- *"The main tradeoff here is eventual consistency vs. immediate consistency..."*

## Further Reading
- [The Pragmatic Programmer (Book)](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/)
- [Clean Architecture by Robert C. Martin](https://www.amazon.com/Clean-Architecture-Craftsmans-Software-Structure/dp/0134494164)
