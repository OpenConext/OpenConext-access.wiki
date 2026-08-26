```mermaid
sequenceDiagram
    actor SP
    participant SPDash as SP Dashboard
    participant Jira
    actor Engineer as SURF Support Engineer
    participant IdPDash as IdP Dashboard
    actor IdP
    actor Users as IdP Users

    rect rgb(240, 248, 255)
        Note over SP,Jira: Cycle 1 — Production status request
        SP->>SPDash: Request production status (optionally set idp_only flag)
        SPDash->>Jira: Create ticket
        Engineer->>Jira: Pick up ticket
        Engineer->>SPDash: Change SP state to prodaccepted
        Engineer->>Jira: Close ticket
        Jira-->>SP: Email notification (prodaccepted)
    end

    rect rgb(245, 255, 240)
        Note over SP,IdP: Cycle 2 — Invitation to IdP
        SP->>SPDash: Send invitation link for selected IdP(s)
        SPDash->>Jira: Create ticket
        Engineer->>Jira: Pick up ticket
        Engineer->>IdPDash: Send invitation request to IdP
        IdPDash-->>IdP: Email with non-guessable link
    end

    rect rgb(255, 248, 240)
        Note over IdP,Jira: Cycle 3 — Connection request & setup
        Note over IdP,SP: Even though SP is idp_only,<br/>IdP can request a connection
        IdP->>IdPDash: Request connection (via link)
        IdPDash->>Jira: Create ticket
        Engineer->>Jira: Pick up ticket
        Engineer->>SPDash: Connect SP and IdP
        Engineer->>IdPDash: Connect SP and IdP
        Engineer->>Jira: Close ticket
        Jira-->>IdP: Email notification (connected)
    end

    Users->>SP: Access SP via IdP
```