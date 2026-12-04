# Entertainment Guide 0.6.0

Update: acht Dateien dieses App-Archivs in das bisherige öffentliche App-Repository `happyflappy26/entertainment-guide` laden. Die IndexedDB bleibt unverändert. Kein Browserdaten-Löschen nötig.

## Automatische Datenaktualisierung
- TV: direkter EPG-DE-Abruf beim Öffnen, sofern der letzte lokale Abruf mindestens sechs Stunden zurückliegt. Bei geöffneter App wird alle 15 Minuten geprüft; nach Rückkehr in die App ebenfalls (gedrosselt). Fehler behalten lokale Daten.
- Streaming und RTL+: getrennte verschlüsselte Dateien in einem **privaten** Repository. Die PWA liest diese über die GitHub Contents API und entschlüsselt sie lokal. Keine API-Schlüssel im App-Code. Manueller Import bleibt verfügbar.
- Privates Repository `happyflappy26/entertainment-guide-data` mit README initialisieren; die beiden neuen Workflow-Dateien unter `.github/workflows/` ablegen. Keine App-Dateien oder Pages-Einrichtung in diesem Repository erforderlich.
- Dort die beiden bestehenden Secrets `STREAMING_API_KEY` und `STREAMING_IMPORT_PASSWORD` erneut anlegen (gleiche Werte). Alte öffentliche Importworkflows nicht mehr ausführen.
- Beide neuen Workflows manuell starten, prüfen, dass im privaten Repository `streaming-encrypted.json` und `rtl-sport-encrypted.json` erscheinen. Automatische Zeitpläne: Streaming täglich 04:23 UTC, RTL+ alle sechs Stunden um Minute 37 UTC. GitHub kann Zeitpläne verzögert ausführen.
- GitHub fine-grained personal access token ausschließlich für das private Datenrepository erstellen, Repository permissions Contents: Read-only (Metadata read automatisch). Ablaufdatum setzen. Kein Classic-Token oder Schreibzugriff verwenden.
- In der PWA Einstellungen > Daten und Backup > Privates Datenrepository verbinden. Repositoryname, Token und vorhandene Importpassphrase eingeben, lokale Speicherung bestätigen. Token und Passphrase sind getrennt von persönlichen Daten in IndexedDB gespeichert und werden nicht in JSON-Backups übernommen. Sie sind lokal nicht zusätzlich verschlüsselt: Nur auf einem vertrauenswürdigen Gerät nutzen. Andere Skripte gleicher Origin könnten darauf zugreifen; keine untrusted Inhalte auf derselben GitHub-Pages-Origin hosten. Bei Verlust Token widerrufen. Nach Ablauf neuen Token hinterlegen. Verbindung trennen löscht die Zugangsdaten, nicht den letzten Datenstand.
- Der Button Jetzt aktualisieren lädt den neuesten privaten Snapshot; er startet keinen API-Workflow. Maximal 24 Streaming-API-Anfragen je Lauf, 744 in 31 Tagen planmäßig; manuelle Läufe zusätzlich. Reserveprüfung anhand der vom Anbieter gelieferten Quota-Header.

## Grenzen
Keine öffentliche Veröffentlichung der Programmdaten. Auch private Speicherung setzt voraus, dass die jeweiligen Anbieterbedingungen sie erlauben; dies ist keine abschließende Lizenzprüfung. RTL+ deckt bisher nur die erkannten Fußball- und NFL-Termine aus dem RTL Media Hub ab. Keine garantierte Hintergrundaktualisierung bei geschlossener PWA; beim nächsten Öffnen werden neue Daten geladen. Browser- und Live-Workflow-Test ausstehend; JavaScript- und Python-Syntax sowie YAML-Struktur geprüft. Designänderungen bewusst zurückgestellt.

Quellen: https://github.com/Kaimandura/epg-de ; Streaming Availability API by Movie of the Night https://www.movieofthenight.com/about/api ; RTL Media Hub https://media.rtl.com/


## Version 0.8.0
Nur die acht App-Dateien im öffentlichen Repository ersetzen. Private Workflows, Secrets und IndexedDB bleiben unverändert. Redaktioneller Kalender (Stand 04.12.2026) mit offiziellen Quellen in den Details; keine automatische Kalenderrecherche. Veranstaltungsdaten sind keine Sendetermine. Sport-Dubletten werden konservativ anhand gleicher normalisierter Titel, Sportart, Datum und Zeitnähe (45 Minuten) gruppiert. Allgemeine Sendungstitel bleiben separat. Empfehlungen nutzen Genrepräferenzen, Bewertungen, Neuheit und Toplisten im lokalen Bestand.
