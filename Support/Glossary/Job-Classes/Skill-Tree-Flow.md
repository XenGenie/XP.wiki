```mermaid
graph TB
    A[Basic Class Group]
    B[Intermediate Class Group]
    C[Advanced Class Group]
    D[Specialist Class Group]
    E[Expert Class Group]
    F[Master Class Group]
    G[Legendary Class Group]
    H[Epic Class Group]
    I[Ultimate Class]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I

    subgraph Basic Class Group
        NoviceMage[Novice Mage]
        Squire[Squire]
        Rookie[Rookie]
        Scout[Scout]
        Apprentice[Apprentice]
    end

    subgraph Intermediate Class Group
        WhiteMage[White Mage]
        GreenMage[Green Mage]
        Warrior[Warrior]
        Thief[Thief]
        Ranger[Ranger]
    end

    WhiteMage -- "Novice Mage + Apprentice" --> NoviceMage
    WhiteMage -- "Novice Mage + Apprentice" --> Apprentice
    GreenMage -- "Novice Mage + Scout" --> NoviceMage
    GreenMage -- "Novice Mage + Scout" --> Scout
    Warrior -- "Squire + Apprentice" --> Squire
    Warrior -- "Squire + Apprentice" --> Apprentice
    Thief -- "Rookie + Squire" --> Rookie
    Thief -- "Rookie + Squire" --> Squire
    Ranger -- "Scout + Rookie" --> Scout
    Ranger -- "Scout + Rookie" --> Rookie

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