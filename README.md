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

### v0.8.8
- TV: unabhängige Senderkarten, Wischen oder Pfeile, gesamter verfügbarer ausgewählter Tag; Jetzt/20:15/22:00 setzen alle Karten zurück. Kein Sortierwechsel oder Ganzer Tag mehr.
- Einheitliches Streaming-Coverlayout; mitwandernde Rubriküberschriften nur auf Streaming.
- Bereichsfarben in Dark/Light Mode; nur aktiver Navigationspunkt farbig.
- Update: acht App-Dateien ersetzen. Workflows, verschlüsselte Daten und Secrets unverändert.
