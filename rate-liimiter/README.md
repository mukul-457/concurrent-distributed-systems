# Thread-Safe Rate Limiter - System Design & Implementation Plan

## Overview

This module implements a production-grade, thread-safe rate limiter for Spring Boot applications. The implementation focuses on handling high-concurrency scenarios while maintaining simplicity and reliability.

## Objectives

1. **Production Grade** - Ready for real-world deployment with proper error handling and monitoring
2. **Essential Features Only** - All must-have features without unnecessary complexity
3. **High Scalability** - Support for large numbers of concurrent requests

---

## Core Components

### 1. **Rate Limiting Algorithm Implementation**
- **Token Bucket Algorithm** - Primary algorithm for smooth rate limiting
- Maintains tokens that replenish at a fixed rate
- Allows burst traffic up to bucket capacity
- Best for production due to simplicity and predictability

### 2. **Rate Limiter Interface**
- Abstract contract defining rate limiting operations
- `tryAcquire()` - Non-blocking attempt to consume tokens
- `tryAcquire(timeout)` - Blocking with timeout
- `getAvailableTokens()` - Current capacity check
- Allows multiple algorithm implementations

### 3. **Rate Limit Configuration**
- Encapsulates rate limiting parameters
- Requests per time window (e.g., 100 requests/minute)
- Bucket capacity for burst handling
- Time unit specification
- Per-user/per-API-key configuration support

### 4. **Rate Limiter Manager/Factory**
- Creates and manages rate limiter instances
- Per-user or per-API-key limiter instances
- Handles limiter lifecycle and cleanup
- Thread-safe instance management using `ConcurrentHashMap`

### 5. **Rate Limiting Filter/Interceptor**
- Spring interceptor for HTTP requests
- Extracts user/API key from request (header, JWT, etc.)
- Applies rate limiting before controller execution
- Returns HTTP 429 (Too Many Requests) on limit exceeded

### 6. **Metrics & Monitoring**
- Integration with Spring Boot Actuator/Micrometer
- Track: requests allowed, rejected, current usage
- Per-user metrics aggregation
- Expose Prometheus-compatible metrics

### 7. **Exception Handling**
- `RateLimitExceededException` - Custom exception
- Global exception handler for consistent API responses
- Includes retry-after header in response

### 8. **Configuration Properties**
- Spring `@ConfigurationProperties` for externalized config
- YAML/properties file configuration
- Environment-specific rate limits
- Hot-reload capability (optional but useful)

---

## Implementation Plan

### **Phase 1: Core Algorithm (Start Here)**
**Components to implement:**
- Rate Limit Configuration POJO
- Rate Limiter Interface
- Token Bucket Algorithm Implementation
- Focus on thread safety using `AtomicLong` or `ReentrantLock`

**Why start here:** This is the foundation. Everything else depends on a working, thread-safe algorithm.

**Deliverables:**
- `RateLimitConfig.java`
- `RateLimiter.java` (interface)
- `TokenBucketRateLimiter.java`

---

### **Phase 2: Testing the Core**
**Components to implement:**
- Unit tests for token bucket algorithm
- Concurrent testing with multiple threads
- Edge case testing (time boundaries, overflow, etc.)

**Why now:** Validate correctness before building on top. Concurrency bugs are hard to debug later.

**Deliverables:**
- `TokenBucketRateLimiterTest.java`
- Concurrent test scenarios with `CountDownLatch` and `ExecutorService`
- Edge case tests

---

### **Phase 3: Manager Layer**
**Components to implement:**
- Rate Limiter Manager/Factory
- Instance caching and lifecycle management
- Cleanup for inactive limiters (prevent memory leaks)

**Why now:** Need a way to manage multiple limiter instances before integrating with Spring.

**Deliverables:**
- `RateLimiterManager.java`
- Tests for manager lifecycle

---

### **Phase 4: Spring Integration**
**Components to implement:**
- Custom annotation `@RateLimit`
- Spring interceptor/filter for HTTP requests
- User/API key extraction logic
- Configuration properties class

**Why now:** Makes the rate limiter usable in a Spring Boot application.

**Deliverables:**
- `RateLimit.java` (annotation)
- `RateLimitInterceptor.java`
- `RateLimiterProperties.java`
- WebMVC configuration

---

### **Phase 5: Exception Handling & Responses**
**Components to implement:**
- Custom exception class
- Global exception handler
- Proper HTTP response with headers (Retry-After, X-RateLimit-*)

