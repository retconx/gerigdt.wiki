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

## Deinstallation von GeriGDT
Da kein Installationsprozess erfolgt, kann GeriGDT sehr einfach durch
* Löschen des Programmordners (Windows) bzw. des .app-Bundels (MacOS),
* Löschen des im Menüpunkt "Allgemeine Einstellungen" festgelegten Archivierungsverzeichnisses sowie
* Löschen der Datei "config.ini" entfernt werden. Diese befindet sich im Verzeichnis:
  * C:\Users\<Username>\AppData\Local\gerigdt (Windows)
  * /Users/<Username>/.config/gerigdt (MacOS)