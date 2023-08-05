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

    Warrior -- "Warrior" --> Dragoon
    Dragoon -- "Warrior + Monk" --> Knight
    Knight -- "Warrior + Paladin" --> Berserker
    Berserker -- "Warrior + Barbarian" --> Gladiator
    Gladiator -- "Warrior + Knight + Monk Level 20 + Mage Level 15" --> Champion
    Champion -- "Gladiator + Warlock + Archmage Level 30 + Thief Level 25" --> Hero
    Hero -- "Champion + Phantom" --> Legend
    Legend -- "Hero + Pugilist" --> Immortal

    subgraph Warrior Class Tree
        Fighter[Fighter]
        Gladiator[Gladiator]
        Master[Master]
        Knight[Knight]
        Soldier[Soldier]
        Samurai[Samurai]
        Parivir[Parivir]
        MasterMonk[Master Monk]
        SwordSaint[Holy Swordsman]
        WarriorChampion[Warrior/Champion]
        DarkKnight[Dark Knight]
        Defender[Defender]
        DivineKnight[Divine Knight]
        DragonKnight[Dragon Knight]
        FellKnight[Dark Knight]
        HolyKnight[Holy Knight]
        MagicKnight[Magic Knight]
        Netherseer[Hell Knight]
        Paladin[Paladin]
        Ravager[Ravager]
        RuneKnight[Rune Knight]
        Templar[Templar]
        WarriorOfLight[Warrior of Light]
    end

```