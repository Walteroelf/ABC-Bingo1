# Spec: Vernetzung wie im Mathe-Bingo

## Ziel
Mehrere Geräte (iPads, Tafel) verbinden sich im Buchstaben-Bingo genauso wie im Mathe-Bingo: kurzer Code aus 4 Buchstaben, Start-Fenster, Chip „Spiel ABCD · 2 Geräte“, die Tafel ist ein Gerät wie jedes andere.

## Für wen
Lehrkraft und Kinder im Unterricht. Kein Konto, keine Namen.

## Muss können
1. Code aus 4 Buchstaben (ohne I, O, L, Q, Z), einfach abzutippen und anzusagen.
2. Beim ersten Start ein Fenster: „Neues Spiel starten“, „Spiel beitreten“, „Nur dieses Gerät“.
3. Chip oben rechts „Spiel ABCD · N Geräte“. Tippen zeigt Code und QR-Code, „Anderen Code eingeben“, „Spiel verlassen“.
4. Neuer Code wird geprüft: ist er schon vergeben, wird ein anderer genommen. Beim Beitreten meldet die App „Diesen Code kenne ich nicht“, wenn es das Spiel nicht gibt.
5. Ein Spiel, in dem 12 Stunden nichts passiert ist, gilt als beendet. Sein Code wird wieder frei.
6. Geräte werden gezählt (alle 20 Sekunden eine Meldung, nur Zeitstempel).
7. Tafel = Gerät mit „Würfeln erlaubt“ aus. Es zeigt die bekannte Tafel-Ansicht. Kein eigener Tafel-Link, kein eigener Tafel-QR mehr.
8. Alte 10-stellige Codes, alte Links und alte `&tafel=1`-Links funktionieren weiter. Ein alter Tafel-Link schaltet „Würfeln erlaubt“ aus.
9. Technik bleibt: MQTT über HiveMQ/EMQX, Abstimmung bei gleichzeitigem Würfeln, Runden (gen), Topf.

## Darf nie passieren
- Zwei Spiele mit demselben Code vermischen sich.
- Ein Gerät ohne Code kann nicht mehr würfeln (Würfeln aus gilt nur mit Spiel).
- Namen, Freitext oder Gerätedaten gehen über die Verbindung.
- Alte Geräte mit altem Code verlieren ihr Spiel.
- Ein Buchstabe kommt doppelt (Abstimmung bleibt wie bisher).

## Fertig, wenn
- Tests (tests/run.sh) grün, mehr als 0, vorher rot gesehen.
- Zwei Browser-Fenster: Start, Beitreten per Code und per QR-Link, Zählung 2 Geräte, Würfeln wird auf beiden angezeigt.
- Tafel: Fenster 2 mit „Würfeln erlaubt“ aus zeigt Tafel-Ansicht; alter `&tafel=1`-Link ebenso.
- Falscher Code gibt Meldung, altes Spiel bleibt.
- Design nach DESIGN.md, README angepasst, kein Geheimnis im Code.
- Auf dem iPad von der Lehrkraft ausprobiert (nicht von mir prüfbar).

## Etappen
1. Code, Start-Fenster, Chip, Prüfung, Zählung, 12 h, Tests.
2. Tafel als Gerät mit „Würfeln erlaubt“ aus.
