# Entertainment Guide v0.8.7

## Migration (public GitHub repository happyflappy26/entertainment-guide)
1. Keep a personal backup. Disable the two scheduled import workflows in the private repository before enabling new ones, to avoid duplicate API calls.
2. Upload the eight app files in the root. Create the three YAML files in `.github/workflows/` (not the root).
3. Set Pages > Source to GitHub Actions. In the public repo Settings > Secrets and variables > Actions set `STREAMING_API_KEY` and `STREAMING_IMPORT_PASSWORD` as repository secrets. Use a random password with at least 24 characters. Never put secrets in files.
4. Review the provider conditions. Public ciphertext is not a license grant. To explicitly enable publication, create repository variable `ENABLE_ENCRYPTED_PUBLISH` with value `true`. Run the two imports once, then run Pages manually if necessary. Only encrypted JSON is committed and deployed. Do not upload auth.json. If already uploaded, remove it and revoke its token after switching; Git history may retain it.
5. Open the app and enter the import password once. Existing user settings remain, previous local token is removed. No personal access token is needed. If password changes, rerun both imports, reset app unlock and re-enter password.
6. After verification revoke old personal access tokens and remove obsolete secrets in the private repository, if no longer used. Retain private repository until migration confirmed.

## Limitations
Public static app and encrypted snapshots can be downloaded by anybody. Strong encryption is not a server-side login or permission to redistribute; historical ciphertext may remain. Browser stores passphrase and decoded data locally; local storage is not encrypted. No third-party image or video files copied to GitHub. Images loaded directly. Sources and unresolved terms are documented in settings. Public workflows should not run on untrusted branches. GitHub scheduled runs may be delayed or disabled after inactivity. No live deployment performed by this package.

## Update v0.8.7
The full usage notice is also accessible on the initial unlock screen without a password. It reuses the same notice as Settings. Existing unlock state and workflows remain unchanged.

The usage notice describes actual data processing and links to source terms without a legal assessment.

## v0.8.7
Acht App-Dateien ersetzen und nur den aktualisierten Streaming-Workflow unter .github/workflows/streaming-import.yml hochladen. Einmal ausführen oder den nächsten geplanten Lauf abwarten. Kontingent wird aus den API-Antwortheadern übernommen, sofern vorhanden. Genre-Ausblendung umfasst nach dem neuen Import alle gelieferten Genres. TV-Bild- und Logo-URLs stammen aus XMLTV; keine Bilder werden kopiert.

## v0.8.7
Acht App-Dateien ersetzen. Keine Workflow- oder Secret-Änderung. EPG-Parser wird einmal neu geladen. TV/Sport-Karten ohne funktionierende Bilder nutzen volle Textbreite, Sender sortierbar, Home je Rubrik drei Einträge mit Ausklappen, Primetime nach Genrepräferenz, Datum und Senderreihenfolge. Sporterkennung für Kinderformate und Magazine verschärft.

### v0.8.9
- TV: unabhängige Senderkarten, Wischen oder Pfeile, gesamter verfügbarer ausgewählter Tag; Jetzt/20:15/22:00 setzen alle Karten zurück. Kein Sortierwechsel oder Ganzer Tag mehr.
- Einheitliches Streaming-Coverlayout; mitwandernde Rubriküberschriften nur auf Streaming.
- Bereichsfarben in Dark/Light Mode; nur aktiver Navigationspunkt farbig.
- Update: acht App-Dateien ersetzen. Workflows, verschlüsselte Daten und Secrets unverändert.

### v0.8.9 – Performance und Datenversorgung
Acht App-Dateien ersetzen UND `.github/workflows/streaming-import.yml` aktualisieren; danach den Streaming-Workflow einmal manuell starten. Die übrigen Workflows, Secrets und Anmeldung bleiben unverändert.
- Fingergeführter TV-Slider mit jeweils drei gerenderten Slides, Animation und unabhängiger Sendernavigation.
- TV-Index, gecachte Sportzusammenführung, nur seitenrelevante Berechnungen, Fortschrittsupdates ohne globales Rendering; Streaminglisten zunächst 18 Titel je Rubrik.
- 19 bisher bekannte Anbieter-IDs werden gleich behandelt. Erster Lauf: je Anbieter individuelle Beliebtheitsabfrage plus sieben gruppierte Neuerscheinungsabfragen. Folgeläufe: neun rotierende Beliebtheitsabfragen, sieben Neuerscheinungsgruppen, sieben Ablaufgruppen und drei Vorschaugruppen. Maximal 26 planmäßige Abfragen je Lauf (806 in 31 Tagen); API-Header-Reserve bleibt aktiv, manuelle Läufe zählen zusätzlich. Gruppierte Ergebnisse sind erste Seiten, keine vollständigen Kataloge. Alte Rubriken werden bei Fehlern bis zu acht Tage beibehalten; bekannte vergangene Vorschau-/Ablaufdaten werden entfernt.
- Einstellungen: Anbieterstatus mit Anzahl importierter Titel und Abrufdiagnose. waipu.tv ohne Katalogintegration.
- API-Mocktest und JS-DOM-Stubs erfolgreich, realer Browserzugriff in Testumgebung blockiert. Live-Workflow und Touch-Bedienung noch zu testen.

### v0.8.10 – Synchronisierte TV-Navigation und Fußballfilter
- Wischen setzt die gemeinsame Programmzeit auf den Start der gewählten Sendung; bei über Mitternacht laufenden Sendungen auf den Beginn des gewählten Tages. Andere Sender zeigen die zu diesem Zeitpunkt laufende Sendung, sofern im Feed vorhanden und passend zu den Filtern.
- Einstellungen > Sportinteressen > Fußball: Wettbewerbe und Sendungsformate, separate Ausnahmen für Sportschau, aktuelles Sportstudio, Doppelpass und Bundesliga Pur. SPORT1 bleibt auswählbar. Unbekannte Wettbewerbe werden nicht automatisch ausgeschlossen.
- Keine Änderung an den Workflows oder Secrets. Live-Kennzeichnung bleibt abhängig von den EPG-Angaben.

### v0.8.11 – Prime Video Live-Sport (erste Ausbaustufe)
Acht App-Dateien ersetzen, `.github/workflows/pages.yml` aktualisieren und `.github/workflows/live-sport-import.yml` neu anlegen. Den Live Sportimport einmal starten; anschließend Pages bei Bedarf manuell ausführen. Bestehende Streaming- und RTL-Workflows sowie Secrets unverändert. Der neue Import prüft die deutsche Amazon-Monatsvorschau alle sechs Stunden auf ausdrücklich bestätigte Champions-League-Spiele mit Datum und Anstoß. Kein vollständiger Spielplan; der bestätigte Termin 08.12.2026 ist ein befristeter Ersatz bei Abruf-/Parserproblemen. Die interne Anzeigegrenze von drei Stunden ist keine bestätigte Sendeendzeit. Datenstatus zeigt Abrufdiagnose. Keine zusätzlichen Movie-of-the-Night-Abfragen. DAZN, WOW und weitere Anbieter noch nicht separat angebunden. Direkter HTTP-Abruf in der Testumgebung nicht möglich; Parser anhand der veröffentlichten Textstruktur getestet. Live-Workflow und App-Browser noch zu prüfen.