**Why now:** Production-grade error handling and client communication.

**Deliverables:**
- `RateLimitExceededException.java`
- `RateLimitExceptionHandler.java`
- Response headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After`

---

### **Phase 6: Metrics & Observability**
**Components to implement:**
- Micrometer metrics integration
- Counter for allowed/rejected requests
- Gauge for current token availability
- Per-user metrics tags

**Why now:** Production systems need observability for monitoring and alerting.

**Deliverables:**
- `RateLimiterMetrics.java`
- Metrics exposed at `/actuator/metrics`
- Prometheus-compatible format

---

### **Phase 7: Integration Testing & Performance Testing**
**Components to implement:**
- Integration tests with Spring Boot Test
- Load testing with JMeter or similar
- Verify behavior under high concurrency
- Memory leak testing

**Why now:** Final validation before considering it production-ready.

**Deliverables:**
- Integration tests with `@SpringBootTest`
- Performance test results documentation
- Memory profiling results

---

## Key Design Decisions

### **Thread Safety Strategy**
- **Preferred:** Use `AtomicLong` for lock-free token management
  - Better performance under high contention
  - No risk of deadlocks
  - Simpler implementation
- **Alternative:** `ReentrantLock` if you need more complex state management
- **Avoid:** `synchronized` on the entire method (too coarse-grained)

### **Time Management**
- Use `System.nanoTime()` for elapsed time calculation
  - Monotonic clock, not affected by system clock changes
  - Higher precision than `System.currentTimeMillis()`
- Convert to appropriate time units for rate calculation
- Handle potential overflow in long-running applications

### **Memory Management**
- Implement eviction policy for inactive rate limiters
- Use weak references or TTL-based cleanup
- Prevent unbounded growth of limiter instances
- Consider max cache size with LRU eviction

### **Scalability Considerations**
- Each limiter instance is independent (no shared state between users)
- Lock-free algorithms minimize contention
- Horizontal scaling: Each application instance maintains its own limiters
- **Future Enhancement:** Distributed rate limiting using Redis for true multi-instance coordination

---

## Must-Have Features (Production Grade)

✅ **Thread-safe token bucket algorithm**  
✅ **Per-user/API-key rate limiting**  
✅ **Configurable rate limits**  
✅ **Proper HTTP status codes and headers**  
✅ **Metrics and monitoring**  
✅ **Exception handling**  
✅ **Concurrent request handling**  
✅ **Memory leak prevention**  

## Optional Features (Skip for Now)

❌ Distributed rate limiting (Redis-based)  
❌ Multiple algorithm support (sliding window, fixed window)  
❌ Dynamic rate limit updates without restart  
❌ Rate limit warming/ramping  
❌ Whitelist/blacklist functionality  

---

## Recommended Package Structure

```
com.concurrent.demo.ratelimiter
├── algorithm
│   ├── RateLimiter.java (interface)
│   ├── TokenBucketRateLimiter.java
│   └── RateLimitConfig.java
├── manager
│   └── RateLimiterManager.java
├── interceptor
│   ├── RateLimitInterceptor.java
│   └── RateLimit.java (annotation)
├── exception
│   ├── RateLimitExceededException.java
│   └── RateLimitExceptionHandler.java
├── metrics
│   └── RateLimiterMetrics.java
└── config
    └── RateLimiterProperties.java
```

---

## Token Bucket Algorithm - Detailed Design

### **How It Works**

1. **Bucket Capacity**: Maximum number of tokens (burst capacity)
2. **Refill Rate**: Tokens added per time unit (e.g., 100 tokens/minute)
3. **Token Consumption**: Each request consumes 1 token
4. **Refill Logic**: Tokens refill continuously based on elapsed time

### **Algorithm Steps**

```
1. Calculate tokens to add based on time elapsed since last refill
2. Add new tokens to bucket (capped at max capacity)
3. If requested tokens <= available tokens:
   - Consume tokens
   - Return success
4. Else:
   - Return failure (rate limit exceeded)
```

### **Thread Safety Approach**

**Option 1: AtomicLong (Recommended)**
- Store tokens as `AtomicLong`
- Use `compareAndSet()` for atomic updates
- Retry loop if CAS fails due to concurrent modification

**Option 2: ReentrantLock**
- Explicit lock around token calculation and update
- Better for complex state management
- Slightly lower performance under high contention

---

## Configuration Example

### application.yml
```yaml
rate-limiter:
  enabled: true
  default-limit: 100
  default-duration: 1
  default-time-unit: MINUTES
  per-user-limits:
    premium-user: 1000
    basic-user: 100
