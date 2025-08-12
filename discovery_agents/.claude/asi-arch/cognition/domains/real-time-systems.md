# Real-Time Systems Architecture Patterns

## Domain Characteristics
- **Latency Requirements**: <100ms typical, <10ms critical
- **Consistency Models**: Eventual, causal, or strong
- **Scalability Needs**: Horizontal scaling essential
- **Failure Tolerance**: Zero downtime requirements

## Proven Patterns

### Event Streaming + Message Queue
- **Use case**: Event sourcing, CQRS, distributed logging
- **Stack**: Kafka/Pulsar + Redis/RabbitMQ
- **Scalability**: Partitioning and consumer groups

### Event Streaming Architecture  
- **Use case**: Analytics, monitoring, IoT
- **Stack**: Kafka/Pulsar + Stream processors
- **Benefits**: Replay capability, ordering guarantees

### LMAX Disruptor Pattern
- **Use case**: Financial trading, gaming
- **Technique**: Ring buffer, mechanical sympathy
- **Performance**: Millions of events/second

### Actor Model
- **Use case**: Distributed systems, gaming
- **Implementation**: Akka, Orleans, Elixir
- **Benefits**: Location transparency, supervision

## Anti-Patterns to Avoid
1. **Polling**: Wastes resources, adds latency
2. **Shared mutable state**: Race conditions
3. **Synchronous chains**: Latency accumulation
4. **Large messages**: Network congestion

## Performance Optimizations
- **Edge computing**: Process closer to users
- **Binary protocols**: Reduce parsing overhead  
- **Connection pooling**: Reuse expensive connections
- **Batch processing**: Amortize fixed costs

## Emerging Trends
- **WebRTC**: P2P real-time communication
- **gRPC streaming**: Efficient bidirectional streams
- **Edge functions**: Cloudflare Workers, Deno Deploy
- **CRDTs**: Conflict-free replicated data types