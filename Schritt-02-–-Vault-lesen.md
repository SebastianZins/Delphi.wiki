[Zur Projektübersicht](Delphi)

**Zugehörige Issues:**

- [#5](https://github.com/SebastianZins/Delphi/issues/5)
- [#6](https://github.com/SebastianZins/Delphi/issues/6)

> Aufgaben und Status werden in den Issues gepflegt. Dieses Wiki hält Ziel, Kontext und Abnahmekriterien fest.

## Ziel und Vorgehen

**Ziel:** Dateien und Verzeichnisse im Vault lesen und auflisten.

Aufgaben:
- Vault-Pfad konfigurierbar machen.
- Dateien und Verzeichnisse relativ zum Vault adressieren.
- Verzeichnisse auflisten und Markdown-Dateien lesen.
- Pfade normalisieren und Zugriffe außerhalb des Vaults ablehnen.
- Fehler für nicht vorhandene Dateien, ungültige Pfade und fehlende Berechtigungen verständlich zurückgeben.
- Dateizugriff über einen zentralen Service kapseln.

**Abnahmekriterien:**
- REST und MCP liefern dieselben Dateiinhalte.
- Das LLM kann Dateien und Verzeichnisse finden und Markdown-Inhalte lesen.
- Der Zugriff ist auf den Vault begrenzt.
- Fehlerfälle liefern klare Fehlermeldungen statt falscher Erfolgsmeldungen.
