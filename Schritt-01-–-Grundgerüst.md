[Zur Projektübersicht](Delphi)

**Zugehörige Issues:**

- [#1 – Bootstrap .NET 10 repository](https://github.com/SebastianZins/Delphi/issues/1)
- [#2 – Add health endpoint and error handling](https://github.com/SebastianZins/Delphi/issues/2)
- [#3 – Add MCP endpoint and smoke-test tool](https://github.com/SebastianZins/Delphi/issues/3)
- [#4 – Share business logic between REST and MCP](https://github.com/SebastianZins/Delphi/issues/4)

> Die konkreten Aufgaben und ihr Status werden in den Issues gepflegt. Diese Seite beschreibt, wie die Issues als zusammenhängender erster Umsetzungsschritt zusammenpassen.

## Ziel

Eine lauffähige .NET-10-Anwendung als gemeinsame Basis für REST und MCP erstellen. Beide Schnittstellen sollen von Anfang an in derselben Anwendung liegen und später dieselben fachlichen Services verwenden.

## Reihenfolge

1. **Projektgrundlage – Issue #1:** `Delphi.Api` anlegen, Projektstruktur und Konfiguration einrichten, Nullable Reference Types und grundlegendes Logging aktivieren.
2. **REST-Grundlagen – Issue #2:** Health-Endpoint und konsistente Fehlerbehandlung ergänzen.
3. **MCP-Grundlagen – Issue #3:** MCP-Transport konfigurieren und ein Smoke-Test-Tool bereitstellen.
4. **Gemeinsame Geschäftslogik – Issue #4:** REST-Endpunkte und MCP-Werkzeuge so anbinden, dass sie dieselben Services aufrufen.

## Architekturleitlinien

- REST und MCP sind Schnittstellen derselben Anwendung, keine getrennten Dienste.
- Fachliche Operationen liegen in Services und sind nicht an HTTP oder MCP gebunden.
- Eingabevalidierung und Fehlerabbildung sollen möglichst konsistent sein.
- Einstellungen wie Vault-Pfad und Laufzeitverhalten werden konfiguriert, nicht in fachlichen Code hart codiert.
- Docker und CI/CD werden in [Schritt 05 – CI/CD und Deployment](Schritt-05-CI-CD-Deployment) umgesetzt.

## Abnahmekriterien

- [ ] `dotnet build` läuft erfolgreich.
- [ ] Die Anwendung lässt sich lokal starten.
- [ ] Health-Endpoint und Fehlerantworten verhalten sich wie dokumentiert.
- [ ] Ein MCP-Client kann den Endpunkt erreichen und das Smoke-Test-Tool ausführen.
- [ ] REST und MCP verwenden dieselbe fachliche Service-Schicht.
- [ ] Der erste Testaufbau ist vorbereitet; die MVP-Testabdeckung wird über [Issue #9](https://github.com/SebastianZins/Delphi/issues/9) vervollständigt.

## Nicht Teil dieses Schritts

Vault-Dateioperationen, Schreibzugriffe und Suche folgen in den nächsten Schritten. Docker-Image, CI/CD und Deployment sind separat in Schritt 05 gebündelt.
