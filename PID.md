# Waves of the Fallen

## Foreword:
**"Team"** refers in the following document to all contributors of **IP-2-SS-2025 from HFT Stuttgart** under the leadership of Prof. Dr.-Ing. Gerhard Wanner.

**This specifically includes:**\
Raphael Haschka\
Paul Kaufmann\
Marko Piplica\
Gabriele Cota\
Paul Durz\
Chris Rappold\
Manuel Holm\
Bilal Ibrahim\
Jack Xie\
Max Friebertshaeuser\
York Koch\
Benedikt Lang\
Lenny Wilkens\
Onur Özdemir\
Ron Seifried

## Metadata
**Authors:** Team\
**Responsible for content:** Team\
**Version:** 1.0\
**Release Date:** 12.7.2010\
**Status:**
- [x] In Progress  
- [ ] Under Coordination  
- [ ] Released

**Quality Assurance:**\
**Release:** 

---

## Change Overview

| Version | Date | Changed Pages, Chapters | Remarks |
|---------|------------|-------------------------|-------------|
| 0.1 | 26.03.2025 | All | First Creation |

---

&nbsp;

&nbsp;

## Contents

1. [Project Definition](#projectdefinition)  
   1. [High Level Design](#high-level-design)
   2. [Desired Goals and Results](#desired-goals-and-results)
   3. [Multiplayer](#multiplayer-overview)
   4. [Project Scope and Exclusions](#projectscope-and-exclusions)
   5. [Limitations, Constraints, and Exceptions](#limitations-constraints-and-exceptions)
   6. [Users and all other known Stakeholders](#users-and-all-other-known-stakeholders)
   7. [Interfaces](#interfaces)
2. [Project Solution Approach](#projectsolutionapproach)  
3. [Business Case](#businesscase)  
   1. [Management Summary](#managementsummary)
   2. [Reasons](#reasons)
   3. [Options](#options)
   4. [Expected Benefits and Benefit Tolerance](#expected-benefits-and-benefit-tolerance)
   5. [Expected Negative Side Effects](#expected-negative-side-effects)
   6. [Timeline](#timeline)
   7. [Costs](#costs)
   8. [Investment Calculation](#investmentcalculation)
   9. [Main Risks](#mainrisks)
4. [Project Management Team Structure](#projectmanagementteamstructure)  
5. [Role Description](#roledescription)  
6. [Quality Management](#qualitymanagementstrategy)



   1. [Quality Requirements](#qualityRequirements)
   2. [Quality Management Procedures](#qualitymanagementprocedures)
      1. [Quality Planning](#qualityplanning)
      2. [Quality Control](#qualitycontrol)
      3. [Quality Assurance](#qualityassurance)
   3. [Tools and Techniques](#tools-and-techniques)
   4. [Documentation](#documentation)
   5. [Reporting](#reporting)
   6. [Scheduling of Quality Management Activities](#scheduling-of-quality-management-activities)
   7. [Roles and Responsibilities](#roles-and-responsibilities)  
7. [Configuration Management Strategy](#configurationmanagementstrategy)  
   1. [Introduction](#introduction)
   2. [Configuration Management Procedures](#configurationmanagementprocedures)
   3. [Processes for Managing Open Issues](#processes-for-managing-open-issues)
   4. [Techniques and Methods](#techniques-and-methods)
   5. [Documentation](#documentation)
   6. [Reporting](#reporting)
   7. [Scheduling](#scheduling)
   8. [Roles and Responsibilities](#roles-and-responsibilities)
   9. [Priority Rating Scale](#priorityratingscale)
   10. [Severity Rating Scale](#severityratingscale)
8. [Risk Management Strategy](#riskmanagementstrategy)  
   1. [Introduction](#introduction)
   2. [Risk Management Procedures](#riskmanagementprocedures)
   3. [Tools and Techniques](#tools-and-techniques)
   4. [Documentation](#documentation)
   5. [Reporting](#reporting)
   6. [Scheduling of Risk Management Activities](#scheduling-of-risk-management-activities)
   7. [Roles and Responsibilities](#roles-and-responsibilities)
   8. [Rating Scales for Probability and Impact](#ratingscales-for-probability-and-impact)
   9. [Time Proximity](#timeproximity)
   10. [Risk Categories](#riskcategories)
   11. [Risk Treatment Categories](#risktreatmentcategories)
   12. [Early Warning Indicators](#earlywarningindicators)
   13. [Risk Tolerances](#risktolerances)
   14. [Risk Budget and Usage Guidelines](#riskbudget-and-usage-guidelines)
9. [Communication Management Strategy](#communicationmanagementstrategy)  
   1. [Introduction](#introduction)
   2. [Communication Procedures](#communicationprocedures)
   3. [Techniques and Methods](#techniques-and-methods)
   4. [Documentation Rules](#documentationrules)
   5. [Reporting Rules](#reportingrules)
   6. [Scheduling](#scheduling)
   7. [Roles and Responsibilities](#roles-and-responsibilities)
   8. [Stakeholder Analysis](#stakeholderanalysis)
   9. [Information Requirements of All Involved Parties](#information-requirements-of-all-involved-parties)
10. [Project Plan](#projectplan)
    1. [Functional Point Estimation](#fpestimation)
    2. [Issue Estimation](#issueEstimation)
    3. [Planning Preconditions](#planningpreconditions)
    4. [External Dependencies](#externaldependencies)
    5. [Planning Assumptions](#planningassumptions)
    6. [Involved Experiences](#involvedexperiences)
    7. [Monitoring and Control](#monitoring-and-control)
    8. [Budget Planning](#budgetplanning)
    9. [Tolerance for Scope, Time, and Costs](#tolerance-for-scope-time-and-costs)
    10. [Product Description including Quality Tolerances](#product-description-including-quality-tolerances)
    11. [Scheduling](#scheduling)


11. [Project Control Tools](#projectcontroltools)  
12. [Appendix](#appendix)
    1. [Open Issues Register](#openissuesregister)
    2. [Configuration Item Record](#configurationitemrecord)
    3. [Product Status Account](#productstatusaccount)
    4. [Quality Register](#qualityregister)
    5. [Risk Register](#riskregister)

---

## <a id="projectdefinition"></a>1. Project Definition

### <a id="high-level-design"></a>1.i High Level Design

#### General

- **Gold** = overarching currency for character upgrades
- **XP** = currency within a game

The game consists of multiple waves that become more difficult as the game progresses. Every 3 waves, the player enters the shop.

***Italic = Optional features (depending on available time)***

&nbsp;

---

#### Enemies

##### Movement / Behavior:

- Run directly towards the player without complex pathfinding.
- In higher waves, the difficulty increases → enemies have more health, are faster, etc.
- Different movement per enemy type.

##### Attack Types:

- Primarily melee (punching, biting, ramming, etc.)
- Later also ranged (arrows, magic, projectiles)
- Special enemies/bosses with unique attacks:
  - Explosion attacks / area damage
  - Spawning additional enemies around themselves
  - Jump attacks forward
  - Increased attack speed, etc.
- Special enemies/bosses have a unique design for clear distinction.
- *Different ranges (e.g., enemies standing at the edge with a “base” around them).*

##### Attributes:

- Varying health points, damage values, attack speeds, movement speeds, and special attacks
- Special enemies/bosses with special abilities like shields or healing other enemies
- **Spawn rate varies depending on current enemy count:**
  - Few enemies → increased spawn rate
  - Many enemies → reduced spawn rate

##### Rewards:

- Player receives **XP per kill**, tougher enemies grant more XP
- *Rare special items can drop from tough enemies:*
  - ***Nuke***
  - ***Double points***
  - ***Temporary buffs (e.g., from potions)***
- *Special items remain on the ground until the end of the wave*

&nbsp;

---

#### Player

##### Inventory:

- All weapon slots are always available during waves

##### Level:

- Player always starts at wave 1.
- No overarching leveling between games (except gold for character upgrades)

##### Base Stats:

- **Health**: Starting value of 100 HP, can be increased via stats
- **Speed and other stats** can be improved via XP in the shop or gold in the character main menu
- **Stats and upgrades are individual per character**

##### *Special Abilities:*

- *Some characters have special abilities (e.g., healing, explosions, shield)*
- *Special ability can be used once per **round** (between shop visits)*
- *It is recharged after each shop visit*

&nbsp;

---

#### Shop System

##### How to get new weapons?

- See **Purchase Options**

##### How to upgrade stats and weapons?

- See **Purchase Options**

##### Access:

- After a successful boss fight, the player automatically enters the shop
- **Singleplayer:** Shop closes automatically after **1 minute** or anytime via button
- **Weapon selection:** 10 sec time limit, otherwise random selection

##### Currency:

- **Only in-game currency (XP/Gold), no real money**
- XP earned through kills and special drops
- **Multiplayer:** XP is player-specific and non-transferable
- XP is earned per kill, bosses grant gold every 3rd wave

##### Purchase Options:

- Stats and weapon upgrades are **limited**
- All characters have access to the same purchases, but specific classes receive **specific advantages** (e.g., archer +5 range, +10 shot speed)
- After each boss, **two menus with 3 items each** appear:
  1. **Choose new weapon** (one must be chosen)
  2. **Upgrade stats/weapon** (zero or one choice, reroll possible)
  - **New weapons are free, upgrades cost XP** (increasing cost per level)

&nbsp;

---

#### Characters

- Different characters with individual strengths/weaknesses
- Some have more health, others more attack power, faster movement, etc.
- **Character is selected in the start menu and remains until the end**
- At the beginning only **one character available**, others unlockable with **gold**
- **Gold is earned per game**, character upgrades only available after reaching endless mode
- Character stats can be leveled with gold in the menu

&nbsp;

---

#### Items

##### Weapons:

- Melee and ranged weapons
- Attributes: **Range, attack speed, damage, weight** (high weight slows down movement)

&nbsp;

---

#### Gameplay

##### Waves:

- After an increasing number of waves, there is a **boss fight**, then shop
- **Wave intensity increases** (similar to COD Zombies): more enemies / tougher enemies / more mini-bosses
- Before the shop & after a boss fight, the player gets a **new weapon** (choose 1 of 3)
- Each wave lasts **30 seconds**, then 5 sec break
- HUD shows the current wave

##### Modes:

- **Standard mode:** approx. **15 minutes**, *after that, continue or end game*
- ***Endless mode:*** *infinite waves with increasing difficulty*

&nbsp;

---

#### Controls and Gameplay

##### Controls:

- **Auto-aim & auto-shooting**

##### UI / UX:

- Clear HUD with **health, XP, weapon slots, current wave**
- ***Run history*** *on the home screen (stats)*

##### Difficulty Scaling:

- Enemies scale with playtime
- Before the game: **map selection → difficulty** (Easy, Advanced, Hard)
- Higher difficulty = more gold

##### Death / Revive:

- **Singleplayer:** If the player dies, the game is **over**
- **Multiplayer:** If a player dies, they are **revived at the end of the wave**

&nbsp;

---

#### Multiplayer

- Multiplayer is possible (possibly local via hotspot)
- **Up to 4 players**
- If a player leaves before endless mode → waves adapt, player receives no gold
- **More players = more/tougher enemies**
- Players outside of the screen → **shown as triangle at the edge** (no zoom-out)

&nbsp;

---

#### Maps

- Maps are **not generated live**
- Map is **chosen at the beginning** & remains until the end
- Maps differ by **theme, obstacles & difficulty**

### <a id="desired-goals-and-results"></a>1.ii Desired Goals and Results 

### Character

Stats will likely be changed throughout the development process, because of balancing.


#### General information 

* The Character is selected before the game and you cannot switch to other owned characters 
* At first there is only one playable character, more are unlocked by buying them with gold 
* Gold is obtainable through finishing a game/after killing every third boss 
* Permanent stat upgrades can be bought in the character-menu  
* Temporary stat upgrades can be bought in game with collected XP 
* The first special ability is unlocked when the character is unlocked
* The second special ability is unlocked when beating the third boss on the second map
* Characters spawn at the beginning of the game and after every shop in the middle of the map 
* Characters will die when their health points drop to 0 
* In singleplayer when the character dies, the game will end 
* In multiplayer when the character dies, they will respawn in the next wave, unless every character dies, because then the game will end 


#### Melee: 
##### Base Stats: 
* Health Points: 10 
* Damage Up: 3 
* Attackspeed: 3 
* Movementspeed: 3 
 
##### Special Ability: 
1. Heals themselves (10% Health Points each sec for 10 secs) 
2. Boosts Damage and Attackspeed 50% (10 secs)  


#### Ranger: 
##### Base Stats: 
* Health Points: 5 
* Damage Up: 3 
* Attackspeed: 6 
* Movementspeed: 6 
 
##### Special Ability: 
1. Boosts Attackspeed 100% (10 secs) 
2. Shoots an arrow in the direction of the highest health enemy (Damage based on 300% of Damage Up) 

 
#### Mage: 
##### Base Stats: 
* Health Points: 4 
* Damage Up: 4 
* Attackspeed: 4 
* Movementspeed: 4 

##### Special Ability: 
1. Fires a lightning bolt on every enemy in a Range of 10 Character-widths (Damage based on 100% of Damage Up) 
2. Fires a Fireball on the highest health enemy, which explodes on impact (Damage based on 200% of Damage Up, Explosionradius 3 Character-widths) 


#### Healer: 
##### Base Stats: 
* Health Points: 8 
* Damage Up: 1 
* Attackspeed: 3 
* Movementspeed: 7 
 
##### Special Ability: 
1. Heals all allies (Healing based on 100% of Health Poins, Range 5 Character-widths) 
2. Boosts Damage Up of all allies 50% (10 secs) 

 
#### Assassine: 
##### Base Stats: 
* Health Points: 6 
* Damage Up: 7 
* Attackspeed: 1 
* Moventspeed: 8  

##### Special Ability: 
1. Boosts Movementspeed 20% and Damage Up 100% (10 secs) 
2. Evades all Damage (5 secs) 





### <a id="multiplayer-overview"></a>1.iii Multiplayer

#### Lobby System  

- In the main menu, players can choose between "Singleplayer" and "Multiplayer"
- Selecting Multiplayer gives two options: "Join Game" and "New Session"
  - **"Join Game":** A text field appears where players can enter a session ID. Clicking "Join" connects them to that lobby
  - **"New Session":** A new session is created and the session ID is displayed permanently on the screen
- Once 2 to 4 players have joined the game can be started with "Play"
- Players in the lobby can change their name. Only ASCII letters and numbers are accepted. The maximum length is 10 characters 

#### Round System  

- Once a round starts, players fight together against mobs

##### Death / Quitting

- If one or more players die, they are revived at the end of the wave (as long as at least one player survives)
- If all players die, the game ends, and they return to the lobby menu
- A death player is visually indicated (with something like a tombstone) so teammates can recognize it
- If one or more players leave the game, it continues as long as at least one player remains. If all players leave, the lobby is closed
- Leaving a game returns the player to the main menu
  - The difficulty adjusts accordingly for the remaining players

##### Rewards (Gold, XP)

- Each player has their own independent inventory and earned XP
- Each player gains the same amount of XP per kill of a standard mob
- In boss fights (before visiting a shop) all players receive the same amount of XP and gold
- Players cannot trade items or currencies (Gold, XP) with each other
- All players who reach Endless Mode receive their earned gold as a reward
- Players who leave before reaching Endless Mode receive no gold as a reward

##### UI/UX

- If a player is off screen, a small player icon appears at the edge of the screen
- If a player is on screen, they are fully displayed
  - Their name and health are shown above them
- All current players are permanently listed at the edge of the screen, making it clear when a player quits

#### Shop System

- The shop (weapons and upgrades) is independent for each player
  - Each player receives a unique selection of weapons and upgrades

#### Backend

These are initial assumptions and may change depending on the software stack, such as the game engine

- A central server hosts the multiplayer game
- When starting a lobby or joining an existing one, the players device connects as a client to the server
- The server hosts the game, streaming enemy and player positions and other necessary data
- The client renders the game based on this data and sends its own updates, such as position changes and player actions back to the server
- Latency should be kept low and stable
- In case of connection issues, a timeout will automatically send the player back to the main menu
  - A corresponding info screen will be displayed
  - Rejoining during a round is not possible

### <a id="projectscope-and-exclusions"></a>1.iv Project Scope and Exclusions  
### <a id="limitations-constraints-and-exceptions"></a>1.v Limitations, Constraints, and Exceptions  
### <a id="users-and-all-other-known-stakeholders"></a>1.vi Users and all other known Stakeholders   
### <a id="interfaces"></a>1.vii Interfaces  
Mainmenu

![Homescreen V2](https://github.com/user-attachments/assets/a66f05c1-fcf9-4ce7-80d3-16f8e9667e7a)

Settings

![settings](https://github.com/user-attachments/assets/1b2faa85-1e34-4bb6-ae5a-c982f1361a3e)


Charactermenu
Character which can be upgegraded

![Character_menu_unlock 1](https://github.com/user-attachments/assets/e3dad1df-1191-499c-a1f1-3d6592b090da)

Character which need to be unlocked

![Character_menu_upgrade 1](https://github.com/user-attachments/assets/5fdd233f-7300-4131-8b9c-63d68d268f03)

choose gamemode

![choose_team 1](https://github.com/user-attachments/assets/57f897dc-cc04-484f-b83d-3b410a771b2d)

select a map

![select_map 1](https://github.com/user-attachments/assets/a14d4f36-1e03-451e-a240-5a3cf0d73712)

select a character for game

![Character selection](https://github.com/user-attachments/assets/7f9274d0-7f07-454c-89a2-0f8430942369)

play with friends (via Lobby code) 

![play_with_friends 1](https://github.com/user-attachments/assets/3c302c19-19b5-40ba-889f-259a8cd256c2)

create lobby

![created_lobby 1](https://github.com/user-attachments/assets/3d5ca76a-d2ed-40b4-b24a-9eb9e112f699)

join lobby

![join_lobby 1](https://github.com/user-attachments/assets/f6bfbb52-01c6-4319-9239-50798332b47e)

in game 

![game 1](https://github.com/user-attachments/assets/82c3d453-bae8-4726-96b9-c94ff31a127f)

choose a new weapon

![new_weapon 1](https://github.com/user-attachments/assets/0c815827-bcce-4e5c-b9a1-9e06b4ad8439)

upgrade weapon/stat

![upgrade_ingame 1](https://github.com/user-attachments/assets/2ac25e46-bfd5-47c2-9ff9-7ed4d7f780eb)

one player dies 

![you_died 1](https://github.com/user-attachments/assets/55a98b5f-bf14-432f-9fb0-a181616ec7b3)

endscreen

![endscreen 1](https://github.com/user-attachments/assets/678e04e7-66da-4544-921a-722b02cf3f72)

one player already left

![endscreen_user_left 1](https://github.com/user-attachments/assets/6d6604f0-3d28-4ed4-a5b1-9842f3ac8211)

---

## <a id="projectsolutionapproach"></a>2. Project Solution Approach  
Definition of how the project delivers the option selected in the Business Case.

### 2.1 Techstack
The project will use a modern, modular tech stack optimized for simplicity and practicality for all team members:

Overview:
The game will offer both online and offline multiplayer modes.
In offline mode, one client acts as the host and provides a game instance to other players via IP:Port.
In online mode, a centralized server acts as the host, providing a headless (no UI) game instance for all clients to connect to.

Godot 4 (GDScript/C#) is the core game engine for both client and server.
A headless server instance runs the same codebase, handling authoritative game logic, entity synchronization, and player interactions using Godot’s built-in multiplayer API with ENet (UDP).
GDScript is Godot’s internal scripting language — beginner-friendly and easy to use thanks to its Python-like syntax, making it accessible for all team members.

A Node.js backend with Express serves as the matchmaking server.
It manages game room creation, matchmaking logic, player statistics, and dynamically assigns clients to available game servers.

A Kubernetes cluster will host all active game server instances, efficiently managing their lifecycle and connections while optimizing for performance and cost.

Git and GitHub will be used for version control and collaborative development, enabling streamlined code management, issue tracking, and team coordination.



---

## <a id="businesscase"></a>3. Business Case

The business case documents the justification for executing the project in relation to benefits and costs.

### <a id="managementsummary"></a>3.i Management Summary

Management summary of the project, including benefits and revenue (Return on Investment).

### <a id="reasons"></a>3.ii Reasons  
### <a id="options"></a>3.iii Options  

Options including the zero option (Do Nothing Option).

### <a id="expected-benefits-and-benefit-tolerance"></a>3.iv Expected Benefits and Benefit Tolerance  
### <a id="expected-negative-side-effects"></a>3.v Expected Negative Side Effects  
### <a id="timeline"></a>3.vi Timeline  
### <a id="costs"></a>3.vii Costs  
### <a id="investmentcalculation"></a>3.viii Investment Calculation  
### <a id="mainrisks"></a>3.x Main Risks  

Establishment of an initial risk register (see 12.v) according to the specifications of the risk management strategy (Chapter 8).

---

## <a id="projectmanagementteamstructure"></a>4. Project Management Team Structure  

Description of the hierarchy of the project management team, including the steering committee, project manager, all team managers, as well as all roles in project assurance and project support.

---

## <a id="roledescription"></a>5. Role Description

Role description for team members and resources.

---

## <a id="qualitymanagementstrategy"></a>6. Quality Management
### <a id="qualityRequirements"></a>6.i Quality Requirements  
# ISO 25010

## 1. Functionality
**Feature Completeness**: 
- game must fully implement all core mechanics (combat systems, shop system, player upgrades, wave progression)
- fully implement multiplayer features (lobby creation, matchmaking, enemy and XP synchronization).
- all maps and environments need to fit in correctly and support gameplay mechanics 
- Integrated bosses need mechanics with unique tactics and attacks to challenge players
- enemy behavior works correctly
- Fully integrate all intended character classes and special abilities to allow diverse playstyles
- progression systems (XP, leveling, unlocks) function properly

**Correctness**: 
- The XP and Gold systems should accurately calculate and reward players based on kills and boss fights
- Shop offers correct weapons
- Weapons and abilities deal intended damage and apply correct effects
- Enemy spawn rates and waves trigger as designed
- Player stats, upgrades, and class perks apply correctly
- Multiplayer sync ensures consistent game state across clients

**Appropriateness**: 
- Game mechanics align with the "Vampire Survivors" genre expectations
- The game should provide a fun and engaging experience with a clear difficulty progression
- Difficulty scales appropriately for singleplayer and multiplayer
- UI elements provide clear and accurate feedback (health, XP, shop options)
- Controls are intuitive and responsive

## 2. Compatibility
**Coexistence**: 
- The game should run smoothly on IOS and Android
- game should function well across different network environments and with various internet speeds (multiplayer)

**Interoperability**: 
- Multiplayer works across different devices and network conditions
- Supports various screen resolutions and aspect ratios without UI issues

## 3. Reliability
**Game Stability** 
- game should not crash/freeze or loose performance, even during high enemy density situations or high attack frequency
- no degradation after long playing sessions

**Availability** 
- game should maintain a stable connection (multiplayer) 
- game should stay function stably under various network conditions
- Matchmaking and lobbies work reliably without frequent disconnects
- Singleplayer mode functions without requiring an internet connection
- Game loads and runs consistently (across multiple sessions)

**Recoverability**
- In the case of an error, the game saves data and restores gameplay after 
- Players can rejoin a match if disconnected (if applicable)

## 4. Safety/Security
**Data Integrity**
- Player progress (XP, Gold, unlocked characters) must be stored securely and not be lost due to bugs or crashes
- Ensures consistent game state across sessions and multiplayer matches
- Secure handling of player data

**Cheat Protection** 
- Prevent exploits and data corruption (e.g., infinite XP or Gold farming, speed hacks, damage manipulation)
- provide validation of key actions (e.g., XP gain, item purchases)

## 5. Maintainability
**Modularity**
- Codebase structured with clear separation of concerns (e.g., movement, combat, UI, enemies, wave system, multiplayer)
- New content (eapons, enemies, and maps) should be easy to integrate
- Easy replacement or extension of game components without breaking anything

**reusability**
- Generic and scalable systems (e.g., weapon handling for both melee and ranged)
- Common functions and assets used across multiple game elements (e.g., physics, UI elements)
- Reusable fragments for enemy behaviors, player stats, and game mechanics

**modifiability**
- Game balance can be adjusted easily
- future changes can be added easily

**analyzability**
- Logging and debugging tools integrated for tracking errors and performance issues
- Clear error messages and stack traces for efficient troubleshooting

**Code Readability**
- Follow clean coding practices and Consistent naming conventions to support long-term development and bug fixing
- Well-commented code explaining complex logic and functions
- Clean code structure with clear separations (classes, functions, game logic, ...)

**Documentation**
- Setup and contribution guidelines for developers
- ensure efficient maintenance and future development

**Testability**
- The code should be structured to allow testing
- Unit tests for ( especially critical) functions (e.g., damage calculation, XP gain)

## 6. Performance 
**Scalability**
- game should scale well across different devices and configs (multiplayer) 

**Responsiveness**
- Gameplay mechanics (movement, attacks, wave spawns) must respond quickly and smoothly
- Gameplay should be smooth without noticeable latency 
- Player control should be precise
- Immediate feedback for actions (attacks, damage, UI interactions)
- Smooth animations and transitions without noticeable delay

**Time behavior** 
- Fast loading times (game startup, level transitions, shop interactions)
- No frame drops or slowdowns during intense battles

**consumption behavior** 
- Efficient network usage to reduce lag and bandwidth consumption in multiplayer

**capacity**
- Handles high enemy densities without performance loss
- Supports simultaneous player actions well
- all background processes are managed well

## 7. Interaction Capabilities/usability
**Comprehensibility**
- Clear UI design (health, XP, shop, abilities)
- Intuitive controls 
- Simple and understandable game mechanics (attack, movement, upgrades, shop)

**Learnability**
- Gameplay should be intuitive 
- Gradual difficulty curve 
- Tooltips and in-game explanations for weapons, upgrades, and abilities ???

**Satisfaction**
- Gameplay must be enjoyable and engaging (but not too easy)
- easy and fast lobby creation
- rewarding progression (XP, unlocks, upgrades)
- Visual and audio feedback for player actions (damage, level-ups, enemy hits)
- Variety in enemies, weapons, and strategies to keep gameplay fresh

**Efficiency**
- players don’t need to take unnecessary steps and can quickly engage with the game
- Ensure seamless interaction between systems 

**aesthetics**
- Well-designed UI with consistent fonts, colors, and icons
- Sound design and music enhancing immersion and gameplay feedback

## 8. Flexibility/Transferability
**Installability**
- Simple and fast installation process 
- No complex setup required

**Interchangeability**
- Modular design allowing future content updates or expansions without breaking the core game

---
# Quality-Scenarios 
## 1. Performant Enemy Waves
**Quality Attribute:** Performance (Scalability) <br>
**Environment:** High enemy count (endgame wave) 

- Source: Game system
- Trigger: The game generates a new wave with 100+ enemies
- Artifact: Wave spawning mechanism
- Reaction: The wave is spawned correctly without the frame rate dropping
- Response Measure: In 90% of cases, FPS remains even with the maximum number of enemies

## 2. Intuitive Shop Navigation
**Quality Attribute:** Usability (Comprehensibility & Efficiency) <br>
**Environment:** Player accesses the in-game shop <br>
**Source:** Player**

- Trigger: The player opens the shop and looks for a new weapon
- Artifact: Shop user interface
- Reaction: Weapons and prices are clearly displayed, and the purchase process can be completed within a maximum of two clicks
- Response Measure: 95% of players can complete a purchase within 5 seconds without guidance

## 3. Stable Multiplayer Connection
**Quality Attribute:** Reliability (Availability) <br>
**Environment:** Normal network load <br>
**Source:** Player

- Trigger: A player joins a multiplayer session
- Artifact: Connection to the multiplayer lobby
- Reaction: The connection is established within 3 seconds and remains stable throughout the session
- Response Measure: In 95% of cases, the connection is successful without disconnections or latency spikes over 100ms

---
# Quality-Tree

![QualityTree drawio](https://github.com/user-attachments/assets/a3d88942-a136-454f-8807-8d3f6c5df45a)






The quality management strategy defines the quality techniques and standards to be used and specifies the responsibilities regarding quality.


### <a id="qualitymanagementprocedures"></a>6.ii Quality Management Procedures  
#### <a id="qualityplanning"></a>6.ii.a Quality Planning
#### <a id="qualitycontrol"></a>6.ii.b Quality Control

Standards, templates, methods, measurement systems.

#### <a id="qualityassurance"></a>6.ii.c Quality Assurance

Responsibility of the steering committee, audits to verify compliance, and reviews by corporate or program management.

### <a id="tools-and-techniques"></a>6.iii Tools and Techniques  
### <a id="documentation"></a>6.iv Documentation  

For example, format and storage of the quality register (see 12.iv).

### <a id="reporting"></a>6.v Reporting

Which reports, for what purpose, at what intervals, for whom?

### <a id="scheduling-of-quality-management-activities"></a>6.vi Scheduling of Quality Management Activities  
### <a id="roles-and-responsibilities"></a>6.vii Roles and Responsibilities  

---

## <a id="configurationmanagementstrategy"></a>7. Configuration Management Strategy

The configuration management strategy defines how, when, and by whom the products will be controlled and protected.

### <a id="introduction"></a>7.i Introduction  
### <a id="configurationmanagementprocedures"></a>7.ii Procedures for Configuration Management  

Planning, identification, control, status monitoring, verification, audit.

### <a id="processes-for-managing-open-issues"></a>7.iii Processes for Managing Open Issues  

Recording, investigation, evaluation, proposing actions, selecting actions. Implementing changes.

### <a id="techniques-and-methods"></a>7.iv Techniques and Methods  
### <a id="documentation"></a>7.v Documentation

Definition of the contents of the issues register (see 12.i) and the configuration records (see 12.ii).

### <a id="reporting"></a>7.vi Reporting

Definition of the contents of the issues register (see 12.i) and product status report (see 12.iii).

### <a id="scheduling"></a>7.vii Scheduling

Scheduling of activities for configuration management and control of open issues as well as changes.

### <a id="roles-and-responsibilities"></a>7.viii Roles and Responsibilities  
### <a id="priorityratingscale"></a>7.ix Priority Rating Scale

Assessment scale for the severity to determine which management level can decide on open issues of varying urgency.

### <a id="severityratingscale"></a>7.x Severity Rating Scale  

---

## <a id="riskmanagementstrategy"></a>8. Risk Management Strategy

The risk management strategy describes the risk management techniques used and their application within project management.

### <a id="introduction"></a>8.i Introduction

Including purpose, objectives, scope, and responsibilities.

### <a id="riskmanagementprocedures"></a>8.ii Risk Management Procedures

Listing of procedures that include the following activities: identification, assessment, planning, implementation, and reporting.

### <a id="tools-and-techniques"></a>8.iii Tools and Techniques  
### <a id="documentation"></a>8.iv Documentation

Format und Zusammensetzung

### <a id="reporting"></a>8.v Reporting

Which reports, for what purpose, at what intervals, for whom?

### <a id="scheduling-of-risk-management-activities"></a>8.vi Scheduling of Risk Management Activities  
### <a id="roles-and-responsibilities"></a>8.vii Roles and Responsibilities  
### <a id="ratingscales-for-probability-and-impact"></a>8.viii Rating Scales for Probability and Impact  
### <a id="timeproximity"></a>8.ix Time Proximity

For example: upcoming, in phase two, within the project, after project completion.

### <a id="riskcategories"></a>8.x Risk Categories  
### <a id="risktreatmentcategories"></a>8.xi Risk Treatment Categories  
### <a id="earlywarningindicators"></a>8.xii Early Warning Indicators  
### <a id="risktolerances"></a>8.xiii Risk Tolerances

Thresholds that, when exceeded, trigger an escalation to the next higher management level.

### <a id="riskbudget-and-usage-guidelines"></a>8.xiv Risk Budget and Usage Guidelines  

---
# Channels of Communication  

## Discord  
The Discord server serves as the primary communication channel for smaller issues and quick exchanges.
- Team members can join different voice channels to resolve issues or discuss current topics.
- Chat rooms are available for discussions on specific topics, for fast and easy communication.

## In-Person Lectures  
- Weekly meetings provide updates on the current sprint and assign tasks to team members.  
- A central exchange point for planning the upcoming sprint and its tasks.  

## GitHub as Task Communication
- GitHub Issues serve as the main task documentation to structure, plan, and organize issues and sprints.  
- To be effective, issues should be clear and well-described.

## Meeting Time

- Wednesday
  - **08:00 – 11:30**: Seminar / Planning Session  
  - **11:30 – open end**: Further exchange & collaboration

---

# Weekly Meeting Structure: 

[Weekly Meeting Sample](https://github.com/IP-2025/waves-of-the-fallen/wiki/Sample-Weekly-Dev-Meeting-Sheet)
 
## 1. Sprint Overview & Status (5 min)  
- Review the current sprint's progress.  
- Identify any blocked tasks or dependencies.  

## 2. Team Member Updates (1 min per person)  
Each team member provides a brief update on:  
- **Current tasks** – What they are working on.  
- **Dependencies & blockers** – Any challenges or support needed.  
- **Upcoming tasks** – What’s next on their Tasks.  

## 3. Breakout Discussions (15 min)  
- Team members with shared dependencies or specific topics break out into smaller groups.  
- Focused discussions to resolve issues, and coordinate 

### <a id="information-requirements-of-all-involved-parties"></a>9.ix Information Requirements of All Involved Parties

Information from the project, information for the project, information sources, recipients of information, communication intervals, communication methods, and formats.

---

## <a id="projectplan"></a>10. Project Plan

A project plan describes how and when the goals of a project will be achieved. It lists essential products, activities, and resources.

### <a id="fpestimation"></a>10.i Functional Point Estimation


#### Basic FP Weights

| Functional Unit          | Simple | Medium | Complex |
|--------------------------|-----|---------|------|
| External Inputs (EI)     | 3   | 4       | 6    |
| External Outputs (EO)    | 4   | 5       | 7    |
| External Enquired (EQ)   | 3   | 4       | 6    |
| Internal Logic Files (ILF)| 7   | 10      | 15   |
| External Interface Files (EIF)| 5   | 7       | 10   |

#### External Inputs (EI)

Data that enters the system

| Feature | Category | Complexity | Points (estimated) |
|---------|----------|------------|--------------------|
| Player login | EI | Medium | 4 |
| Account Management (Password reset) | EI | Medium | 4 |
| Controls (Touch, Movement) | EI | Complex | 6 |
| Weapon/Item Selection | EI | Medium | 4 |
| In Game Character Shop | EI | Medium | 4 |
| Settings (Sound, Graphics, Language) | EI | Simple | 3 |
| **SUM** | | | **25**|

--- 

#### External Outputs (EO)

Data that the system sends out

| Feature | Category | Complexity | Points (estimated) |
|---------|----------|------------|--------------------|
| Matchmaking / Lobby Display | EO | Medium | 5 |
| Players Location | EO | Medium | 5 |
| Game UI (HP, EXP, Wave, Time) | EO | Medium | 5 |
| Push Notifications (e.g. Events) | EO | Simple | 4 |
| **SUM** | | | **19**|

--- 

#### External Enquired (EQ)

External systems or files the software interacts with

| Feature | Category | Complexity | Points (estimated) |
|---------|----------|------------|--------------------|
| Creating/Joining Multiplayer Lobby | EQ | Complex | 6 |
| Continue in endless mode | EQ | Medium | 4 |
| Game history | EQ | Complex | 6 |
| Character levels | EQ | Complex | 6 |
| **SUM** | | | **22**|


--- 

#### Internal Logic Files (ILF)

Internal data files or databases that are used by the system

| Feature | Category | Complexity | Points (estimated) |
|---------|----------|------------|--------------------|
| Weapon Control (Attack) | ILF | Complex | 15 |
| Wave Logic / Enemy Spawn | ILF | Complex | 15 |
| Character Management (Stats, Level, Upgrades) | ILF | Complex | 15 |
| Enemy Logic (HP, Behavior, Spawn Rate) | ILF | Complex | 15 |
| Map Management/Design | ILF | Medium | 10 |
| **SUM** | | | **70**|

--- 

#### External Interface Files (EIF)

External data files or databases that are used by the system

| Feature | Category | Complexity | Points (estimated) |
|---------|----------|------------|--------------------|
| Multiplayer Sync (Positions, Events) | EIF | Complex | 10 |
|**SUM** | | | **10**|

### Sum All FP
| Functional Unit          | Points |
|--------------------------|-----|
| External Inputs (EI)     | 25   |
| External Outputs (EO)    | 19   |
| External Enquired (EQ)   | 22   |
| Internal Logic Files (ILF)| 70   |
| External Interface Files (EIF)| 10   |
| **Result** | **146**   |

### Estimated Time 

good Industrial Standart 1FP = 5 hours 

$146 * 5·h = 730·h$

### Our State 

- new Tech Stack 
- less experience 
- new Environment

Estimation Rather 1 FP = 8 hours

$146 * 8·h = 1164·h$

$16h * person * sprint = 16 * 14 * 5 = 1120·h$   

A more precise estimation could be made based on tech stack (language, experience)  

--- 
### <a id="issueEstimation"></a>10.i Issue Estimation
# Waves of the Fallen – Issue/Sprint planning and estimation

Core Features are not representative and can change accourding to our time planning

## Sprint 1

**MVP Goal:**  
Mobile-capable Godot project with offline LAN multiplayer and basic gameplay functionality.

**Core Features:**
- Project setup in Godot 4 targeting Android and iOS (initial builds)
- Player movement with touch controls
- Camera system following the player
- LAN multiplayer via IP:Port using Godot ENet
- Position sync for multiple players
- Simple test map/arena
- Initial UI: Connection screen (enter IP), basic HUD (health, player ID)

**Estimated Time:**  
Approx. 100–200 total team hours

---

## Sprint 2

**MVP Goal:**  
Fully navigable UI including main menu and an initial online matchmaking system.

**Core Features:**
- Main menu: start game, options, connect, quit
- Lobby scene: player list, host/start button
- Node.js backend with basic API
- Client can query backend and join rooms online
- Manual server start (headless), still outside Kubernetes

**Estimated Time:**  
Approx. 150–250 total team hours

---

## Sprint 3

**MVP Goal:**  
First fully playable round with enemies, waves, and core combat mechanics.

**Core Features:**
- Wave-based enemy spawning
- Basic AI (move/attack player)
- Player and enemy health system
- Combat: melee or projectile system
- Win/lose condition detection
- End screen with summary
- UI: Health bars, wave counter, basic effects (hit, death)

**Estimated Time:**  
Approx. 200–300 total team hours

---

## Sprint 4

**MVP Goal:**  
Online game server instances are managed automatically with persistent player data.

**Core Features:**
- Kubernetes setup for game server lifecycle
- Matchmaking server starts/stops headless servers as needed
- Backend assigns players to open rooms dynamically
- Database for storing basic player stats (waves reached, kills)
- UI: Persistent display of stats or end-of-round summary

**Estimated Time:**  
Approx. 150–250 total team hours

---

## Sprint 5

**MVP Goal:**  
Final improvements, testing, bugfixes and balancing.

**Core Features:**
- Gameplay balancing (enemy health, wave speed, damage tuning)
- Fixing bugs and edge cases
- Quality-of-life UI improvements (e.g. connection status, error messages)
- Audio/visual polish (optional: simple sounds, animations, particles)
- Test builds on Android/iOS
- Code cleanup and performance tuning

**Estimated Time:**  
Approx. 100–200 total team hours

---

## Combined

**Total Estimated Time:**  
- Min. 800 hours = Approx. 34 Days
- Max. 1200 hours = Approx. 50 Days

### <a id="planningpreconditions"></a>10.ii Planning Preconditions

Conditions that must be met before the implementation of the plan can begin.

### <a id="externaldependencies"></a>10.iii External Dependencies
### <a id="planningassumptions"></a>10.iv Planning Assumptions
### <a id="involvedexperiences"></a>10.v Involved Experiences
### <a id="monitoring-and-control"></a>10.vi Monitoring and Control
### <a id="budgetplanning"></a>10.vii Budget Planning

Budget planning for time and cost, considering risks and changes.

### <a id="tolerance-for-scope-time-and-costs"></a>10.viii Tolerance for Scope, Time, and Costs
### <a id="product-description-including-quality-tolerances"></a>10.ix Product Description including Quality Tolerances
### <a id="scheduling"></a>10.x Scheduling

**Time planning with visualization:**
- Gantt chart or bar chart
- Product structure plan or product flow diagram
- Activity network plan
- Listing of requested or assigned (personnel) resources.

---

## <a id="projectcontroltools"></a>11. Project Control Tools

Description of the type and extent of control mechanisms needed between steering committees, project managers, and team managers.

---

## <a id="appendix"></a>12. Appendix

### <a id="openissuesregister"></a>12.i Open Issues Register

The Issue Register captures and maintains all formally addressed issues that need to be processed. The project manager should review this register regularly.

**Composition:**
- Issue ID.
- Type of issue (Change request, Specification deviation, Problem, Concerns, Requests).
- Date of entry when the issue was reported.
- Name of the person who reported the issue.
- Name of the person who authored the associated issue report.
- Description of the issue, including cause and impact.
- Priority (should be reassessed after impact analysis and adjusted if necessary).
- Urgency (which management level needs to decide on the issue?).

### <a id="configurationitemrecord"></a>12.ii Configuration Item Record

The Configuration Item Record provides datasets that describe the status, version, variants, and relationships of configuration items.
The set of information to be maintained is defined in the communication management strategy (see Chapter 9). The complete set of configuration item records is referred to as the Configuration Library.

**Composition:**
- Project identifier.
- Configuration item identifier.
- Current version.
- Title, name of the configuration item.
- Date of the last status change.
- Owner.
- Location (storage).
- Recipients and users of copies.
- Type (component, product, release).
- Attributes of the configuration item.
- Management phase of development and completion.
- Users.
- Status.
- Product condition.
- Variant.
- Creator (production or procurement).
- Date of assignment to the creator.
- Source (e.g., internal or external).
- Relationships to other products.
- Cross-references.

### <a id="productstatusaccount"></a>12.iii Product Status Account

The Product Status Account provides information on the status of products in a project or phase, or in relation to other parameters (e.g., technical phase, etc.).

**Composition:**
- Scope of the information (e.g., project, phase, technical phase, product type, supplier, etc.).
- Creation date of the product status account.
- The status of each product may include the following parameters:
   - Product name and ID.
   - Version.
   - Status and date of status change.
   - Product condition.
   - Owner.
   - Recipients and users of copies.
   - Storage or location.
   - Users.
   - Creator and date of appointment as creator.
   - Planned baseline date of product description.
   - Actual baseline date of product description.
   - Planned next baseline date.
   - List of associated configuration items.
   - List of associated open issues and risks.

### <a id="qualityregister"></a>12.iv Quality Register

The Quality Register documents all planned and executed quality management activities. This information is used for the phase-end and project-end reports.

**Composition:**
- Quality control number.
- Product identification number(s).
- Product title.
- Quality inspection method.
- Roles and responsibilities.
- Dates for quality activities and approvals (planned, expected, and actual dates).
- Results of quality activities.
- References to quality documentation.

### <a id="riskregister"></a>12.v Risk Register

The purpose of the Risk Register is to record and maintain all information regarding the risks of a project.

**Composition:**
- Risk number.
- Author.
- Date of identification.
- Risk category.
- Risk description.
- Probability of occurrence and impact.
- Timing of occurrence.
- Categories of risk mitigation.
- Risk treatment.
- Risk status.
- Risk owner.
- Risk handler.