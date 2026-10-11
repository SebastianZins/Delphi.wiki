[Zur Projektübersicht](Delphi)

**Zugehörige Issues:**

- [#13](https://github.com/SebastianZins/Delphi/issues/13)

> Aufgaben und Status werden in den Issues gepflegt. Dieses Wiki hält Ziel, Kontext und Abnahmekriterien fest.

## Ziel und Vorgehen

**Ziel:** Die tatsächlichen LLM-Workflows auf Delphi umstellen.

Aufgaben:
- MCP-Verbindung in Open WebUI auf Delphi umstellen.
- Verfügbare Werkzeuge und deren Beschreibungen prüfen.
- Lesen, Erstellen, Ergänzen und Suchen anhand konkreter Testfälle prüfen.
- Sicherstellen, dass das Modell Werkzeugergebnisse korrekt interpretiert und Fehler nicht als Erfolg darstellt.
- Alte Python-Dienste erst nach erfolgreicher Prüfung abschalten.

**Abnahmekriterien:**
- Open WebUI kann die Delphi-Werkzeuge aufrufen.
- Die Werkzeugantworten sind für das LLM eindeutig.
- Ein Testablauf kann eine Notiz suchen, lesen, erstellen oder ergänzen und das Ergebnis erneut lesen.
- Die alten Python-Dienste werden nicht mehr für dieselben Funktionen benötigt.
