Das Script setzt den Spieler an den nächstgelegenen Respawn Punkt, wenn er in Kontakt mit einer Trigger Zone mit dem entsprechenden Tag kommmt. Zuerst Faded der Bildschirm auf das erstellte Bild, anschließend wird der Spieler auf den Respawnpunkt gesetzt und abschließend das Bild wieder ausgefaded

* Triggerzone erstellen. Diese soll dazu dienen, dass wenn der Spieler sie berührt er an den nächsten Respawn punkt teleportiert wird. Diese muss den tag "RespawnTrigger" haben und einen Collider, welcher als Trigger eingestellt werden muss

* Respawn Punkte erstellen. Leere GameObjects mit dem tag "RespawnPoint". Können beliebig verteilt werden

* ein schwarzes Image, mit Alpha = 0, auf einem Canvas, z.B. "AimpointCanvas"

* Das Script "Respawn Logic" an den Player zufügen

* TriggerTag und RespawnPointTag, sowie die Zeit die das aus bzw. ein Faden dauern soll, setzen, falls diese noch leer sind

* bei Fade Image das vorhin erstelle Bild hinzufügen