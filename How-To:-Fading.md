Für das ein- und ausfaden gibt es eine statische Klasse im Project.
Die Klasse heißt "Fading" und die aufzurufende Funktion "FadingWithCallback".

Nutzung:

* In der Klasse in der man die Funktion aufruft, braucht man eine Variable vom Typ "Image". Diese muss in Unity das Kindobjekt von einem Canvas sein
* Wenn das Image z.b. img heißt wird die Funktion aufgerufen per
`img.FadingWithCallback(alpha, fadeDuration, delegate
{ "something to do"});`