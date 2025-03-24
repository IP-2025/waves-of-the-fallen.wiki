
**Gemeinsam überarbeitet**  
**SS-25**  
**CHFT Stuttgart**  

## **Allgemeines**
- **Gold** = übergreifende Währung für Charakter Upgrades
- **XP** = Währung innerhalb eines Spiels

Das Spiel besteht aus mehreren Wellen, die mit fortlaufendem Spielfortschritt schwerer werden. Alle 3 Wellen gelangt der Spieler in den Shop.

**Gelb = Optionale Features** (abhängig von der verfügbaren Zeit)

---

## **Gegner**
### **Bewegung / Verhalten:**
- Laufen direkt auf den Spieler zu, ohne komplexes Pathfinding.
- In höheren Wellen steigt der Schwierigkeitsgrad → Gegner haben mehr Leben, sind schneller etc.
- Verschiedenes Movement je Gegnertyp.

### **Angriffstypen:**
- Primär Nahkampf (Schlagen, Beißen, Rammen etc.)
- Später auch Fernkampf (Pfeile, Magie, Projektile)
- Spezialgegner/Bosse mit besonderen Attacken:
  - Explosionsangriffen / Area Damage
  - Spawnen von zusätzlichen Gegnern um sich herum
  - Sprungangriffe nach vorne
  - Erhöhte Angriffsgeschwindigkeit etc.
- Spezialgegner/Bosse haben ein einzigartiges Design zur klaren Unterscheidung.
- Verschiedene Ranges (z. B. Gegner, die am Rand stehen und eine "Base" um sich haben).

### **Eigenschaften:**
- Unterschiedliche Lebenspunkte, Schadenswerte, Angriffsgeschwindigkeiten, Bewegungsgeschwindigkeiten und Special Attacks
- Spezialgegner/Bosse mit besonderen Fähigkeiten wie Schild oder Heilung anderer Gegner
- **Spawnrate variiert je nach aktueller Gegneranzahl:**
  - Wenige Gegner → erhöhte Spawnrate
  - Viele Gegner → reduzierte Spawnrate

### **Belohnungen:**
- Spieler erhält **XP pro Kill**, schwerere Gegner geben mehr XP
- Seltene Spezial-Items können bei schwierigen Gegnern droppen:
  - **Nuke**
  - **Doppelte Punkte**
  - **Temporäre Buffs (z. B. durch Tränke)**
- Spezialitems bleiben bis zum Ende der Welle liegen

---

## **Player**
### **Inventar:**
- Während der Wellen stehen stets alle Waffenslots zur Verfügung

### **Level:**
- Spieler startet immer bei Welle 1.
- Kein übergreifendes Leveln zwischen Spielen (außer Gold für Charakter-Upgrades)

### **Basiswerte:**
- **Leben**: Startwert von 100 HP, kann durch Stats erhöht werden
- **Geschwindigkeit und andere Stats** können durch XP im Shop oder Gold im Charakter-Hauptmenü verbessert werden
- **Stats und Upgrades sind für jeden Charakter individuell**

### **Spezialfähigkeiten:**
- Einige Charaktere besitzen Spezialfähigkeiten (z. B. Heilung, Explosionen, Schutzschild)
- Spezialfähigkeit kann einmal pro **Runde** (zwischen Shop-Besuchen) eingesetzt werden
- Nach jedem Shop-Besuch wird sie erneut aufgeladen

---

## **Shop System**
### **Wie bekommt man neue Waffen?**
- Siehe **Kaufmöglichkeiten**

### **Wie verbessert man Stats und Waffen?**
- Siehe **Kaufmöglichkeiten**

### **Zugriff:**
- Nach einem erfolgreichen Bosskampf gelangt man automatisch in den Shop
- **Singleplayer:** Shop schließt nach **1 Minute** automatisch oder jederzeit durch Button
- **Waffenauswahl:** 10 Sek. Zeit, sonst zufällige Auswahl

