# Core Architectural Patterns

## Layered Architecture
- **Structure**: Presentation → Business → Data layers
- **Benefits**: Separation of concerns, testability
- **Trade-offs**: Performance overhead, rigidity
- **Evolution**: Can evolve to hexagonal architecture

## Event-Driven Architecture
- **Structure**: Event producers → Event router → Event consumers
- **Benefits**: Loose coupling, scalability, real-time processing
- **Trade-offs**: Complexity, eventual consistency
- **Patterns**: Pub/Sub, Event Sourcing, CQRS

## Microservices Architecture
- **Structure**: Independent services with own data stores
- **Benefits**: Independent deployment, technology diversity
- **Trade-offs**: Network complexity, data consistency
- **Patterns**: API Gateway, Service Mesh, Saga pattern

## Hexagonal Architecture (Ports & Adapters)
- **Structure**: Core domain → Ports → Adapters
- **Benefits**: Testability, flexibility, domain focus
- **Trade-offs**: Initial complexity, abstraction overhead
- **Use cases**: Complex business logic, multiple integrations

## Serverless Architecture
- **Structure**: Functions as a Service (FaaS) + managed services
- **Benefits**: No infrastructure management, auto-scaling
- **Trade-offs**: Vendor lock-in, cold starts, debugging
- **Patterns**: Function composition, event triggers

## Pipeline Architecture
- **Structure**: Sequential processing stages
- **Benefits**: Clear data flow, parallelization
- **Trade-offs**: Rigidity, error propagation
- **Use cases**: Data processing, CI/CD, ETL

## Space-Based Architecture
- **Structure**: Processing units + virtualized middleware
- **Benefits**: Extreme scalability, elasticity
- **Trade-offs**: Complexity, cost
- **Use cases**: High-volume, variable load applications