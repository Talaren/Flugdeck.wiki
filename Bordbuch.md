Drücke **B** oder klicke auf **Bordbuch**. Die Fußzeile zeigt dir im Livebetrieb schon während des Flugs den aktuellen Kontostand und die Bilanz in aUEC.

| Ansicht | Was sie umfasst |
| --- | --- |
| **Live-Bilanz** | Alle beobachteten Kontobewegungen seit dem ersten gültigen Kontostand der laufenden Verbindung. Eine automatische Wiederverbindung behält die Ausgangsbasis. |
| **Aufnahme** | Den gerade aufgezeichneten Abschnitt. Aufnahmebeginn und -ende ändern den Startsaldo der Live-Bilanz nicht. |
| **Letzte Aufnahme** | Die zuletzt abgeschlossene Aufnahme, solange du noch live bist. |
| **Bordbuch im Archiv** | Die gesamte geöffnete Aufnahme, unabhängig von der Position der Wiedergabe. |

**Die Live-Bilanz ist vorübergehend.** Trennen, Neustart, Schließen oder das Öffnen einer Wiedergabe beendet sie. Starte eine Aufnahme, wenn du die Zahlen später noch brauchst.

## Was bleibt nach dem Nachtanken pro Stunde?

1. **Voll starten.** Fülle die eigenen Tanks und die Verkaufspods. Warte die Abbuchung ab. Starte dann die Aufnahme und prüfe den ersten Kontostand unter **Aufnahme**.
2. **Die ganze Schicht aufnehmen.** Lass die Aufnahme bei Anflug, Wartezeiten, abgebrochenen Aufträgen, erneutem Andocken und Rückflug laufen.
3. **Voll beenden.** Fülle am Ende dieselben Sorten auf die Ausgangsmengen auf. Warte, bis die letzte Abbuchung im Bordbuch zu sehen ist. Stoppe erst dann die Aufnahme.
4. **Buchungen prüfen.** Öffne **Letzte Aufnahme** oder im Archiv den Flug und dann **B**. Bearbeite unter **Einzeln** die betreffenden Zahlungen.
5. **Voll → voll bestätigen** kennzeichnet vergleichbare Füllstände. Du bestätigst das selbst, da das Spiel die Podstände nicht liefert. Der Schalter verändert das Ergebnis nicht.

## Rechenbeispiel

![Beispiel einer abgeschlossenen Schicht mit 56.000 aUEC Stundenverdienst und einer ausgeklammerten Überweisung](https://raw.githubusercontent.com/wiki/Talaren/Flugdeck/bilder/Bordbuch.png)

| Zeitraum von 09:00 bis 10:00 Uhr | aUEC |
| --- | ---: |
| Kontostand zu Beginn | 100.000 |
| Einnahmen aus der Schicht | +97.000 |
| Private Überweisung | +2.000 |
| Nachkauf an der Station | −41.000 |
| Kontostand am Ende | 158.000 |

Das Konto ist um 58.000 aUEC gewachsen. Klammere die private Überweisung von 2.000 aUEC aus. So bleiben **56.000 aUEC in einer Stunde**. Bei gleicher Bilanz über 90 Minuten wären es rund **37.333 aUEC/h**. Die Kontokurve zeigt weiterhin den tatsächlichen Verlauf einschließlich der Überweisung.

## Buchungen und Aufträge nachbearbeiten

- **Buchungen** fasst schnelle gleichartige Zahlungen zusammen. **Einzeln** zeigt die Änderungen getrennt. Klicke im Archiv auf die Uhrzeit, um zur entsprechenden Stelle zu springen.
- **Tanken** kennzeichnet eine Abbuchung als Nachkauf. Die Ausgabe ist bereits abgezogen. Ein weiterer Klick entfernt die Markierung.
- **Ausklammern** nimmt eine sachfremde Gutschrift oder Ausgabe aus der Bilanz. **Wieder einrechnen** macht das rückgängig.
- Unter **Aufträge** kannst du **Erfolg**, **Fehlschlag** oder **Abbruch** zuordnen. Das Ende der Auftragsverfolgung allein sagt nichts über das Ergebnis aus.

Die Bearbeitung ist nach Abschluss einer Aufnahme möglich. Flugdeck speichert deine Zuordnungen in `bordbuch.json` neben der Aufnahme.

## Warum der Wert schwankt

Der Stundenwert ist die bereinigte Kontodifferenz geteilt durch die Zeit zwischen dem ersten und letzten gültigen Kontostand in Stunden. Er verwendet die ursprünglichen Empfangszeiten. Zeitraffer im Archiv hat darauf keinen Einfluss. Unter einer Sekunde Messdauer oder ohne gültiges Guthaben steht ein Strich.

Bei einer Datenlücke kennt das Bordbuch nur die Differenz bis zum nächsten gemeldeten Kontostand. Einnahmen und Ausgaben während der Lücke können sich gegenseitig aufheben. Fehlt ein Kontostand ganz, verbucht Flugdeck das nicht als Ausgabe.

---

[Anwenderhandbuch](https://github.com/Talaren/Flugdeck/wiki/Home) · [Tanker und Flottenbetankung](https://github.com/Talaren/Flugdeck/wiki/Tanker) · [Aufnahme und Wiedergabe](https://github.com/Talaren/Flugdeck/wiki/Flugarchiv) · [Daten und Sicherung](https://github.com/Talaren/Flugdeck/wiki/Datenschutz)
