Wähle oben **Flugdeck**, wenn du während einer Fracht- oder Tankmission die normalen Instrumente sehen möchtest. Ein Strich steht für einen fehlenden oder unbrauchbaren Wert.

## Standort, Auftrag und Gesundheit

Unter **Standort** steht der genaueste vom Spiel gemeldete Ort. Darunter folgen die übergeordneten Orte und die Zuständigkeit. Meldet das Spiel nur das System, kann Flugdeck den Planeten oder Hangar nicht ergänzen. Die Anzeige enthält keine XYZ-Koordinaten.

Das Auftragsziel kann in einem anderen System liegen. Das Spiel überträgt den gerade verfolgten Auftrag und dessen aktuelles Ziel. Wechsle im Spiel die Auftragsverfolgung, wenn du einen anderen Auftrag sehen möchtest.

Zu Fuß siehst du unter anderem Puls, Gesundheit, Sättigung und Flüssigkeit. **Hunger 100 %** bedeutet volle Sättigung. Bei EVA, also außerhalb des Schiffs im Raumanzug, rückt der Blutsauerstoff in den Vordergrund. Die Waffenruhe erscheint zu Fuß und bei EVA.

## Quantensprung

Flugdeck berechnet die Geschwindigkeit aus der Abnahme der Reststrecke zum geplanten Ankunftspunkt. Dafür vergleicht es mindestens 0,2 und höchstens eine Sekunde Spielzeit. Du siehst Kilometer pro Sekunde und den Anteil der Lichtgeschwindigkeit. Bei längeren Sprüngen rückt die verbleibende Zeit in den Vordergrund.

Der Fortschritt bezieht sich auf die erste gemessene Reststrecke. Öffnest du die Anzeige mitten im Sprung, beginnt die Berechnung dort. Nach einem Zielwechsel, fehlender Entfernung oder einer Datenpause von mehr als einer Sekunde beginnt sie neu.

## Landung in einem unterirdischen Hangar

Die Radarhöhe bezieht sich auf die im Spiel erfasste Fläche. Beim Passieren des Hangartors kann diese Fläche wechseln. Der Wert kann sogar negativ werden. **Bodenabstand unklar** erscheint bei negativem Radarwert oder kurz nach einem auffälligen Sprung der Bezugsfläche.

- Orientiere dich dann zusätzlich an Sicht, Vertikaltempo und der Änderung der Meereshöhe. Aus der Radarhöhe lässt sich der Abstand zum Hangarboden in dieser Situation nicht sicher bestimmen.
- Nach zwei Sekunden Bodenkontakt nach einem Flug wechselt die Anzeige zum Service. Die Kontodifferenz seit dem Aufsetzen kann mehrere Zahlungen enthalten.
- Außenlicht und Restlichtverstärker sind getrennt. Im Geschützturm gilt dessen eigene Meldung. Die Cockpitausstattung kannst du im [Schiffsprofil](https://github.com/Talaren/Flugdeck/wiki/Schiffsprofile) festlegen.

## Abflug und Treffer

**Abflug ca.** ist eine lokale Erinnerung über 30 Minuten. Sie beginnt mit dem Ende der Auftragsverfolgung, wenn ein Fracht- oder Kurierauftrag an einem bekannten Ort zu Fuß oder nach der Landung verschwindet, keine Waffenruhe gemeldet ist und innerhalb von fünf Sekunden Geld eingeht. Eine Datenlücke von mehr als einer Sekunde vor der Zahlung unterbricht diese Erkennung.

**Die Anzeige garantiert keine sichere Aufenthaltszeit.** Das Spiel meldet weder Privateigentum noch eine tatsächliche Frist. Andere Gutschriften können die Erinnerung auslösen. Sie endet beim Verlassen des Orts oder per **×**.

**Treffer** erscheint bei einer ausdrücklichen Treffermeldung. Du siehst den niedrigsten gemessenen Schildstand während des Ereignisses, den Schiffszustand und die Boostreserve. Die Anzeige bleibt nach dem letzten Treffer fünf Sekunden sichtbar. Im Archiv kannst du das Kapitel **Treffer** wählen.

## Verzögerungen beim Andocken untersuchen

1. Schalte im Spiel [Game Telemetry Debug Info](https://github.com/Talaren/Flugdeck/wiki/Live-und-KeePassXC) ein. Warte, bis Server-FPS, Client-FPS, Ping und Paketverlust unter der Kopfzeile erscheinen. Die Serverwerte können später eintreffen.
2. Starte die Aufnahme **vor** dem ersten Versuch. Die Kurve zeigt für jede der letzten 60 Sekunden den niedrigsten gemeldeten Server-FPS-Wert. **Min. Tanken** gilt für die aktuelle Tankphase.
3. Setze bei einer auffälligen Verzögerung mit **M** eine Marke. Falls du den Tankmodus neu startest, markiere auch den nächsten Versuch.
4. Öffne später im [Archiv](https://github.com/Talaren/Flugdeck/wiki/Flugarchiv) die Marke oder ein Kapitel **Tankmodus**. Vergleiche die Werte vor und nach der Verzögerung. Ein fehlender Serverwert, eine Datenlücke über einer Sekunde oder ein Verbindungswechsel startet die Messreihe neu.

Ein eingefrorener Client kann zugleich die Telemetrie unterbrechen. Eine Lücke bedeutet deshalb keine gemessenen 0 Server-FPS. Die Daten zeigen weder den genauen Dockingfortschritt noch die Ursache des Problems.

---

[Anwenderhandbuch](https://github.com/Talaren/Flugdeck/wiki/Home) · [Schiffsprofile](https://github.com/Talaren/Flugdeck/wiki/Schiffsprofile) · [Aufnahme und Wiedergabe](https://github.com/Talaren/Flugdeck/wiki/Flugarchiv)
