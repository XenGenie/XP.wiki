```mermaid
graph TB
    A[Basic Class (Level 5)]
    B[Intermediate Class (Level 10)]
    C[Advanced Class (Level 15)]
    D[Specialist Class (Level 20)]
    E[Expert Class (Level 25)]
    F[Master Class (Level 30)]
    G[Legendary Class (Level 35)]
    H[Epic Class (Level 40)]
    I[Ultimate Class (Level 50)]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I

    subgraph Warrior Class Progression
        Warrior[Warrior]
        Dragoon[Dragoon]
        Knight[Knight]
        Berserker[Berserker]
        Gladiator[Gladiator]
        Champion[Champion]
        Hero[Hero]
        Legend[Legend]
        Immortal[Immortal]
    end

    Warrior --> Dragoon
    Dragoon --> Knight
    Knight --> Berserker
    Berserker --> Gladiator
    Gladiator --> Champion
    Champion --> Hero
    Hero --> Legend
    Legend --> Immortal

```