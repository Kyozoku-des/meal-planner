```mermaid
graph TD
    G([Plan my cooking for the next week]) --> P

    subgraph OUTER [1 - Plan and Execute - outer loop]
        P[Planner: decompose goal into steps]
        Q[Step queue - check recipes, check inventory, find products etc.]
        C{4 - Reflection: can cook selected recipes?}
    end

    subgraph INNER [2 - ReAct with tools - inner loop]
        T[Thought: reason about step]
        A[Action: propose tool call]
        RISK{3 - HITL gate: needs user input?}
        X[Execute tool]
        O[Observation: tool result]
        DONE{Step complete?}
    end

    H[Human: answers question, e.g. what to do with an out-of-stock ingredient]
    G2([Final output: cart ready, user approves after the loop])
    F([Run failed])

    P --> Q --> T
    T --> A
    A --> RISK
    RISK -->|no| X
    RISK -->|yes: ask_user, run pauses| H
    H -->|answer| O
    X --> O
    O --> DONE
    DONE -->|not yet| T
    DONE -->|more steps| Q
    DONE -->|all done| C
    DONE -->|step limit reached or error| F
    C -->|feedback, within retry limit| P
    C -->|retry limit reached| F
    C -->|yes| G2
```
