**Wichtiger Hinweis:**
* GeriGDT läuft innerhalb seines Programmverzeichnisses, führt also nicht zu Veränderungen im Betriebssystem (kein Installationsprozess nötig). Dennoch wird keine Haftung für technische oder finanzielle Schäden übernommen, die durch möglicherweise unsachgemäße Nutzung entstehen sollten.

# 1. Release-Download:
## Windows
https://github.com/retconx/gerigdt/releases/download/v3.13.4/GeriGDT.zip

**Hinweis: Ab Version 3.10.1** müssen sich im Programmverzeichnis nur noch die Datei "gerigdt.exe" sowie das Verzeichnis "_internal" befinden. Alle anderen Dateien und Verzeichnisse können entfernt werden.
## MacOS
https://github.com/retconx/gerigdt/releases/download/v3.13.4/GeriGDT.app.zip
## Linux
[https://github.com/retconx/gerigdt/releases/download/v3.13.4/GeriGDT_ARM64.tar.gz](https://github.com/retconx/gerigdt/releases/download/v3.13.4/GeriGDT_ARM64.tar.gz)

https://github.com/retconx/gerigdt/releases/download/v3.13.4/GeriGDT_x86_64.tar.gz

# 2. zip-Dateien entpacken
## Windows
zip-Datei in einen beliebigen Ordner entpacken. Aus diesem Ordner heraus kann GeriGDT als ausführbare Datei "gerigdt.exe" gestartet werden.
<br/>**Ein Installationsprozess ist nicht erforderlich.**

## MacOS
app.zip-Datei zum Entpacken doppelt anklicken. Das .app-Bundle kann in einen beliebigen Ordner kopiert werden, z. B. "Programme".
<br />**Ein Installationsprozess ist nicht erforderlich.**

## Linux
1. Gegebenenfalls Abfrage der Prozessorarchitektur (ARM64 oder x86_64) z. B. mit dem Terminalbefehl "lscpu | grep -ie archit" 
2. Je nach Prozessorarchitektur GeriGDT_ARM64.tar.gz bzw. GeriGDT_x86_64.tar.gz herunterladen und in einem beliebigen Verzeichnis entpacken.
3. Der entpackte Ordner enthält die ausführbare Datei gerigdt.
<br/>**Ein Installationsprozess ist nicht erforderlich.**

# 3. Grundeinstellungen
Nach dem erstmaligen Start von GeriGDT besteht die Möglichkeit, sämtliche Grundeinstellungen vorzunehmen. Siehe hierzu die folgenden Wiki-Punkte.
Alternativ können z. B. bei Verwendung von GeriGDT an mehreren Arbeitsplätzen die Grundeinstellungen aus einer bereits bestehenden Konfiguration importiert werden (siehe [Einstellungen importieren und exportieren](https://github.com/retconx/gerigdt/wiki/Einstellungen-importieren--und-exportieren)).