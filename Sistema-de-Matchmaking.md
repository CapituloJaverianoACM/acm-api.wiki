# Crear un arbol de matchmaking

```mermaid
sequenceDiagram
    autonumber
    participant post as POST /matchmaking/create
    participant matchmaking as Matchmaking Handler
    participant participation as Participation Handler
    participant DB as Mongo
    post->>+matchmaking: call
    matchmaking->>+participation: getParticipationByContestId()
    participation-->>-matchmaking: participation[]
    matchmaking->>matchmaking: makeMatches()
    matchmaking->>+DB: createRank()
    DB-->>-matchmaking: ack
    matchmaking-->>-post: return
```