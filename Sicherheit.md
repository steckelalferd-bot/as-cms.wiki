# Sicherheit

AS-CMS wird mit dem Ziel entwickelt, übersichtlich, kontrollierbar und sicher betreibbar zu bleiben.

## Grundsatz

Ein CMS ist immer ein sicherheitskritisches System, weil es Inhalte, Benutzer, Rechte, Dateien und Datenbankzugriffe verwaltet. Deshalb werden Änderungen am Kernsystem kontrolliert geprüft und nicht unüberlegt übernommen.

## Wichtige Schutzmaßnahmen

- Sensible Konfigurationsdateien werden nicht öffentlich veröffentlicht.
- Benutzerrechte werden über Gruppen und Plugin-Rechte gesteuert.
- Plugins sollen klar getrennt vom Kernsystem arbeiten.
- Uploads, Cache-Dateien, Logs und Sicherungen gehören nicht in öffentliche Repositories.
- Sicherheitsrelevante Änderungen werden besonders sorgfältig geprüft.
- Nicht benötigte Plugins sollten deaktiviert oder entfernt werden.
- Backups sollten regelmäßig erstellt werden.

## Sensible Dateien

Die wichtigste lokale Konfigurationsdatei ist:

```text
system/config.php