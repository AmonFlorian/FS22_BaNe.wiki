If something's strange in your neighbourhood...
...ruft nicht sofort nach Hilfe. Es werden keine Exorzisten oder Geisterjäger gebraucht... noch nicht.

Eins nach dem Andern:
# Die alte Log-Datei löschen
Erinnert ihr euch an den Ort des Mods-Ordners, wo ihr die Zip-Datei platziert habt?
Ein Tipp: Dokumente -> My Games -> FarmingSimulator2022

1. Dort befindet sich eine Datei namens **_log.txt_**
2. Löscht die Datei
3. Lasst euren Dateibrowser genau dort

# Das Spiel starten
Startet das Spiel wie gewöhnlich. Erstellt ein neues Spiel oder ladet einen vorhandenen Spielstand. Stellt sicher, dass BaNe aktiviert ist.
Drückt die ENTER-Taste um auf der Karte zu landen und wartet bis alles geladen zu sein scheint.
ALT + F4 drücken, um das Spiel zu schließen (force close) ohne auch nur irgendwas zu speichern.

# Die Log-Datei öffnen

1. Öffnet die **_log.txt_** (sollte ja einfach zu finden sein, weil sie direkt im noch offenen Dateibrowser sichtbar ist, richtig?)
2. Drückt STRG + F und sucht nach **_ooo BaNe debuggiing_**

Wenn ihr etwas gefunden habt, okay. Zumindest versucht BaNe was zu tun. Nichts gefunden? Dann weiter...

3. Drückt erneut STRG + F und sucht nach **_ERROR_** oder **_WARNING_**
4. Versucht die dort genannten Mods zu deaktivieren und startet das Spiel erneut. Vielleicht hilft das bereits.

# Immernoch nichts? Isoliert BaNe!
Sollte sich die verdammte Mod immernoch stur stellen, dann tut, was ihr tun müsst:
Erstellt einen neuen Spielstand und aktiviert NUR BaNe. Deaktiviert alles und nur BaNe aktivieren!
Wiederholt den Vorgang oben und seht erneut nach, ob Probleme auftauchen.

# Kontaktiert mich auf Discord
Das Menü geht immernoch nicht mit LSHIFT + O auf? Nun. Kontaktiert mich am besten.
Vielleicht auf Discord (schaut auch bei [Vertex Dezign](https://vertexdezign.net/)'s Community Discord vorbei). Dort hänge ich Ab und An ab, weil es wirklich nette und hilfsbereite Leute dort hat.
## Fügt mich auf Discord hinzu:
Name für die Freundesliste: **kwaam#7342**

# Addendum: Developer Console aktivieren
Wisst ihr immernoch wo der Mods-Ordner war?
Wieder der Tipp: Dokumente -> My Games -> FarmingSimulator2022

1. Dort existiert eine Datei mit Namen **_game.xml_**
2. Rechtsklick auf diese und _Bearbeiten_ auswählen
3. Scrollt nach fast ganz unten bis ihr die Parameter zwischen <development> und </development> seht
4. Ändert <controls>false</controls> in <controls>**true**</controls> um
5. Speichert die Datei!

Die Konsole lässt sich mit der ^ - Taste (links neben der 1) öffnen, beim zweiten Druck aktivieren und mit drittem Druck schließen.