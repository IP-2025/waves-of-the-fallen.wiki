# Calculation

## Basic FP Weights

| Functional Unit          | Simple | Medium | Complex |
|--------------------------|-----|---------|------|
| External Inputs (EI)     | 3   | 4       | 6    |
| External Outputs (EO)    | 4   | 5       | 7    |
| External Enquired (EQ)   | 3   | 4       | 6    |
| Internal Logic Files (ILF)| 7   | 10      | 15   |
| External Interface Files (EIF)| 5   | 7       | 10   |

### External Inputs (EI)

Data that enters the system

| Feature | Category | Complexity | Points (estimated) |
|---------|----------|------------|--------------------|
| Player login (Email / Guest) | EI | Medium | 4 |
| Controls (Touch, Movement, Attack) | EI | Complex | 6 |
| Weapon/Item Selection Before Start | EI | Medium | 4 |
| In-game Shop (Skins, Items) | EI | Medium | 4 |
| Settings (Sound, Graphics, Language) | EI | Simple | 3 |

--- 

### External Outputs (EO)

Data that the system sends out

| Feature | Category | Complexity | Points (estimated) |
|---------|----------|------------|--------------------|
| Matchmaking / Lobby Display | EO | Medium | 5 |
| Game UI (HP, EXP, Wave, Time) | EO | Medium | 5 |
| Push Notifications (e.g., Events, Friends) | EO | Simple | 3 |

--- 

### External Enquired (EQ)

External systems or files the software interacts with

| Feature | Category | Complexity | Points (estimated) |
|---------|----------|------------|--------------------|
| Creating/Joining Multiplayer Lobby | EQ | Complex | 6 |

--- 

### Internal Logic Files (ILF)

Internal data files or databases that are used by the system

| Feature | Category | Complexity | Points (estimated) |
|---------|----------|------------|--------------------|
| Wave Logic / Enemy Spawn | ILF | Complex | 10 |
| Character Management (Stats, Level, Upgrades) | ILF | Complex | 10 |
| Enemy Logic (HP, Behavior, Spawn Rate) | ILF | Complex | 10 |

--- 

### External Interface Files (EIF)

External data files or databases that are used by the system

| Feature | Category | Complexity | Points (estimated) |
|---------|----------|------------|--------------------|
| Multiplayer Sync (Positions, Events) | EIF | Complex | 7 |
| In-App Purchase Integration | EIF | Medium | 5 |







