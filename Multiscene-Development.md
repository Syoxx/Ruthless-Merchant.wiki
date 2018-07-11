# Multiscene Development
### What?
Aufteilung des Inhaltes eines Unity Projektes in mehrere separate Szenen die dann gelichzeitig angezeigt werden können. Jede Szene stellt vergleichsweise zu Photoshop oder GIMP eine eigene "Schicht" dar (In diesem Fall sind sie jedoch logischerweise dreidimensional).
### Why?
* Bessere und saubere Strukturierung
* Zeitoptimierung beim Debuggen (bspw. muss der Art Content nicht jedes mal geladen werden wenn man im Editor etwas testen will)
### How?
* Die "Main" Szene ist für nicht anderes verantwortlich als die einzelnen Szenen zu managen. Das GameObject "SceneManager" mit dem Component "Main_SceneManager" lädt / löscht die Szenen. Das Script ist als Singleton von überall (auch von anderen Szenen) aus erreichbar.
* Kameras sehen alle Objekte mit den spezifizierten Layer Bezeichnungen. Somit muss eine Szene nicht notwendigerweise eine eigene Kamera beinhalten.
* Lichter scheinen auf alle Objekte mit den spezifizierten Layer Bezeichnungen. Somit muss eine Szene nicht notwendigerweise ein eigenes Licht beinhalten.
* Um an Objekte oder Variablen anderer Szenen zu gelangen müssen diese als statisch definiert werden. Wenn ein Objekt statisch definiert wird müssen dessen Variablen nicht notwendigerweise auch noch statisch sein, da diese anhand der Objektinstanz zugreifbar sind.

![MultiSceneDevelopment](https://user-images.githubusercontent.com/23099365/42566829-18e33d5e-8508-11e8-9d72-54a4069dd368.jpg)