Das Unity-Projekt beeinhaltet viele verschieden Ordner. Jeder Ordner ist für ein bestimmtes Datei-Format reserviert oder für Dateien mit bestimmten Funktionen. Die hier beschrieben Ordner können noch weitere Unterordner für einzelne Features oder Feature-Gruppen besitzen. Zum Beispiel kann man im Sprites Ordner einen Unterordner für einen bestimmten Partikel-Effekt erstellen, falls dieser mehrere Sprites beinhaltet.
Überschriften sind die Überordner, die direkt im Assets-Ordner ansteuerbar sind und Listenpunkte stellen deren Unterordner dar.
## 2D-Assets
in diese Ordner kommen sämtliche 2-dimensionalen Assets wie png- oder jpeg-files. 2D-Assets sind nochmal in 2 unterordner geteilt.
* Sprites: 2D-Assets, die für UI oder Partikel-Effekte gedacht sind. Diese Assets haben meist einen transparenten Background.
* Textures: 2D-Assets, die als Textur für 3D-Modelle gedacht sind. Diese Assets sind fast nie transparent. Diese Ordner beinhaltet auch Normal- oder Occlusion-Maps.
## Animation
In diesen Ordner kommt alles, was Animations-Spezifisch ist.
* Animations: In diesen Ordner kommen die tatsächlichen Animations-Files, wie Idle, Walk oder Attack.
* Animators: In diesen Ordner kommen alle Animator-Controller-Files. Da meist jedes animierte Objekt einen einzelnen Animator-Controller besitzt kann man hier wahrscheinlich auf weitere Unterordner verzichten.
## External Assets
Sämtliche Assets, die nicht von einem aus unserem Team erstellt wurde wie zum Beispiele Dinge aus dem Asset-Store oder Assets, die im Internet heruntergeladen wurden.
## Materials
In diesen Ordner kommen die Materialien für die verschiedenen Assets.
* 2DMaterials: Hier befinden sich Materialien, die speziell für 2D-Assets wie Partikel-Effekte oder dem UI angelegt wurden.
* 3DMaterials: Hier befinden sich Materialien, die als Oberfläche für 3D-Assets dienen.
* Shaders: Sämtliche Shader-Scripts befinden sich in diesem Ordner
## Models
In diesen Ordner kommen sämtliche 3D-Dateien wie fbx. Bitte darauf achten, dass Unity dazu tendiert eigene Material-Ordner zu erstellen, welche später nicht mehr benötigt werden.
## Prefabs
In diesen Ordner kommen Prefabs, die von den Designern zum World-Building verwendet werden können.
## Scenes
Hier befinden sich sämtliche Szenen
## Scripts
In diesen Ordner kommen alle C# Scripts.
* TempScripts: In diesen Unterordner kommen alle Scripte, die nicht dafür gedacht sind in das finale Spiel implementiert zu werden. Dies beinhaltet Test-Skripte, Debugging-Skripte oder sonstiges. Keines der Skripte aus dem Scripts-Folder sollte sich von einem der Temp-Scripte abhängig machen.
## Sound
In diesen Ordner kommen alle Sound Dateien wie MP3 oder WAV
* Music: Hier befinden sich alle Sound-Dateien, die als Hintergrund-Musik dienen
* SFX: Hier befinden sich alle Sound-Dateien, die als Sound-Effekt dienen wie ein Schlag-Sound.
* (Ambient): Hier befinden sich alle Sound-Dateien, die als Hintergrund-Sounds dienen. Falls die Anzahl an Dateien in diesem Ordner gering ist kann man sich überlegen, die Dateien im Ambient-Ordner in einen anderen Ordner zu verschieben.