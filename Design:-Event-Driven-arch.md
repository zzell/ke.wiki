### Event-Driven architecture
https://youtu.be/ksRCq0BJef8 \
https://martinfowler.com/tags/event%20architectures.html

In Event-driven arch microservices communicated primarily with asynchronous events.
Each service publishes an event whenever it update its data. Other service subscribe to events. When an event 
is received, a service updates its data.

- Publish/Subscribe messaging
- Bunch of topics with subscribers
- Data is eventually consistent
