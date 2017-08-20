InstantUssd is using an event-driven architecture. Whenever a USSD request is received, InstantUssd triggers a `UssdEvent` containing details about the the last served `menu_id`. This event is then processed by a `listener` of the **same name** as the _last served_ `menu_id`.

### Terminology

- A `Listener` is any PHP callback that reacts to a UssdEvent.
- An `EventManager` aggregates listeners for the UssdEvent.