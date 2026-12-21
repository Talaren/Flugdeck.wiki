## Was bleibt auf dem Rechner?

Flugdeck liest den Telemetriestrom des Spiels über `127.0.0.1`. Die App startet keinen Netzwerkdienst. Der eingebettete Planer verwendet die Dateien deiner lokalen Planerinstallation. Die Versionsprüfung vergleicht lokale Dateien.

Die Passphrase bleibt für automatische Wiederverbindungen im Arbeitsspeicher. Wenn du das Speichern wählst, liegt der Eintrag in [KeePassXC](https://github.com/Talaren/Flugdeck/wiki/Live-und-KeePassXC). Die Aufnahme enthält keine Anmeldeheader. Der Recorder entfernt aus lesbaren Debugmeldungen den Shard-Namen und die Shard-ID. **Aufnahmen können weiterhin Spielernamen, Kontostände, Empfänger und Auftragsdaten enthalten.**

## Daten wiederfinden

Die folgenden Pfade beginnen im Ordner mit dem Skript `anzeige`. Jede neue Aufnahme erhält einen eigenen Sitzungsordner.

| Pfad | Inhalt |
| --- | --- |
| `privat/schiffe.json` | Gespeicherte Schiffsprofile, Ausstattung, Grids und Verkaufstanks |
| `privat/<Sitzung>/frames.ndjson.gz` | Spielmeldungen, Marken und bei Aufzeichnung über die Oberfläche auch bestätigte Planungsdaten |
| `privat/<Sitzung>/status.json` | Zustand und Zähler des Recorders |
| `privat/<Sitzung>/bordbuch.json` | Falls vorhanden, manuelle Zuordnungen und Bestätigungen im Bordbuch |
| `privat/aktuell` | Verweis auf die zuletzt gestartete Sitzung |

## Aufnahmen und Profile sichern

1. Stoppe die Aufnahme, warte das Speichern ab und schließe Flugdeck. Beende gegebenenfalls auch den Terminal-Recorder.
2. Kopiere den gesamten Ordner `privat` an einen geschützten Speicherort. Für einen einzelnen Flug kopiere dessen kompletten Sitzungsordner, damit auch die Bordbuchdaten dabeibleiben.
3. Für einen Umzug richte Flugdeck am Ziel ein und schließe es. Sichere dort vorhandene Daten zuerst. Kopiere fehlende Sitzungsordner nach `Flugdeck/privat/`. Übernimm `schiffe.json` nur, wenn du die dortigen Profile ersetzen möchtest.
4. Öffne **Archiv**, wähle einen Flug und prüfe eine Marke und das Bordbuch. Zugangsdaten aus KeePassXC sind separat zu sichern.

## Wenn du Hilfe brauchst

Gib für einen Fehlerbericht die Flugdeck-Version, den Spielzweig und die Schritte zum Nachstellen an. Entferne Namen, Kontostände und persönliche Pfade aus Bildschirmfotos und Meldungen. Veröffentliche weder den Ordner `privat` noch eine Passphrase. Prüfe auch kopierte Frachtlinks, denn die Eingaben stehen im Link selbst. Für Tankpläne gibt es keinen Freigabelink.

---

[Anwenderhandbuch](https://github.com/Talaren/Flugdeck/wiki/Home) · [Fehlerhilfe](https://github.com/Talaren/Flugdeck/wiki/Fehlerhilfe) · [Aufnahme und Wiedergabe](https://github.com/Talaren/Flugdeck/wiki/Flugarchiv)