### **Währung:**
- **Nur In-Game-Währung (XP/Gold), kein Echtgeld**
- XP durch Kills und spezielle Drops verdient
- **Multiplayer:** XP ist spielerindividuell und nicht übertragbar
- XP wird pro Kill verdient, Bosse geben nach jeder 3. Welle Gold

### **Kaufmöglichkeiten:**
- Stats und Waffen-Upgrades sind **limitiert**
- Alle Charaktere haben Zugriff auf dieselben Käufe, aber bestimmte Klassen erhalten **spezifische Vorteile** (z. B. Bogenschütze +5 Reichweite, +10 Schussgeschwindigkeit)
- Nach jedem Boss erscheinen **zwei Menüs mit je 3 Items**:
  1. **Neue Waffe auswählen** (eine muss gewählt werden)
  2. **Stats/Waffe verbessern** (null oder eine Auswahl, erneutes "Würfeln" möglich)
  - **Neue Waffen sind kostenlos, Upgrades kosten XP** (steigende Kosten pro Stufe)

---

## **Charaktere**
- Unterschiedliche Charaktere mit individuellen Stärken/Schwächen
- Manche haben mehr Leben, andere mehr Angriffskraft, schnellere Bewegung etc.
- **Charakter wird im Startmenü gewählt und bleibt bis zum Ende**
- Zu Beginn nur **ein Charakter verfügbar**, weitere mit **Gold** freischaltbar
- **Gold wird pro Spiel gesammelt**, Charakter-Upgrades nur nach Erreichen des Endlos-Modus verfügbar
- Charakter-Stats können mit Gold im Menü gelevelt werden

---

## **Items**
### **Waffen:**
- Nahkampf- und Fernkampfwaffen
- Attribute: **Reichweite, Angriffsgeschwindigkeit, Schaden, Gewicht** (hohes Gewicht verlangsamt Movement)

---

## **Spielablauf**
### **Wellen:**
- Nach einer steigenden Anzahl an Wellen gibt es einen **Bosskampf**, dann Shop
- **Wellen-Intensität nimmt zu** (ähnlich COD Zombies): Mehr Gegner / Schwerere Gegner / Mehr Mini-Bosse
- Vor dem Shop & nach einem Bosskampf erhält man eine **neue Waffe** (Auswahl aus 3 Waffen)
- Jede Welle dauert **30 Sekunden**, danach 5 Sek. Pause
- HUD zeigt die aktuelle Welle

### **Modi:**
- **Standardmodus:** ca. **15 Minuten**, danach kann man weiterspielen oder beenden
- **Endlosmodus:** unendlich viele Wellen mit steigendem Schwierigkeitsgrad

---

## **Steuerung und Gameplay**
### **Steuerung:**
- **Automatisches Zielen & Schießen**

### **UI / UX:**
- Übersichtliches HUD mit **Leben, XP, Waffenslots, aktuelle Welle**
- **Run History** auf dem Home-Screen (Stats)

### **Schwierigkeitsanpassung:**
- Gegner skalieren mit der Spielzeit
- Vor dem Spiel **Map-Auswahl → Schwierigkeitsgrad** (Easy, Advanced, Hard)
- Höherer Schwierigkeitsgrad = mehr Gold

### **Sterben / Wiederbeleben:**
- **Singleplayer:** Stirbt der Spieler, ist das Spiel **beendet**
- **Multiplayer:** Stirbt ein Spieler, wird er am **Ende der Welle wiederbelebt**

---

## **Multiplayer**
- Multiplayer ist möglich (ggf. lokal über Hotspot)
- **Bis zu 4 Spieler**
- Verlässt ein Spieler vor dem Endlosmodus → Wellen passen sich an, Spieler erhält kein Gold
- **Mehr Spieler = mehr/härtere Gegner**
- Spieler außerhalb des Bildes → **als Dreieck am Rand angezeigt** (kein Zoom-Out)

---

## **Maps**
- Maps werden **nicht live generiert**
- Map wird **zu Beginn** gewählt & bleibt bis zum Ende
- Maps unterscheiden sich durch **Thema, Hindernisse & Schwierigkeit**
