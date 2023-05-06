## GDT-Feldkennungen
Zur Übermittlung des Assessments an das Praxisverwaltungssystem verwendet GeriGDT die folgenden spezifischen GDT-Feldkennungen (GDT-Version 2.1):
* 8402: ALLG00 (gerätespezifisches Kennfeld)
* 8410: Testident des jeweiligen Einzeltests
* 8411: Bezeichnung des jeweiligen Einzeltests
* 8420: Ergebnis des jeweiligen Einzeltests
* 8421: Einheit des jeweiligen Einzeltests (z. B. " von 10 Punkten")
* 6220: Ergebnis Barthel-Index (Befund)
* 6221: Ergebnis Timed "Up and Go"(Fremdbefund)
* 6221: Ergebnis Kognitive Funktion (Fremdbefund)
* 6221: Ergebnis Pflegegrad (Fremdbefund)

## Benutzerspezifische Einstellungen - config.ini
Damit benutzerspezifischen Einstellungen wie beispielsweise die GDT-Schnittstellenkonfiguration durch ein GeriGDT-Update nicht verloren gehen, werden diese in der Datei config.ini außerhalb des Programmordners bzw. des .app-Bundles gesichert:
* %localappdata%\gerigdt\config.ini (Windows)
* /Users/&#x003c;Username&#x003e;/.config/gerigdt/config.ini (MacOS)

## Deinstallation von GeriGDT
Da kein Installationsprozess erfolgt, kann GeriGDT sehr einfach durch
* Löschen des Programmordners (Windows) bzw. des .app-Bundels (MacOS),
* Löschen des im Einstellungsmenüpunkt "Allgemeine Einstellungen" festgelegten Archivierungsverzeichnisses sowie
* Löschen der Datei "config.ini" vollständig entfernt werden. Diese befindet sich im Verzeichnis:
  * %localappdata%\gerigdt (Windows)
  * /Users/&#x003c;Username&#x003e;/.config/gerigdt (MacOS)

Die Datei config.ini enthält die benutzerspezifischen Einstellungen. 