## Event Sourcing
Everything that happens in the system represented as atomic events stored in DB (Event Store) 
where events stored with change information instead of data itself. All events are coming one after 
another it's impossible to delete/revert an event. Current state of the system can be reproduced 
from event's history.

Pros:
- It doesn't loose information

Cons: 
- Store price.
- No way to change historical events.

Examples:
- Bank account
- Jira ticket history
