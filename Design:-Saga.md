### Saga
https://youtu.be/YPbGW3Fnmbc

Saga design pattern is a way to manage data consistency in distributed transaction scenarios.
A saga is a sequence of transactions that updates each service and publishes a message or event
to trigger the next transaction step. If a step fails, the saga executes compensating transactions
that counteract the preceding transactions.

Transactions are:
- A - Atomicity
- C - Consistency
- I - Isolation
- D - Durability

In microservice world each service has its own database. If db was shared it would take a lot of
efforts to change some table, because it would require changes in all services, and they 
wouldn't be loosely coupled. Saga is the solution of how to keep consistency between services (databases).

In Saga services rollback on an invalid step.

Choreography - Services decide what to do.
Orchestration - Services expose API invoked by the coordinator (state machine).

Saga can be implemented via REST, but it's weak, and there are no guarantees, no high-availability, so
usually saga is used in event-driven models.
