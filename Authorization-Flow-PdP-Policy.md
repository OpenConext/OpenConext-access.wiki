The following flow represent the authorization for a User in Access for PdP Policy.
```mermaid
flowchart TD
    A["User views Application (SP or RP)"] --> B{"User is Institution Admin?"}

    B -- No --> NA["No Access to Policies"]

    B -- Yes --> C{"Application connected<br/>to User IdP?"}

    C -- No --> NA

    C -- Yes --> D{"Policy has<br/>Identity Providers?"}

    D -- Yes --> E{"One Policy IdP equals<br/>User IdP?"}

    E -- Yes --> FA["Full Access"]
    E -- No --> RA["Read Access"]

    D -- No --> F{"User IdP institution_guid<br/>equals Policy institution_guid?"}

    F -- Yes --> FA
    F -- No --> RA

```