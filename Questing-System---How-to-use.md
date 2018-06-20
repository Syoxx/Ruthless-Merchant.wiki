Wie man neue Quests erstellt?
   1. Erstelle leeres GameObjekt und hänge das Quest-Skript an
   2. Es muss eine ID, QuestNamen, Beschreibung, und Belohnung definiert werden
   3. Um dem Quest nun ein Ziel bzw. mehrere Ziele zuzuweisen, muss das entsprechende Goal-Skript (KillGoal oder 
      CollectableGoal) ebenfalls angehängt und definiert werden (für jedes Ziel wird ein Skript angehängt). Diese werden bei 
      Instanziierung an das Quest-Skript übergeben (Das Quest-Skript überprüft laufend ob alle Ziele erfüllt wurden und 
      setzt dann den Boolean Completed auf true)[Die Ziele werden im Quest-Skript in einer List gesammelt und überprüft]
   4.Jedem Goal **muss** eine Beschreibung, benötigte Menge, und die entsprechenden Waypoints zugewiesen werden (Zusätzlich 
     dazu kann für ein Kill-Goal die gesuchte EnemyID und für ein Collection-Goal die gesuchte CollectableID übergeben 
     werden)
