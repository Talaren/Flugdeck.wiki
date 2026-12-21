## Einen Flug aufzeichnen

**Live** allein startet keine Aufnahme. Im Archiv findest du nur Flüge, die du selbst aufgezeichnet hast. Die App speichert Telemetrie und bestätigte Eingaben. Für reine Telemetrie gibt es auch den [Terminal-Recorder](https://github.com/Talaren/Flugdeck/wiki/Terminal). Bei der Wiedergabe baut Flugdeck die Anzeigen aus diesen Daten neu auf. Es entsteht kein Bildschirmvideo.

1. Wähle **Live** und warte auf aktuelle Daten. Schalte für Server-FPS und Netzwerkwerte zusätzlich [Game Telemetry Debug Info](https://github.com/Talaren/Flugdeck/wiki/Live-und-KeePassXC) im Spiel ein.
2. Klicke **Aufnahme starten** oder drücke **R**. Das rote **REC** und die Aufnahmedauer bestätigen den Start. Für die spätere Schichtbilanz prüfe mit **B** auch den Anfangssaldo.
3. Klicke bei einem wichtigen Ereignis auf **Marke setzen** oder drücke **M**. Du kannst mehrere Aufträge, Sitzwechsel und Rückflüge in derselben Aufnahme lassen.
4. Warte Zahlungen und eigene Korrekturen ab. Klicke **Aufnahme stoppen** oder drücke nochmals **R** und warte auf das Speichern. Der Livebetrieb läuft weiter. Spätere Zahlungen zählen nur noch zur Live-Bilanz.

Bei vorübergehendem Ausfall markiert Flugdeck eine Datenlücke. Wenn der Client keine Meldungen mehr sendet, kannst du die Aufnahme trotzdem stoppen. Eine endgültige Ablehnung des Zugangs oder ein Schreibfehler beendet sie. Beim normalen Schließen schließt die App eine laufende Aufnahme ab.

## Welche Daten bleiben erhalten?

| Beim Aufnahmestart und während des Flugs | Das findest du später wieder |
| --- | --- |
| Verfolgter Auftrag | Bereits angezeigte Auftragsdetails und die ab Start empfangenen Spielmeldungen |
| [Ladeplan](https://github.com/Talaren/Flugdeck/wiki/Fracht) | Übernommener Plan, Grids, Lieferziele, Ware, Kistenlimit, Packvorschlag, Lieferstände, bestätigte Korrekturen und Rückkehr zur Automatik |
| [Tankplan](https://github.com/Talaren/Flugdeck/wiki/Tanker) | Podbelegung, Preise, Anfangsbestand, übernommener Plan, Empfänger, Sollmengen, Reserven, Kosten, Abgaben, Bestandsabgleiche und Korrekturen |
| Diagnosedaten | Die vom Spiel während der Aufnahme gelieferten Werte. Nachträglich eingeschaltete Debugdaten fehlen für die Zeit davor. |

Du darfst einen Plan bereits **vor** der Aufnahme übernehmen. Flugdeck hält diesen Stand beim Start fest. Bei einer laufenden Tankschicht können dazu frühere Zahlungen gehören, die für den angezeigten Bestand wichtig sind. Die Aufnahmebilanz beginnt trotzdem erst mit dem ersten gültigen Kontostand im Mitschnitt. Ein offener Entwurf oder ein kopierter Weblink gilt nicht als Übernahme.

## Einen bestimmten Moment wiederfinden

1. **Archiv** öffnet die Liste abgeschlossener Flüge. **Zurück** lässt die bisherige Ansicht bestehen. Erst **Öffnen** beendet nach erfolgreichem Laden die Live-Sitzung und zeigt den Anfang des gewählten Flugs pausiert an.
2. Achte auf das orange **Wiedergabe**. Wähle eine Marke oder ein Kapitel wie **Quantum**, **Landung**, **Treffer** oder **Tankmodus**. Die Tasten **1** bis **8** wählen sichtbare Kapitel. Bei mehr Kapiteln blätterst du rechts weiter.
3. Nutze **Leertaste**, die Zeitleiste oder **←** und **→**. Oben siehst du die lokale Uhrzeit des ursprünglichen Flugs. Lücken von mehr als einer Sekunde belegen auf der Zeitleiste höchstens 1,5 Sekunden. Flugdeck zeigt die tatsächliche Lückendauer an.
4. Mit **B** öffnest du die Bilanz des gesamten Flugs. Klicke auf eine Buchungszeit, um die zugehörige Stelle zu sehen.

Kapitel wie **Tankmodus** markieren einen Zustandswechsel. Drei Kapitel können zum Beispiel drei Versuche beim selben Kunden sein.

## Korrekturen im Archiv ausprobieren

Wähle **Ladeplan**, **Abgleich**, **Abgabe** oder **Korrektur**, um die damalige Ansicht aufzurufen. Beim Zurückspulen sieht man den zu diesem Zeitpunkt gültigen Stand. Bei mehreren Eingaben zwischen denselben Spielmeldungen erscheint die zuletzt bestätigte Fassung.

- **Änderungen an Lieferungen und Tankplänen in der Wiedergabe** gelten ab der gewählten Stelle vorübergehend. Spätere aufgezeichnete Änderungen können sie ablösen. Öffne den Flug erneut, um wieder den ursprünglichen Stand zu sehen.
- **Markierungen und Auftragsergebnisse im Bordbuch** bleiben nach dem Speichern in einer separaten Datei erhalten.

Ältere Aufnahmen können ohne Plandaten oder Diagnosedaten vorliegen. Fehlen damals aufgezeichnete Schiffsdaten, verwendet die Anzeige gegebenenfalls die heutigen Profile.

---

[Anwenderhandbuch](https://github.com/Talaren/Flugdeck/wiki/Home) · [Bordbuch und Stundenverdienst](https://github.com/Talaren/Flugdeck/wiki/Bordbuch) · [Daten und Sicherung](https://github.com/Talaren/Flugdeck/wiki/Datenschutz) · [Fehlerhilfe](https://github.com/Talaren/Flugdeck/wiki/Fehlerhilfe)
