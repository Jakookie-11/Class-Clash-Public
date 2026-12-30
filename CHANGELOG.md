# Version 0.7.1.0

## Neue Funktionen
- Neues öffentliches GitHub-Repository **[Class-Clash-Public](https://github.com/Jakookie-11/Class-Clash-Public)** für die Bereitstellung von Releases und Update-Informationen.
- Automatisierte Veröffentlichung neuer Releases im öffentlichen Repository.
- Automatische Erstellung und Bereitstellung einer ZIP-Datei mit der aktuellen Spielversion.
- Einführung einer zentralen `latest.json`, die Informationen zur aktuellen Version, Mindestversion, Download-Adresse und zum Changelog enthält.
- Versionsspezifische Changelogs im JSON-Format unter `changelogs/`.

## Verbesserungen
- Das öffentliche Markdown-Changelog wird bei jedem Release automatisch mit dem privaten Repository synchronisiert.
- Die Mindestversion wird zentral über `min-version.txt` verwaltet.
- Automatische Überprüfung der Versionsnummern und Changelog-Daten während des Release-Prozesses.
- Die Versionsinformationen der Windows-EXE werden beim Build automatisch aktualisiert.

## Hinweise
- Die technische Grundlage für ein automatisches Update-System ist nun vorhanden.
- Class Clash liest und verarbeitet die bereitgestellten Update-Informationen derzeit noch nicht. Die Integration innerhalb des Spiels folgt in einer späteren Version.