[Zur Projektübersicht](Delphi)

**Zugehöriges Issue:** [#9](https://github.com/SebastianZins/Delphi/issues/9)

> Der produktive Vault darf nicht für automatisierte Schreibtests verwendet werden. Tests verwenden einen isolierten temporären Vault.

## Testumfang

Mindestens folgende Testarten sind vorgesehen:

- **Unit-Tests:** Pfadvalidierung, Suchlogik, Eingabevalidierung und Fehlerfälle.
- **Integrationstests:** REST- und MCP-Aufrufe gegen einen temporären Test-Vault.
- **Dateioperationen:** Erstellen, Anhängen, erneutes Lesen und Verhalten bei existierenden Dateien.
- **Sicherheit der Dateipfade:** Relative Pfade, `..`, ungültige Pfade und Zugriffe außerhalb des Vaults.
- **Suchtests:** Treffer, keine Treffer, neue Dateien und geänderte Dateien.
- **Deployment-Test:** Containerstart, Vault-Mount, Healthcheck und Persistenz nach einem Image-Update.
- **LLM-Workflowtests:** Werkzeugauswahl, Umgang mit Fehlern und Verifikation von Schreibvorgängen.

Tests sollen einen eigenen temporären Vault verwenden und keine produktiven Wissensdateien verändern.

## Definition of Done für den MVP

- [ ] Delphi läuft lokal und als Docker-Container.
- [ ] REST und MCP verwenden dieselbe Geschäftslogik.
- [ ] Auflisten, Lesen, Erstellen, Anhängen und direkte Suche funktionieren.
- [ ] Pfadgrenzen werden mit positiven und negativen Tests abgesichert.
- [ ] Fehlerfälle werden korrekt gemeldet.
- [ ] `dotnet test` läuft reproduzierbar durch.
- [ ] Deployment und Open-WebUI-Migration wurden erfolgreich überprüft.
