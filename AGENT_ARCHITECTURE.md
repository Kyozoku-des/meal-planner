```mermaid
graph TD
    G([Plan my cooking for the next week]) --> P

    subgraph OUTER [1 - Plan and Execute - outer loop]
        P[Planner: decompose goal into steps]
        Q[Step queue - check recipies, check products, prices etc.]
        C{4 - Reflection: can cook selected recepies?}
    end

    subgraph INNER [2 - ReAct with tools - inner loop]
        T[Thought: reason about step]
        A[Action: propose tool call]
        RISK{3 - HITL gate: sensitive?}
        X[Execute tool]
        O[Observation: tool result]
        DONE{Step complete?}
    end

    H[Human: approve / modify / reject]
    G2([Final output])

    P --> Q --> T
    T --> A
    A --> RISK
    RISK -->|no| X
    RISK -->|yes| H
    H -->|approve| X
    H -->|reject| T
    X --> O
    O --> DONE
    DONE -->|not yet| T
    DONE -->|more steps| Q
    DONE -->|all done| C
    C -->|feedback| P
    C -->|yes| G2
```