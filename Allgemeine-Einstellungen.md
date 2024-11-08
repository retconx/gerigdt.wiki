### Wichtiger Hinweis vorab: ###
Für die Verwendung von GeriGDT auf mehreren Arbeitsplatz-PCs innerhalb eines Praxisnetzwerks ist das Verständnis der allgemeinen Funktionsweise hinsichtlich des GDT-Dateiaustauschs und der Archivierung der Assessmentdaten hilfreich.
<br />Das **GeriGDT-Programmverzeichnis** (der entpackte zip-/ tar.xz-Ordner) muss sich **lokal** auf jedem beteiligten Arbeitsplatz-PC befinden. Der **GDT-Austausch** mit dem Praxisverwaltungssystem (PVS) findet ebenfalls **lokal** statt. Hierfür können ein einzelnes Verzeichnis oder zwei für Im- und Export getrennte Verzeichnisse gewählt werden (funktionell macht dies keinen Unterschied). Das **Archivierungsverzeichnis**, in dem die geriatrischen Assessments für den Abruf bei der Folgedokumentation gespeichert werden, sollte sich hingegen auf einer **Netzwerkfreigabe auf dem Server** befinden, also einem von allen beteiligten Arbeitsplatz-PCs zugänglichen Verzeichnis. Die folgende Grafik zeigt die empfohlene Verzeichnisstruktur schematisch am Beispiel von zwei Arbeitsplatz-PCs:
![verzeichnisstrukturGeriGDT](https://github.com/retconx/gerigdt/assets/97043467/62b67cec-66bd-4c6b-b86e-2ecfaee338f8)


# Dokumentationsverwaltung<sup>1)</sup>
## Archivierungsverzeichnis
Verzeichnis, in dem die Assessments gespeichert werden und bei zukünftigen Dokumentationen für das Vor-Ausfüllen des Assessmentformulars zur Verfügung zu stehen. Bei Verwendung von GeriGDT auf mehreren PCs innerhalb eines Netzwerkes empfiehlt sich die Auswahl einer Netzwerkfreigabe, so dass von allen PCs auf die gespeicherten Assessmentdaten zugegriffen werden kann (siehe Abbildung oben).
<br />**Wichtiger Hinweis:** Das Archivierungsverzeichnis muss sich vom Programmverzeichnis unterscheiden und darf sich nicht innerhalb des Programmverzeichnisses befinden.

## Vorherige Dokumentation laden
Bei gesetztem Häkchen sucht GeriGDT nach dem Programmstart im oben angegebenen Archivierungsverzeichnis, ob frühere Assessments zum Vor-Ausfüllen des Assessmentformulars zur Verfügung stehen.

# PDF-Erstellung<sup>1)</sup>
## PDF erstellen und per GDT übertragen
Bei gesetztem Häkchen erstellt GeriGDT ein A4-seitiges PDF-Dokument des Assessments und übergibt dieses per GDT mit dem Namen „Geriatrisches Basisassessment“ (GDT-Feldkennung 6204) an das Praxisverwaltungssystem (PVS). 

## Größe/Gewicht zur BMI-Berechnung übernehmen
Falls vom PVS bei der Untersuchungsanforderung Körpergröße und -gewicht übermittelt werden (GDT-Feldkennungen 3622 und 3623), werden diese bei gesetztem Häkchen zur Berechnung des Body-Mass-Index (BMI) verwendet und auf das PDF-Dokument übernommen.

## Benutzername/Einrichtungsname übernehmen
Bei jeweils gesetztem Häkchen werden der in der BenutzerInnenverwaltung angegebene Einrichtungsname und/oder der Name der durchführenden Person auf das PDF-Dokument übernommen.

## PDF-Bezeichnung in Karteikarte
In diesem Textfeld kann die Bezeichnung, unter der das von GeriGDT erstellte PDF-Dokument in der Karteikarte gespeichert wird, festgelegt werden. Standardmäßig wird die Bezeichnung "Geriatrisches Basisassessment" verwendet.
><sup>1)</sup> Für die Nutzung dieser Funktion ist eine gültige LANR/Lizenzschlüsselkombination erforderlich, die im Einstellungsmenüpunkt "LANR/Lizenzschlüssel" eingetragen werden kann. Der Lizenzschlüssel kann per E-Mail unter [info@gdttools.de](mailto:info@gdttools.de?subject=Lizenzschl%C3%BCssel%20f%C3%BCr%20GeriGDT) angefordert werden. Bitte geben Sie in dieser E-Mail Ihre lebenslange Arztnummer (LANR) an, gerne auch Ihre Praxisadresse und das verwendete Praxisverwaltungssystem.

# Updates

## Updater-Pfad
Hier kann der Pfad zur Programmdatei/zum App-Bundle des GDT-Tools Updaters eingetragen werden: gdttoolsupdater.exe (Windows), GdtToolsUpdater.app (MacOS) bzw. gdttoolsupdater (Linux). Nähere Informationen hierzu finden Sie im [GDT-Tools Updater Wiki](https://github.com/retconx/gdttoolsupdater/wiki).

## Automatisch auf Update prüfen
Ist dieses Häkchen gesetzt, prüft GeriGDT bei jedem Programmstart, ob eine neuere Version auf GitHub zur Verfügung steht und weist gegebenenfalls darauf hin.

# Trenderstellung
Wird neben GeriGDT das GDT-Tool [ScoreGDT](https://github.com/retconx/scoregdt/wiki) genutzt, können die letzten drei Dokumentationen des geriatrischen Basisassessments (Barthel-Index und Timed "Up an Go"-Test) als Trend dargestellt und an das PVS übertragen werden. Dazu kann hier das Verzeichnis angegeben werden, in dem GeriGDT die Daten für die Trenderstellung speichert, um von ScoreGDT abgerufen werden zu können. Das Verzeichnis muss also mit dem in ScoreGDT angegebenen Trendverzeichnis identisch sein.

# Beispiel
![einstellungenAllgemein](https://github.com/user-attachments/assets/74146a99-c330-406c-9db3-aded7ee14b67)





