# Senior Software Engineer Interview Questions
## Java, Spring Framework & Multithreading

This repository contains a curated list of advanced interview questions designed to assess a senior software engineer's expertise in Java, Spring Framework, and concurrent programming. Each question focuses on practical implementation skills, architectural thinking, and real-world problem-solving.

---

## Table of Contents
1. [Thread-Safe Rate Limiter](#1-thread-safe-rate-limiter)
2. [Custom Thread Pool with Priority Queue](#2-custom-thread-pool-with-priority-queue)
3. [Distributed Lock Manager](#3-distributed-lock-manager)
4. [Real-Time Notification System](#4-real-time-notification-system)
5. [Optimistic Locking with Retry Logic](#5-optimistic-locking-with-retry-logic)
6. [Circuit Breaker Pattern](#6-circuit-breaker-pattern)
7. [Memory-Efficient Event Streaming Processor](#7-memory-efficient-event-streaming-processor)
8. [Custom Connection Pool](#8-custom-connection-pool)
9. [Saga Pattern for Distributed Transactions](#9-saga-pattern-for-distributed-transactions)
10. [Multi-Tenant Data Isolation System](#10-multi-tenant-data-isolation-system)
11. [Deadlock Detection and Prevention System](#11-deadlock-detection-and-prevention-system)
12. [Custom Caching Strategy with Refresh-Ahead](#12-custom-caching-strategy-with-refresh-ahead)

---

## 1. Thread-Safe Rate Limiter

### Description
Design and implement a rate limiter that restricts the number of requests a user can make within a specific time window (e.g., 100 requests per minute). The solution must be thread-safe and handle concurrent requests efficiently. Additionally, discuss how this would work in a distributed environment with multiple application instances.

### Why is it needed over available solutions?
While libraries like Guava's RateLimiter and Bucket4j exist, implementing from scratch demonstrates:
- Deep understanding of concurrency primitives and thread safety
- Knowledge of different rate-limiting algorithms and their trade-offs
- Ability to design for distributed systems
- Understanding of CAP theorem implications in distributed rate limiting

### Hints - Expected Solution Requirements
- **Algorithm Choice**: Implement at least one algorithm (Token Bucket, Sliding Window, Fixed Window, or Sliding Window Log)
- **Thread Safety**: Use appropriate synchronization mechanisms (locks, atomic operations, concurrent collections)
- **Distributed Considerations**: Discuss centralized storage (Redis) vs local caching with eventual consistency
- **Performance**: Minimize lock contention, consider lock-free algorithms where possible
- **Configuration**: Support configurable rate limits per user/API key
- **Graceful Degradation**: Handle edge cases like clock skew, storage failures
- **Metrics**: Expose rate limit metrics (requests allowed, rejected, current usage)
- **Testing**: Demonstrate concurrent testing scenarios

---

## 2. Custom Thread Pool with Priority Queue

### Description
Implement a custom thread pool executor that processes tasks based on priority levels while ensuring fairness to prevent thread starvation. The pool should support dynamic sizing, graceful shutdown, and configurable rejection policies.

### Why is it needed over available solutions?
Java's `ThreadPoolExecutor` with `PriorityBlockingQueue` exists, but building from scratch shows:
- Understanding of producer-consumer patterns and blocking queues
- Knowledge of thread lifecycle management
- Ability to balance priority with fairness
- Deep understanding of thread pool internals and tuning

### Hints - Expected Solution Requirements
- **Priority Management**: Support multiple priority levels (HIGH, MEDIUM, LOW)
- **Fairness Mechanism**: Prevent low-priority task starvation (e.g., aging mechanism)
- **Thread Management**: Core and maximum pool size with dynamic scaling
- **Rejection Policies**: Implement policies like CallerRuns, Abort, Discard, DiscardOldest
- **Graceful Shutdown**: Distinguish between shutdown() and shutdownNow()
- **Task Cancellation**: Support for Future-based task cancellation
- **Monitoring**: Track active threads, queue size, completed tasks, rejected tasks
- **Thread Naming**: Meaningful thread names for debugging
- **Exception Handling**: Proper handling of uncaught exceptions in worker threads

---

## 3. Distributed Lock Manager

### Description
Design a distributed locking mechanism suitable for microservices architecture. The lock manager should handle scenarios where services need to coordinate access to shared resources across multiple instances. Address challenges like lock timeouts, deadlocks, and service crashes while holding locks.

### Why is it needed over available solutions?
While Redis Redlock, ZooKeeper, and database-based locks exist, implementing this demonstrates:
- Understanding of distributed systems challenges (network partitions, split-brain)
- Knowledge of consensus algorithms and their limitations
- Ability to design fault-tolerant systems
- Understanding of trade-offs between consistency and availability

### Hints - Expected Solution Requirements
- **Lock Acquisition**: Support blocking and non-blocking lock acquisition with timeout
- **Lock Release**: Automatic release on timeout, manual release, and crash recovery
- **Deadlock Prevention**: Implement timeout-based or detection mechanisms
- **Reentrant Locks**: Support for same service acquiring lock multiple times
- **Fencing Tokens**: Prevent issues with delayed lock releases (monotonically increasing tokens)
- **High Availability**: Handle storage layer failures gracefully
- **Lock Monitoring**: Track lock holders, wait times, and contention metrics
- **Comparison**: Discuss pros/cons vs Redis Redlock, ZooKeeper, database locks
- **Edge Cases**: Handle clock drift, network partitions, zombie lock holders

---

## 4. Real-Time Notification System

### Description
Architect a Spring Boot-based real-time notification system capable of handling millions of concurrent WebSocket connections. The system should deliver notifications to users with guaranteed delivery semantics and handle connection failures gracefully.

### Why is it needed over available solutions?
While Spring WebSocket and messaging frameworks exist, designing this end-to-end demonstrates:
- Understanding of WebSocket protocol and its limitations
- Knowledge of horizontal scaling challenges with stateful connections
- Ability to design for high availability and fault tolerance
- Understanding of message delivery guarantees

### Hints - Expected Solution Requirements
- **Connection Management**: Efficient handling of millions of concurrent WebSocket connections
- **Horizontal Scaling**: Strategy for distributing connections across multiple instances (sticky sessions, Redis Pub/Sub, message brokers)
- **Message Delivery**: At-least-once or exactly-once delivery guarantees
- **Reconnection Handling**: Automatic reconnection with message replay for missed notifications
- **Authentication**: Secure WebSocket connections with JWT or session-based auth
- **Backpressure**: Handle slow consumers without blocking fast ones
- **Monitoring**: Track active connections, message throughput, delivery failures
- **Fallback Mechanisms**: Graceful degradation to polling or SSE if WebSocket fails
- **Message Persistence**: Store undelivered messages for offline users
- **Load Balancing**: Discuss WebSocket-aware load balancing strategies

---

## 5. Optimistic Locking with Retry Logic

### Description
Design a solution for handling high-contention database updates using Spring Data JPA with optimistic locking. Implement intelligent retry mechanisms with exponential backoff and jitter. Discuss when to choose optimistic vs pessimistic locking strategies.

### Why is it needed over available solutions?
While Spring provides `@Version` annotation, implementing comprehensive retry logic demonstrates:
- Understanding of database concurrency control mechanisms
- Knowledge of transaction isolation levels and their implications
- Ability to handle contention gracefully without degrading performance
- Understanding of when to use different locking strategies

### Hints - Expected Solution Requirements
- **Optimistic Locking**: Implement using `@Version` annotation with proper exception handling
- **Retry Strategy**: Exponential backoff with jitter to avoid thundering herd
- **Max Retry Limit**: Configurable maximum retry attempts before failure
- **Conditional Retry**: Only retry on `OptimisticLockException`, not on business logic failures
- **Transaction Boundaries**: Proper transaction management for each retry attempt
- **Metrics**: Track retry counts, success rates, contention levels
- **Comparison**: Discuss when to use pessimistic locking (SELECT FOR UPDATE)
- **Isolation Levels**: Explain impact of different isolation levels on locking
- **Performance**: Minimize transaction duration to reduce contention window
- **Testing**: Simulate high-contention scenarios with concurrent threads

---

## 6. Circuit Breaker Pattern

### Description
Implement a circuit breaker pattern for protecting external API calls in a Spring Boot application. The circuit breaker should track failure rates, implement state transitions (CLOSED, OPEN, HALF_OPEN), and expose metrics for monitoring. Compare your implementation approach with existing libraries.

### Why is it needed over available solutions?
While Resilience4j and Hystrix exist, building from scratch demonstrates:
- Understanding of failure handling patterns in distributed systems
- Knowledge of state machine design
- Ability to implement observability and monitoring
- Understanding of cascading failure prevention

### Hints - Expected Solution Requirements
- **State Management**: Implement three states - CLOSED, OPEN, HALF_OPEN with proper transitions
- **Failure Tracking**: Sliding window-based failure rate calculation (count-based or time-based)
- **Thresholds**: Configurable failure rate threshold to open circuit
- **Timeout**: Configurable timeout for OPEN state before transitioning to HALF_OPEN
- **Half-Open Testing**: Limited number of test requests in HALF_OPEN state
- **Fallback Mechanism**: Support for fallback responses when circuit is OPEN
- **Metrics Exposure**: Integration with Micrometer/Prometheus for monitoring
- **Thread Safety**: Handle concurrent requests safely
- **Configuration**: Per-service or per-endpoint circuit breaker configuration
- **Comparison**: Discuss advantages of Resilience4j vs custom implementation
- **Integration**: Demonstrate integration with Spring AOP or RestTemplate/WebClient

---

## 7. Memory-Efficient Event Streaming Processor

### Description
Create a Spring Boot service that processes millions of events per second from Kafka while maintaining low memory footprint and minimal garbage collection overhead. Implement backpressure handling and ensure exactly-once processing semantics.

### Why is it needed over available solutions?
While Spring Kafka provides basic integration, optimizing for high throughput demonstrates:
- Deep understanding of JVM memory management and GC tuning
- Knowledge of reactive programming and backpressure
- Ability to design for extreme performance requirements
- Understanding of Kafka's delivery semantics

### Hints - Expected Solution Requirements
- **Backpressure Handling**: Implement flow control to prevent memory overflow
- **Exactly-Once Semantics**: Use Kafka transactions and idempotent producers/consumers
- **Memory Management**: Object pooling, off-heap storage, minimize object allocation
- **Batch Processing**: Process events in batches to improve throughput
- **Parallel Processing**: Multi-threaded consumption with proper partition assignment
- **Error Handling**: Dead letter queue for failed events, retry mechanisms
- **Monitoring**: Track lag, throughput, processing time, memory usage
- **GC Tuning**: Recommend GC algorithm and JVM flags for low-latency processing
- **Serialization**: Efficient serialization (Avro, Protobuf) to reduce overhead
- **State Management**: Handle stateful processing with Kafka Streams or custom state stores
- **Graceful Shutdown**: Commit offsets and cleanup resources properly

---

## 8. Custom Connection Pool

### Description
Design and implement a database connection pool from scratch. The pool should handle connection lifecycle management, validation, timeout handling, leak detection, and expose comprehensive monitoring metrics.

### Why is it needed over available solutions?
While HikariCP and Apache DBCP exist, implementing from scratch demonstrates:
- Understanding of resource pooling patterns
- Knowledge of connection lifecycle and JDBC internals
- Ability to implement monitoring and diagnostics
- Understanding of performance optimization techniques

### Hints - Expected Solution Requirements
- **Pool Sizing**: Configurable minimum and maximum pool size with dynamic scaling
- **Connection Validation**: Test connections before use (validation query or JDBC4 isValid)
- **Timeout Management**: Connection timeout, idle timeout, max lifetime
- **Leak Detection**: Track connection usage and warn about leaks
- **Thread Safety**: Handle concurrent connection requests safely
- **Connection Recycling**: Properly close and reset connections before returning to pool
- **Monitoring Metrics**: Active connections, idle connections, wait time, usage statistics
- **Blocking vs Non-blocking**: Support both blocking acquisition and timeout-based acquisition
- **Health Checks**: Periodic background validation of idle connections
- **Exception Handling**: Handle SQL exceptions and connection failures gracefully
- **Graceful Shutdown**: Close all connections and reject new requests during shutdown
- **Performance**: Minimize synchronization overhead, use concurrent data structures

---

## 9. Saga Pattern for Distributed Transactions

### Description
Design a saga orchestrator for managing distributed transactions across multiple microservices (e.g., order placement involving payment, inventory, and shipping services). Implement compensation logic for rollback scenarios and ensure idempotency of all operations.

### Why is it needed over available solutions?
While frameworks like Axon and Eventuate exist, designing from scratch demonstrates:
- Understanding of distributed transaction challenges and 2PC limitations
- Knowledge of event-driven architecture patterns
- Ability to design compensating transactions
- Understanding of eventual consistency

### Hints - Expected Solution Requirements
- **Orchestration vs Choreography**: Implement orchestration-based saga with central coordinator
- **Compensation Logic**: Define compensating transactions for each step
- **Idempotency**: Ensure all operations can be safely retried
- **State Management**: Persist saga state for recovery after failures
- **Timeout Handling**: Handle service timeouts and implement retry logic
- **Failure Recovery**: Automatic recovery and compensation on failures
- **Saga Execution**: Sequential or parallel step execution where possible
- **Event Sourcing**: Consider event sourcing for audit trail
- **Monitoring**: Track saga execution status, success/failure rates
- **Testing**: Demonstrate failure scenarios and compensation flows
- **Isolation**: Handle concurrent sagas affecting same resources
- **Communication**: Use async messaging (Kafka, RabbitMQ) for service communication

---

## 10. Multi-Tenant Data Isolation System

### Description
Architect a Spring Boot application supporting multiple tenants with strict data isolation. Implement tenant context propagation across asynchronous operations, thread boundaries, and database connections. Discuss performance implications and optimization strategies.

### Why is it needed over available solutions?
While Spring provides some multi-tenancy support, comprehensive implementation demonstrates:
- Understanding of security and data isolation requirements
- Knowledge of Spring's context propagation mechanisms
- Ability to design for performance at scale
- Understanding of different multi-tenancy models

### Hints - Expected Solution Requirements
- **Tenant Identification**: Extract tenant ID from JWT, header, or subdomain
- **Context Propagation**: Use ThreadLocal or Context holders with proper cleanup
- **Async Propagation**: Propagate tenant context to @Async methods and CompletableFuture
- **Database Isolation**: Implement schema-per-tenant, database-per-tenant, or row-level security
- **Connection Pooling**: Separate connection pools per tenant or shared pool with tenant switching
- **Caching**: Tenant-aware caching with proper key isolation
- **Security**: Prevent cross-tenant data access through SQL injection or API manipulation
- **Performance**: Minimize overhead of tenant resolution and context switching
- **Monitoring**: Track per-tenant metrics (requests, errors, resource usage)
- **Configuration**: Support tenant-specific configuration overrides
- **Testing**: Demonstrate concurrent requests from multiple tenants
- **Migration**: Strategy for onboarding new tenants and data migration

---

## 11. Deadlock Detection and Prevention System

### Description
Design a monitoring and prevention system that can detect potential deadlocks in application thread pools and database transactions. Implement automatic recovery mechanisms and build preventive measures into the architecture.

### Why is it needed over available solutions?
While JVM provides thread dump analysis and databases have deadlock detection, proactive system demonstrates:
- Deep understanding of deadlock conditions and prevention
- Knowledge of thread dump analysis and diagnostics
- Ability to design self-healing systems
- Understanding of resource ordering and lock hierarchies

### Hints - Expected Solution Requirements
- **Thread Deadlock Detection**: Use ThreadMXBean to detect thread deadlocks periodically
- **Database Deadlock Detection**: Monitor database logs and metrics for deadlock events
- **Lock Ordering**: Implement and enforce consistent lock acquisition order
- **Timeout-Based Prevention**: Use timed lock acquisition to prevent indefinite waiting
- **Deadlock Recovery**: Automatic thread interruption or transaction rollback on detection
- **Resource Graph**: Build wait-for graph to visualize dependencies
- **Alerting**: Send alerts when deadlocks are detected
- **Metrics**: Track deadlock frequency, affected threads/transactions
- **Prevention Guidelines**: Document and enforce coding standards to prevent deadlocks
- **Testing**: Create test scenarios that intentionally cause deadlocks
- **Thread Dump Analysis**: Automated parsing and analysis of thread dumps
- **Proactive Monitoring**: Detect potential deadlock situations before they occur

---

## 12. Custom Caching Strategy with Refresh-Ahead

### Description
Extend the concept of an LRU (Least Recently Used) cache to implement a refresh-ahead caching strategy. The cache should proactively update frequently accessed items before they expire, identify hot keys, and handle cache stampede scenarios.

### Why is it needed over available solutions?
While Caffeine and Guava caches provide refresh capabilities, implementing from scratch demonstrates:
- Understanding of cache eviction policies and their trade-offs
- Knowledge of predictive algorithms for cache warming
- Ability to handle thundering herd problems
- Understanding of cache coherence in distributed systems

### Hints - Expected Solution Requirements
- **LRU Implementation**: Base implementation using LinkedHashMap or custom doubly-linked list
- **Refresh-Ahead Logic**: Asynchronously refresh entries before expiration based on access patterns
- **Hot Key Detection**: Track access frequency to identify frequently accessed keys
- **Cache Stampede Prevention**: Use locking or single-flight pattern to prevent multiple refreshes
- **TTL Management**: Support configurable time-to-live and time-to-refresh
- **Async Refresh**: Background thread pool for refresh operations without blocking reads
- **Fallback**: Return stale data if refresh fails, with configurable staleness tolerance
- **Thread Safety**: Handle concurrent reads, writes, and refreshes safely
- **Metrics**: Track hit rate, miss rate, refresh rate, eviction rate
- **Size Management**: Support both count-based and memory-based size limits
- **Distributed Considerations**: Discuss cache invalidation in multi-instance deployments
- **Performance**: Minimize lock contention, use concurrent data structures where appropriate

---

## Supplementary Theory Questions

### 13. Java Memory Model & Happens-Before Relationship
**Question**: Explain how the Java Memory Model guarantees visibility of changes across threads. When would you use `volatile` vs `synchronized` vs `AtomicReference`? What are the implications of false sharing in concurrent code?

**Why Important**: Understanding JMM is crucial for writing correct concurrent code and debugging subtle race conditions.

---

### 14. Spring Transaction Propagation & Isolation
**Question**: Explain scenarios where `REQUIRES_NEW` vs `NESTED` propagation would be appropriate. How does Spring handle transaction rollback with checked vs unchecked exceptions? What are the pitfalls of `@Transactional` on private methods?

**Why Important**: Proper transaction management is critical for data consistency and application correctness.

---

### 15. JVM Garbage Collection Tuning
**Question**: For a high-throughput, low-latency Spring application, which GC algorithm would you choose and why? How would you diagnose and resolve long GC pauses affecting application performance?

**Why Important**: GC tuning directly impacts application performance and user experience in production systems.

---

## How to Use This Repository

1. **For Interviewers**: Use these questions to assess candidates' depth of knowledge and practical problem-solving abilities
2. **For Candidates**: Practice implementing these solutions to strengthen your understanding of advanced Java and Spring concepts
3. **For Learning**: Each question can be implemented as a separate module in this project for hands-on practice

## Contributing

Feel free to add more questions or improve existing ones by submitting pull requests.

## License

This content is provided for educational and interview preparation purposes.
