
```mermaid
flowchart TD
    A([Start]) --> B[/Display Welcome Message/]
    B --> C[Total = 0]
    C --> D[/Input Gemstone Number and Carat/]

    D --> E{Stone == 1?}
    E -->|Yes| F[Price = 5000<br/>Name = Diamond]
    E -->|No| G{Stone == 2?}

    G -->|Yes| H[Price = 3000<br/>Name = Emerald]
    G -->|No| I{Stone == 3?}

    I -->|Yes| J[Price = 2500<br/>Name = Ruby]
    I -->|No| K{Stone == 4?}

    K -->|Yes| L[Price = 2000<br/>Name = Sapphire]
    K -->|No| M[/Display Invalid Gemstone Type/]

    M --> D

    F --> N[Value = Carat * Price]
    H --> N
    J --> N
    L --> N

    N --> O{Value < 3000?}
    O -->|Yes| P[Level = Low]
    O -->|No| Q{Value <= 10000?}

    Q -->|Yes| R[Level = Medium]
    Q -->|No| S[Level = High]

    P --> T[/Display Name, Price and Level/]
    R --> T
    S --> T

    T --> U[Total = Total + Value]
    U --> V[/Ask: Calculate Another Gemstone?/]

    V --> W{Answer == yes?}
    W -->|Yes| D
    W -->|No| X[/Display Final Total/]

    X --> Y([End])
```
