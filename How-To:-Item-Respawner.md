Die Prefabs befinden sich im Ordner Prefabs/Items/ItemSpawner

1. Item Respawner irgendwo in die Szene setzen, die Position von ihm ist nicht wichtig

2. Das Prefab des zu spawnenden Items muss in das Feld von "Item to Spawn" gesetzt werden
![](https://imgur.com/tOoOMxr)

3. Die maximale Anzahl der Items die gleichzeitig existieren sollen einstellen
![](https://imgur.com/QczduAp)

4. Die Respawnzeit einstellen (Alle x Sekunden wird gechecked ob ein/mehrere Item/s gespawned werden soll/en)
![](https://imgur.com/8HOGuXp)

5. Gewünschte Anzahl an Spawn Locations setzen. Hierbei ist die Position wichtig, da die Items auf die Position der Spawn Locations gesetzt werden. Eine Spawn Location kann maximal ein Item beinhalten.

6. Das Prefab des zu spawnenden Items in das dazugehörige Feld im Script bei den Spawn Locations setzen
![](https://imgur.com/enLL6QA)

7. Im Item Respawner die genaue Anzahl der Spawn Locations einstellen. Anschließend die entsprechenden Spawn Locations GameObjects in die entstandene Liste eintragen
![](https://imgur.com/fr6wXyi)