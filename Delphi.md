> **Ziel:** Lokaler Wissensdienst für Markdown-basierte Wissensverwaltung und LLM-Zugriff über REST und MCP.
> **Codeprojekt:** `Delphi.Api` · **Runtime:** .NET 10 · **Deployment:** Atlas / Docker / `brain_net`

## Wie Wiki und Issues zusammenarbeiten

- **Dieses Wiki** beschreibt Zielbild, Architektur, technische Leitplanken, Reihenfolge und Abnahmekriterien.
- **GitHub Issues** enthalten die konkret abzuarbeitenden Aufgaben, Tests und Akzeptanzkriterien. Fortschritt wird dort gepflegt.
- Jede Umsetzungsseite verlinkt auf die passenden Issues. Das verhindert doppelte Statuspflege.

[Alle offenen Issues ansehen](https://github.com/SebastianZins/Delphi/issues)

## Zielbild in Kürze

Delphi ersetzt die bisherigen Python-Dienste für Markdown-Suche und Schreibzugriffe schrittweise durch eine gemeinsame .NET-Anwendung. REST und MCP sind zwei Schnittstellen auf dieselbe Geschäftslogik.

Leitlinien:

- Markdown bleibt die maßgebliche Datenquelle.
- Vault-Dateizugriff wird zentral gekapselt und auf den konfigurierten Root-Pfad begrenzt.
- Das MVP beginnt mit direktem Datei-Zugriff und direkter Volltextsuche.
- SQLite/FTS5 und Embeddings sind später hinzukommende, rekonstruierbare Suchdaten.
- Python-Dienste werden erst nach nachweislich erfolgreicher Migration abgeschaltet.
- Zunächst nur interne Erreichbarkeit über `brain_net`; Authentifizierung ist eine spätere Erweiterung.

## Roadmap

| Phase | Wiki-Seite | Zugehörige Issues |
|---|---|---|
| 1. Grundgerüst, REST und MCP | [Schritt 01 – Grundgerüst](Schritt-01-–-Grundgeruest) | [#1](https://github.com/SebastianZins/Delphi/issues/1), [#2](https://github.com/SebastianZins/Delphi/issues/2), [#3](https://github.com/SebastianZins/Delphi/issues/3), [#4](https://github.com/SebastianZins/Delphi/issues/4) |
| 2. Sicherer Vault-Zugriff und Lesen | [Schritt 02 – Vault lesen](Schritt-02-–-Vault-Lesen) | [#5](https://github.com/SebastianZins/Delphi/issues/5), [#6](https://github.com/SebastianZins/Delphi/issues/6) |
| 3. Dateien schreiben | [Schritt 03 – Schreiben](Schritt-03-–-Schreiben) | [#7](https://github.com/SebastianZins/Delphi/issues/7) |
| 4. Direkte Suche | [Schritt 04 – Volltextsuche](Schritt-04-–-Direkte-Suche) | [#8](https://github.com/SebastianZins/Delphi/issues/8) |
| 5. Automatisierte Tests | [Qualitätssicherung](Qualitaetssicherung) | [#9](https://github.com/SebastianZins/Delphi/issues/9) |
| 6. Container, CI/CD und Deployment | [Schritt 05 – Deployment](Schritt-05-–-Deployment) | [#10](https://github.com/SebastianZins/Delphi/issues/10), [#11](https://github.com/SebastianZins/Delphi/issues/11), [#12](https://github.com/SebastianZins/Delphi/issues/12) |
| 7. Open-WebUI-Migration | [Schritt 06 – Migration](Schritt-06-–-Open-WebUI-Migration) | [#13](https://github.com/SebastianZins/Delphi/issues/13) |
| 8. Suchindex | [Schritt 07 – SQLite/FTS5](Schritt-07-–-SQLite-FTS5) | [#14](https://github.com/SebastianZins/Delphi/issues/14) |
| 9. Gezielte Bearbeitung | [Schritt 08 – Textnormalisierung und Bearbeitung](Schritt-08-–-Textnormalisierung-Bearbeitung) | [#15](https://github.com/SebastianZins/Delphi/issues/15) |
| 10. Archivieren und Löschen | [Schritt 09 – Archivieren und Löschen](Schritt-09-–-Loeschen-Archivieren) | [#16](https://github.com/SebastianZins/Delphi/issues/16) |
| 11. Semantische Suche | [Schritt 10 – Embeddings](Schritt-10-–-Embeddings) | [#17](https://github.com/SebastianZins/Delphi/issues/17) |
| 12. Autorisierung und spätere Funktionen | [Schritt 11 – Zukunft](Schritt-11-–-Autorisierung-Zukunft) | [#18](https://github.com/SebastianZins/Delphi/issues/18) |

## Umgebung und wichtige Hinweise

| Komponente | Geplanter Einsatz |
|---|---|
| Server | Ubuntu-Server Atlas |
| Docker-Netzwerk | `brain_net` |
| Anwendung | `Delphi.Api` auf .NET 10 |
| Container | `brain-delphi` |
| Open WebUI | `http://192.168.178.125:3000` |
| Vault-Pfad | Vor Deployment bestätigen; `/opt/brain/vault-test` ist nicht ungeprüft als Produktionspfad zu behandeln |
| Vorhandene Dienste | `brain-markdown-search` und `brain-vault-write-mcp` bleiben bis zum Abschluss der Migration verfügbar |

## Abnahmeregel für Schreibwerkzeuge

Ein erfolgreicher Tool-Aufruf muss den tatsächlichen Schreibvorgang bestätigen. Für wichtige Tests wird der Inhalt anschließend erneut gelesen. Bei einem Fehler darf Delphi keinen Erfolg behaupten. Tests sollen einen isolierten temporären Vault verwenden, nicht den produktiven Wissensbestand.

## Projektplanung

Vorgeschlagene Milestone-Gruppierung und Issue-Zuordnung: [Meilensteine](https://github.com/SebastianZins/Delphi/milestones). Diese Datei ist die Planungsvorlage; sie erzeugt keine nativen GitHub-Milestones automatisch.
