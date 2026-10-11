[Zur Projektübersicht](Delphi)

**Zugehörige Issues:**

- [#10](https://github.com/SebastianZins/Delphi/issues/10)
- [#11](https://github.com/SebastianZins/Delphi/issues/11)
- [#12](https://github.com/SebastianZins/Delphi/issues/12)

> Aufgaben und Status werden in den Issues gepflegt. Dieses Wiki hält Ziel, Kontext und Abnahmekriterien fest.

## Ziel und Vorgehen

**Ziel:** Delphi reproduzierbar bauen und auf dem Server bereitstellen.

Aufgaben:
- GitHub-Actions-Workflow für Restore, Build und Tests erstellen.
- Docker-Image bauen und in einer Registry bereitstellen.
- Atlas so konfigurieren, dass das Image aktualisiert und der Container neu gestartet werden kann.
- Den Dienst in `brain_net` einbinden.
- Den Vault persistent und mit passenden Dateirechten mounten.
- Healthcheck und einfache Prüfung nach dem Deployment einrichten.
- Konfiguration und Secrets über GitHub Secrets bzw. die Serverumgebung verwalten.

**Abnahmekriterien:**
- Ein erfolgreicher Push auf den festgelegten Deployment-Branch startet den Build- und Deployment-Prozess.
- Ein fehlerhafter Build wird nicht ausgerollt.
- Der Container startet nach einem Deployment mit Zugriff auf den vorhandenen Vault.
- Markdown-Dateien bleiben bei Image-Updates erhalten.
- Der Dienst ist nur über die vorgesehenen internen Verbindungen erreichbar; es wird kein unnötiger Host-Port veröffentlicht.

**Reihenfolgehinweis:** Die ersten Schritte können lokal umgesetzt werden. Das produktive Deployment wird spätestens nach erfolgreichem Datei- und Suchtest abgeschlossen. Bis Delphi zuverlässig funktioniert, bleiben die Python-Dienste verfügbar.
