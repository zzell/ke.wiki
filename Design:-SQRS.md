## CQRS Command Query Responsibility Segregation
https://martinfowler.com/bliki/CQRS.html

### CQS Command-Query Segregation
Repository's methods should have consist of two types:
- Queries (return values without side effects)
- Commands (change values without returning result)

Queries are aggregated (presentation) models; writes are entities.

Pros: 
- Separate logic, easy to debug.

### CQRS
CQRS has multiple different implementations, but the main idea is the same as for **CQS** but at service level,
usually it refers to dedicated microservices for data reads and writes. Usually such systems involve different
synchronized databases for reads and writes, or in-memory cache exposed and updated by command service to 
read service. It plays well with event-based models.

Pros:
- Databases can be configured differently e.g. no indexing for writes.
- Different scalability needs for different databases

Cons: 
- Database synchronization
- Consistency.