```

---

## API Response Examples

### Success Response
```
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1702650000
```

### Rate Limit Exceeded
```
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1702650000
Retry-After: 45

{
  "error": "Rate limit exceeded",
  "message": "Too many requests. Please try again later.",
  "retryAfter": 45
}
```

---

## Metrics Exposed

### Counters
- `rate_limiter_requests_allowed_total{user="<user_id>"}` - Total allowed requests
- `rate_limiter_requests_rejected_total{user="<user_id>"}` - Total rejected requests

### Gauges
- `rate_limiter_tokens_available{user="<user_id>"}` - Current available tokens
- `rate_limiter_active_limiters` - Number of active limiter instances

---

## Testing Strategy

### Unit Tests
- Token refill calculation accuracy
- Token consumption logic
- Boundary conditions (0 tokens, max tokens)
- Time-based edge cases

### Concurrent Tests
- Multiple threads requesting tokens simultaneously
- Verify total consumed tokens never exceed limit
- No race conditions or lost updates
- Use `CountDownLatch` to synchronize thread start

### Integration Tests
- End-to-end HTTP request rate limiting
- Verify response headers
- Test different user configurations
- Verify metrics are updated correctly

### Performance Tests
- Throughput under high concurrency (10,000+ requests/sec)
- Latency measurements (p50, p95, p99)
- Memory usage over time
- CPU utilization

---

## Success Criteria

Your implementation will be production-ready when:

1. ✅ **Correctness**: Handles 10,000+ concurrent requests without errors
2. ✅ **Thread Safety**: No race conditions in multi-threaded tests
3. ✅ **Memory Efficiency**: Memory usage remains stable over time
4. ✅ **Observability**: Metrics accurately reflect rate limiting behavior
5. ✅ **User Experience**: Proper error responses with retry information
6. ✅ **Configurability**: Configurable via application properties
7. ✅ **Performance**: Sub-millisecond latency for rate limit checks

---

## Implementation Progress Tracker

- [ ] Phase 1: Core Algorithm
  - [ ] RateLimitConfig
  - [ ] RateLimiter interface
  - [ ] TokenBucketRateLimiter
- [ ] Phase 2: Core Testing
  - [ ] Unit tests
  - [ ] Concurrent tests
  - [ ] Edge case tests
- [ ] Phase 3: Manager Layer
  - [ ] RateLimiterManager
  - [ ] Lifecycle management
  - [ ] Memory cleanup
- [ ] Phase 4: Spring Integration
  - [ ] @RateLimit annotation
  - [ ] RateLimitInterceptor
  - [ ] Configuration properties
- [ ] Phase 5: Exception Handling
  - [ ] Custom exception
  - [ ] Global exception handler
  - [ ] Response headers
- [ ] Phase 6: Metrics
  - [ ] Micrometer integration
  - [ ] Metrics collection
  - [ ] Prometheus export
- [ ] Phase 7: Final Testing
  - [ ] Integration tests
  - [ ] Performance tests
  - [ ] Memory leak tests

---

## Future Enhancements (Post-MVP)

1. **Distributed Rate Limiting**
   - Redis-based shared state
   - Lua scripts for atomic operations
   - Handle Redis failures gracefully

2. **Multiple Algorithm Support**
   - Sliding Window Counter
   - Fixed Window Counter
   - Sliding Window Log

3. **Advanced Features**
   - Rate limit warming (gradual increase)
   - Adaptive rate limiting based on system load
   - User tier-based limits
   - IP-based rate limiting

4. **Admin APIs**
   - View current rate limit status
   - Temporarily adjust limits
   - Reset user rate limits

---

## References & Resources

- [Token Bucket Algorithm - Wikipedia](https://en.wikipedia.org/wiki/Token_bucket)
- [Rate Limiting Strategies - Stripe Engineering](https://stripe.com/blog/rate-limiters)
- [Spring Boot Interceptors](https://docs.spring.io/spring-framework/docs/current/reference/html/web.html#mvc-config-interceptors)
- [Micrometer Documentation](https://micrometer.io/docs)
- [Java Concurrency in Practice](https://jcip.net/)

---

## Getting Started

**Ready to start coding?** Begin with **Phase 1** - implement the `RateLimitConfig`, `RateLimiter` interface, and `TokenBucketRateLimiter`. Share your code when ready for review!
