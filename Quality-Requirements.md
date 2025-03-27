## 

## ISO 25010

### 1. Functionality
**Feature Completeness**: 
- The game must fully implement all core mechanics (combat systems, shop system, player upgrades, wave progression).
- Fully implement multiplayer features (lobby creation, matchmaking, enemy and XP synchronization).
- Design all maps and environments to support gameplay mechanics 
- Integrate boss mechanics with unique tactics and attacks to challenge players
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

### 2. Compatibility
**Coexistence**: 
- The game should run the same on IOS and Android
- game should function well across different network environments and with various internet speeds (multiplayer)

**Interoperability**: 

### 3. Reliability
- **Game Stability**: The game should not crash, even during high enemy density situations.
- **Availability**: The game should maintain a stable connection (multiplayer) and stay function stably under various network conditions. 
- **Recoverability**: In the case of an error, the game save data and restore gameplay after 

### 4. Safety
- **Data Integrity**: Player progress (XP, Gold, unlocked characters) must be stored securely and not be lost due to bugs or crashes.
- **Cheat Protection**: Prevent exploits (e.g., infinite XP or Gold farming).

### 5. Maintainability
- **Modularity**: New weapons, enemies, and maps should be easy to integrate.
- The game should allow updates and patches without breaking existing mechanics.
- **Code Readability**: Follow clean coding practices to support long-term development and bug fixing.
- **Documentation**: ensure efficient maintenance and future development
- **Testability**: The code should be structured to allow testing

### 6. Performance 
- smooth gameplay without noticible latenzy 
- **Scalability**: game should scale well across different hardware configs (multiplayer) 
- **Responsiveness**: Gameplay mechanics (movement, attacks, wave spawns) must respond quickly and smoothly

### 7. Interaction Capabilities
- easy and fast lobby creation
- **Learnability**: Gameplay should be intuitive 
- **Satisfaction**: Gameplay must be enjoyable and engaging (but not too easy)
- **Efficiency**: players don’t need to take unnecessary steps and can quickly engage with the game
- Ensure seamless interaction between systems 

### 8. Flexibility 
### 9. Performance Efficiency
---
## Quality-Scenarios 
---
## Quality-Tree