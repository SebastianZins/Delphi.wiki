[Zur Projektübersicht](Delphi)

**Zugehörige Issues:**

- [#17](https://github.com/SebastianZins/Delphi/issues/17)

> Aufgaben und Status werden in den Issues gepflegt. Dieses Wiki hält Ziel, Kontext und Abnahmekriterien fest.

## Ziel und Vorgehen

**Ziel:** Inhalte auch dann finden, wenn die Suchanfrage andere Begriffe als die Markdown-Datei verwendet.

Aufgaben:
- Lokales Embedding-Modell über Ollama evaluieren, zunächst `nomic-embed-text` als Kandidat.
- Geschwindigkeit, Speicherbedarf und Qualität auf Atlas testen.
- Embeddings als abgeleitete Daten speichern und mit Dateiversion bzw. Inhaltssignatur verknüpfen.
- Neuindexierung bei Inhaltsänderungen ermöglichen.
- Semantische Suche zunächst getrennt von der Volltextsuche testen.
- Später beide Sucharten kombinieren, falls die Ergebnisse dadurch besser werden.

**Abnahmekriterien:**
- Die Embedding-Erzeugung benötigt keinen externen Dienst.
- Veraltete Embeddings werden erkannt und aktualisiert.
- Embeddings können aus Markdown-Inhalten neu aufgebaut werden.
- Die Qualität wird anhand konkreter Suchbeispiele bewertet, bevor semantische Suche zum Standard wird.
