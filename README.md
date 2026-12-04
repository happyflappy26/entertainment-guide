# Entertainment Guide 0.2.0 – TV-Integrationstest

Alle acht Dateien im Repository-Hauptverzeichnis ersetzen. Bestehende .github/workflows und GitHub Secrets behalten. IndexedDB-Name und Backupformat unverändert. Die neue Startseitenrubrik wird für bestehende Einstellungen ergänzt.

Neu: bündige Dropdowns, waipu.tv als optionale Auswahl (kein bestätigter Waiputhek-Katalog), separate Highlights anderer Anbieter mit Beispieldaten, direkter EPG-DE-Abruf im Browser über TV > TV-Daten laden. Unter Einstellungen > Daten und Backup steht zusätzlich TV-Datei importieren zur Verfügung (XML oder gzip). Originalfeed: https://kaimandura.github.io/epg-de/DE-MASTER.xml.gz. Es wird kein eigener öffentlicher Datenfeed veröffentlicht. Daten werden lokal in IndexedDB abgelegt. Streaming und Sport bleiben ausdrücklich Beispieldaten. Kein API-Key im Browser.

Die 13 Standard-TV-Sender sind anhand des bisherigen Tests zugeordnet; zusätzliche Sender-IDs sind nicht live verifiziert. TV-Bildverweise werden in dieser Version nicht geladen. EPG-Abruf aus dem Browser hängt von CORS und Netzwerk ab. Kein automatischer Abruf oder öffentliches Datenhosting. Kein vollständiger Browser- oder Live-Abruf-Test durchgeführt; JavaScript-Syntax geprüft. Bei alten PWA-Dateien Seite neu laden bzw. schließen und erneut öffnen. Keine Deinstallation nötig.
