Damit jeder Aussenposten einen Handelsposten haben kann, und damit entsprechende Schnellreiseziele auf der Karte freigeschaltet werden können:

1. Sicherstellen, dass "TradingPosts" (Assets/Prefabs/TradingPoint/TradingPosts.prefab) sich in der Szene befindet.
   - Dieses Prefab enthält 16 'TradePosts' (deaktiviert) und ihre jeweiligen 'Upgrader'.
   - Jeder Upgrader muss den richtigen OutpostIndex (1 - 16) haben und der jeweilige (deaktivierte) TradePost muss zugewiesen sein.

2. Bestätigen, dass der Spieler ein (deaktiviertes) "TempUpgradeDialogue" (Assets/Prefabs/TradingPoint/TradingPosts/TempUpgradeDialogue.prefab) besitzt.
   - "TempUpgradeDialogue" auf den Player ziehen.
   - Dem Player Script dieses "TempUpgradeDialogue" im Feld "OutpostUpgradeDialogue" zuweisen.
   - Checken ob "UIConfirm" und "UICancel" vom "TempUpgradeDialogue" jeweils OnClick die Methoden 'Player.BuyTradingPoint' und 'Player.CloseTradingPointDialog' aufrufen.

3. Dafür sorgen, dass "TeleportPoints" (Assets/Prefabs/Teleport/TeleportPoints.prefab) in der Szene ist.

4. Sicherstellen, dass der Spieler das aktuelle "Map_Canvas" (Assets/Prefabs/Map/Map_Canvas.prefab) besitzt.
   - "Map_Canvas" aufklappen und schauen, ob 16 MapButtons vorhanden sind.
   - Jedes Button hat einen TeleportManager script, welches als 'destination' einen der "TeleportPoints" von Schritt 3 braucht (z.B. benötigt dass Teleport Skript von 'MapButtonIm1' (bzw vom 'ButtonImage' dieses MapButtons) den TeleportPoint 'ImperialistPortMain').
