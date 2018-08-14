Für das ein- und ausfaden gibt es eine statische Klasse im Project.
Die Klasse heißt "Fading" und die aufzurufende Funktion "FadingWithCallback".

Nutzung:

* In der Klasse in der man die Funktion aufruft, braucht man eine Variable vom Typ "Image". Diese muss in Unity das Kindobjekt von einem Canvas sein
* Wenn das Image z.b. img heißt wird die Funktion aufgerufen per
`img.FadingWithCallback(alpha, fadeDuration, delegate{ "something to do"});`
* alpha ist der gewünschte alpha wert, 1 für deckend, 0 für transparent
* fadeTime ist die Zeit wie lange das Faden dauern soll
* in delegate kommt in die {} was ausgeführt werden soll, wenn das faden beendet wurde
* als Bild wird immer das genommen, mit welchem man die Funktion aufruft
* Wenn man z.b. will, dass der ein Bild eingefaded wird, der Spieler anschließend teleportiert wird und danach das Bild wieder ausgefaded wird sollte der Code wie folgt aussehen:
`img.FadingWithCallback(alpha, fadeDuration, delegate
{ transform.position = desiredPosition;
img.FadingWithCallback(alpha, fadeDuration, delegate
{ Debug.Log("Done fading");
});
});`