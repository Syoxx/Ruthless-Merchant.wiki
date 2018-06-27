Der Schmied erlaubt es dem Spieler, freigeschaltete Rezepte umzusetzen indem man Materialien dafür opfert.

![](https://user-images.githubusercontent.com/23120851/41961047-aa967c6a-79f1-11e8-91b3-4c02283e0440.png)

Um ein Objekt zu einem Schmied werden zu lassen gibt man ihm das "Smith" scipt. Dieses Script erbt von dem Civillian Script (somit auch von NPC).

Der Schmied an sich ist Funktionslos, ohne Rezepte. Dazu legt man ein "recipes" Script auf dem Spieler oder einem einzelnen Objekt an. Der Schmied findet die Rezepte beim Start.

![](https://user-images.githubusercontent.com/23120851/41961195-18c8ba2c-79f2-11e8-9f6c-75c760c5e65b.png)

Hier gibt es nun einige Optionen.
Recipes ist eine Liste an "Rezepten" und mit size kann man einstellen, wie viele Rezepte es geben soll. Man legt hier praktisch jedes Rezept einzeln an (sorry für die Klick-Arbeit). In den einzelnen Elementen (die Rezepte) kann man nun bei Result das Item eingeben, welches der Spieler durch erfolgreiches Craften bekommt. Darunter befindet sich eine weitere Liste an "Materialien". In dieser legt man ein Material pro Material**TYP** an. in den Material-Elementen kann man nun einstellen, welches Item-Prefab man benötigt um das Rezept umzusetzen und mit Count wird eingestellt wie viele Stück man von diesem Item benötigt.
Ganz unten in einem Rezept gibt es noch den "Unlocked" Boolean. Wenn man hier einen Haken reinmacht wird das Item von Beginn an freigeschaltet sein. Das ist halt für Basic Shit wie simple Heidenwaffen wo man von anfang an Craften kann. Wenn man da keinen Haken reinmacht muss man das Rezept erst freischalten.