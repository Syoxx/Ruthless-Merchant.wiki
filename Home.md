# Trello:

[Trello invite Link](https://trello.com/invite/ruthlessmerchant/88e8ecce36e8e7249d60633a201e696c)


# Git-Conventions:

Seit einem Update bei GitHub benötigen Authentifizierungen bei einem Push das HTTPS/1.2 Protokoll. Falls es also Probleme beim pushen gibt, wird dies wahrscheinlich die Fehlerquelle sein. Um das zu lösen, sollte ein Visual Studio update dieses lösen, da dadurch Git und das zugehörige Git-Modul Git-Credential-Manager zu HTTPS/1.2 upgedated wird.

## Allgemein:
* Alle Branchnamen sowie Commit Beschreibungen müssen in Englisch sein
* Für jedes Feature/jeden Bugfix ein neuer Branch
* Name des Branches ist Art der Arbeit und zugehöriger Name des Tasks vom Scrumboard
z.B.: [Feature]PlayerClass
* Falls mehrere Entwickler an einem Feature arbeiten eigene Branches erstellen
* Commits müssen immer eine eindeutige Beschreibung beinhalten, was in diesem beinhaltet ist. Man soll nachvollziehen können, was geändert wurde, ohne in den Code schauen zu müssen

## Mergen in den Develop Branch:
* zuerst Develop Branch in den eigenen Branch mergen
* falls keine Fehler aufgetreten sind anschließend in Develop pushen
* nur bei abgeschlossener Arbeit

## Master Branch:
* In den Master Branch wird nur vom Lead gemerged außer anders angeordnet
* Immer funktionsfähig
* Release Version

## Develop:
* Sollte immer funktionsfähig sein
* Grundlage für nächsten Release Candidate