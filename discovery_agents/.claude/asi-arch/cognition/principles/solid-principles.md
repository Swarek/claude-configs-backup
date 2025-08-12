# SOLID Principles

## Single Responsibility Principle (SRP)
- Each module should have one reason to change
- Applies to: Classes, functions, microservices, agents
- Pattern: Separation of concerns

## Open/Closed Principle (OCP)
- Open for extension, closed for modification
- Applies to: APIs, plugin systems, framework design
- Pattern: Strategy pattern, plugin architecture

## Liskov Substitution Principle (LSP)
- Derived types must be substitutable for base types
- Applies to: Inheritance hierarchies, interface design
- Pattern: Contract-based design

## Interface Segregation Principle (ISP)
- Clients shouldn't depend on interfaces they don't use
- Applies to: API design, service contracts
- Pattern: Role interfaces, micro-interfaces

## Dependency Inversion Principle (DIP)
- Depend on abstractions, not concretions
- Applies to: Layered architecture, dependency injection
- Pattern: Ports and adapters, hexagonal architecture

## Architectural Impact
- Microservices: Each service follows SRP
- Event-driven: OCP through event handlers
- API Gateway: ISP through specific endpoints
- Clean Architecture: DIP at its core