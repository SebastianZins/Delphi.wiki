[Zur Projektübersicht](Delphi)

**Zugehörige Issues:**

- [#15](https://github.com/SebastianZins/Delphi/issues/15)

> Aufgaben und Status werden in den Issues gepflegt. Dieses Wiki hält Ziel, Kontext und Abnahmekriterien fest.

## Ziel und Vorgehen

**Ziel:** Inhalte konsistenter machen und bestehende Notizen kontrolliert verändern.

Aufgaben:
- Regeln zur Textnormalisierung definieren und mit Beispielen testen.
- Gezieltes Ersetzen von Abschnitten implementieren.
- Eindeutigkeit der Zielstelle prüfen; bei mehreren Treffern abbrechen, statt unklar zu ändern.
- Vor Änderungen den bisherigen Inhalt sichern oder eine geeignete Wiederherstellungsmöglichkeit vorsehen.
- Änderungen nach dem Schreiben erneut lesen und verifizieren.

**Abnahmekriterien:**
- Normalisierung ist deterministisch und verändert Inhalte nicht ungewollt.
- Eine Änderung wird nur durchgeführt, wenn die Zielstelle eindeutig ist.
- Mehrdeutige oder nicht gefundene Abschnitte erzeugen einen klaren Fehler.
- Die gespeicherte Änderung kann anschließend verifiziert werden.
