# Wie werden Bugs reportet?

1. Wurde ein Bug gefunden, wird für diesen im Bug-Reports Trello im Bug-Pool eine neue Karte angelegt.

2. Anschließend wird eine Beschreibung geschrieben, die das aufgetretene Problem so detailliert wie möglich beschreibt. (Was passiert? Was hat man gemacht? Tritt es immer oder nur manchmal auf? etc.)

3. Wenn es Screenshots, Videos oder Ähnliches gibt, die zur Behebung hilfreich sein können, wird dies als Anhang angefügt.

4. Nun wird die Karte noch mit den entsprechenden Labeln zur Severity und Priority versehen. Severity Lv. 0-1 entspricht Low Priority, Severity Lv 2 entspricht Medium Priority und Severity Lv 3-4 entspricht High Priority. (Priority kann bei Bedarf von Producing angepasst werden.)


# Verschiedene Stadien der Bugs

Alle gefundenen Bugs landen zuerst im _Bug-Pool_.

Wurde der Bug von der zur Behebung zuständigen Person zur Kenntnis genommen, trägt diese sich auf der Karte ein und verschiebt sie nach _Acknowledged_.

Sobald die eingetragene Person beginnt den Bug zu beheben, wird die Karte von _Acknowledged_ in _In-Progress_ verschoben.

Ist der Bug behoben, wird die Karte von der Person, die den Bug bearbeitet hat, in _In-Review_ verschoben.

Jemand aus dem QA-Team wird sich nun zusätzlich für diese Karte eintragen und überprüfen, ob das Problem behoben wurde.

Ist der Bug beseitigt, wird die Karte in _Fixed_ verschoben. Besteht das Problem immer noch, wird ein entsprechender Kommentar verfasst und die Karte in _Feedback_ verschoben, um den Prozess erneut zu durchlaufen.

Wenn ein Bug erstmal nicht behoben werden muss, weil andere Aufgaben Vorrang haben, kann dieser vom Producing in _On-Hold_ verschoben werden.