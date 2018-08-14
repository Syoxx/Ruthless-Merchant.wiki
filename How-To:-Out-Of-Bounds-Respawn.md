Das Script setzt den Spieler an den zuletzt besuchten Außenposten zurück, wenn er in Kontakt mit einer Trigger Zone mit dem entsprechenden Tag kommmt. Zuerst Faded der Bildschirm auf das erstellte Bild, anschließend wird der Spieler auf den Respawnpunkt gesetzt und abschließend das Bild wieder ausgefaded

* Triggerzone erstellen. Diese soll dazu dienen, dass wenn der Spieler sie berührt er an den nächsten Respawn punkt teleportiert wird. Diese muss den tag "RespawnTrigger" haben und einen Collider, welcher als Trigger eingestellt werden muss

* ein schwarzes Image, mit Alpha = 0, auf einem Canvas, z.B. "AimpointCanvas", dies sollte bereits in der Szene sein.

* Das Script "Respawn Logic" an den Player zufügen

* TriggerTag, Outpost Trigger Tag , sowie die Zeit die das aus bzw. ein Faden dauern soll, setzen, falls diese noch leer sind, oder abgeändert wurden. Die Standartwerte sollten aber eigentlich stimmen

* Das Fade Image reinziehen. Als fallback wird eins beim starten gesucht, dieses muss aber den Tag "FadeImage" haben.