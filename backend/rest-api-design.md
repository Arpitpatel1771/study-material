# REST API Design

> Architecting predictable, robust, and versioned web services at scale.

## Prerequisites
- [Auth (JWT/Sessions)](backend/auth-jwt-sessions.md)
- [System Design Fundamentals](system-design/scalable-app-design.md)

## What Is It?
**REST (Representational State Transfer)** is an architectural style that leverages the existing HTTP protocol to enable stateless, resource-oriented communication between systems.

## How It Works: The Expert View

### 1. Idempotency Keys (The Senior Angle)
In distributed systems, network failures are common. If a client sends a `POST /payments` and the connection drops, they don't know if the payment was processed.
- **Solution**: The client sends a unique `Idempotency-Key` (usually a UUID) in the header.
- **The Backend**: Before processing, the server checks Redis for the key. If it exists, it returns the cached response. If not, it processes the request and stores the result. This prevents duplicate transactions.

### 2. Versioning Strategies
- **Path Versioning (`/v1/users`)**: Simplest to implement and cache-friendly. Most common.
- **Header Versioning (`Accept: v1`)**: Cleaner URLs but harder to test and not cache-friendly for standard CDNs.
- **Breaking Changes**: Expert design involves **Sunset Headers** (notifying clients of deprecation) and maintaining backward compatibility using "Adapters" in the code.

### 3. Pagination: Offset vs. Cursor
- **Offset (`?limit=20&offset=100`)**: Easy to implement. **Performance Issue**: The DB must still scan 120 rows to skip 100. Becomes slow as you reach high page numbers.
- **Cursor (`?limit=20&after=uuid_123`)**: The client sends the ID of the last item seen. **Performance**: O(1) lookup using an index. Better for large datasets and "Infinite Scroll."

## Key Concepts (Expert Depth)

### HATEOAS & JSON:API
- **HATEOAS**: Providing links (e.g., `"next_page": "/api/v1/users?page=2"`) so the client doesn't need to hardcode URLs.
- **JSON:API / HAL**: Standardized formats for structuring responses, including "relationships" and "included" data to avoid the N+1 problem.

### Rate Limiting & Quotas
- **Leaky Bucket / Token Bucket**: Algorithms for smoothing out traffic spikes.
- **Headers**: Always return `X-RateLimit-Limit` and `X-RateLimit-Remaining` to help clients play nice.

## When To Use It
- Public APIs where interoperability is key.
- Most standard web/mobile backends.

## When NOT To Use It
- **Internal Microservices**: Use **gRPC** (Protocol Buffers) for lower latency and strict type safety.
- **Real-time Data**: Use **WebSockets** or **SSE (Server-Sent Events)** for bidirectional streaming.

## Tradeoffs
- **Payload Size**: JSON is verbose compared to binary formats like Protobuf.
- **Statelessness**: Requires sending Auth/Context with every single request, increasing overhead.

## Interview Angles
- **REST vs. GraphQL**: REST is easier to cache and has better error handling; GraphQL solves "Over-fetching" and "Under-fetching" but adds complexity.
- **How to handle large file uploads?**: Discuss **Multipart/form-data** vs. **Pre-signed URLs** (e.g., S3) where the client uploads directly to storage, bypassing your API.
- **Designing for 429 (Too Many Requests)**: How do you communicate backoff strategy? (Use the `Retry-After` header).

## Code Example: Idempotency Logic (Conceptual)
```python
@app.post("/payments")
async def process_payment(request: Request, key: str = Header(None)):
    if not key:
        raise HTTPException(status_code=400, detail="Idempotency-Key required")
    
    # 1. Check if key exists in Redis
    cached_response = await redis.get(f"idemp:{key}")
    if cached_response:
        return json.loads(cached_response)
    
    # 2. Process unique payment
    result = await do_payment_logic()
    
    # 3. Cache result in Redis for 24 hours
    await redis.setex(f"idemp:{key}", 86400, json.dumps(result))
    return result
```

## Further Reading
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)
- [Stripe: Engineering Idempotency](https://stripe.com/blog/idempotency)
