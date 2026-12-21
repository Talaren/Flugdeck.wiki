Ein Schiffsprofil legt fest, welche Kisten auf die Frachtgrids passen, welche Treibstoffsorten du verkaufst und ob dein Cockpit einen Restlichtverstärker hat. Speichere die Einstellungen je Schiffstyp.

## Das richtige Schiff wählen

1. Setze dich im Spiel auf den Pilotensitz. Öffne im Flugdeck **Profil** und prüfe **Zuordnung**. Bei **Automatisch** verwendet die App die gemeldete Fahrzeugklasse.
2. Ist der Typ unbekannt, wähle ein vorhandenes Profil oder **+ Eigenes Schiff anlegen** und vergib einen Anzeigenamen. Ein eigenes Schiff startet mit leeren Listen.
3. Passe die Ausstattung an und wähle **Profil speichern**, bevor du die Zuordnung wechselst.

![Schiffsprofil der MISC Starfarer mit Einstellungen für Restlicht, Pods und Preise](https://raw.githubusercontent.com/wiki/Talaren/Flugdeck/bilder/Profil.png)

**Zuletzt im Sitz** heißt, dass du dieses Schiff zuletzt geflogen bist. Wenn du aufstehst und in ein anderes Schiff läufst, weiß Flugdeck nicht zuverlässig, auf welchem du gerade stehst. Die manuelle Auswahl gilt bis zu einem erkannten Typwechsel oder einer neuen Verbindung.

Zwei Exemplare derselben Klasse lassen sich über die Fahrzeugklasse allein nicht unterscheiden. Auch Varianten können ein Profil teilen, etwa die Pisces C8 und C8X. Prüfe deshalb bei einem Wechsel die Ausstattung erneut.

## Restlichtverstärker

| Einstellung | Verhalten im Cockpit |
| --- | --- |
| **Automatisch erkennen** | Schalte die Verstärkung im Spiel einmal im Pilotensitz ein. Sobald der aktive Zustand live ankommt, merkt sich Flugdeck die Ausstattung als **Automatisch · erkannt**. Ausschalten behält den Eintrag bei. |
| **Vorhanden** | Zeigt den Zustand bei verfügbaren Cockpitdaten auch dann an, wenn die automatische Erkennung noch aussteht. |
| **Nicht verbaut** | Blendet die Restlichtanzeige im Cockpit aus. Wähle dies beispielsweise bei einer Starfarer oder Railen, auf der du nur Außenlicht hast. |

Die manuelle Auswahl hat Vorrang. Ein ausgeschalteter Verstärker allein verrät der App nicht, ob das Schiff einen besitzt. Die automatische Erkennung gilt für die tatsächlich gemeldete Pilotenklasse. Ein Geschützturm oder eine Wiedergabe verändert das Profil nicht.

## Frachtgrids eintragen

Ein Grid ist eine einzelne Ladefläche. **Volumen** beschreibt ihre gesamte Kapazität in SCU. **Größte Kiste** beschreibt den größten einzelnen Container, der darauf passt.

- Bei bekannten Schiffen nutzt Flugdeck mit leerer eigener Liste den Katalog des Planers. Prüfe bei Varianten auch Zusatzmodule.
- Öffne **Frachtgrids → + Frachtgrid** für jede eigene Ladefläche. Benenne sie etwa „Links“ und „Rechts“ und trage beide Größen ein.
- Eigene Grids ersetzen die komplette Katalogbelegung. Trage deshalb auch die unveränderten Flächen ein. Um zum Katalog zurückzukehren, entferne alle eigenen Zeilen mit **×** und speichere.
- Berechne einen bestehenden Ladeplan nach einer Änderung neu. Der Planer schätzt die Platzaufteilung eigener Grids aus Volumen und größter Kiste. Er kennt weder blockierte Plätze noch die exakte Geometrie.

## Verkaufstanks eintragen

Öffne **Verkaufstanks → + Pod**. Gib jedem Pod einen Namen, eine Sorte und sein Fassungsvermögen. Trage darunter die Verkaufspreise in aUEC pro SCU ein. Vergleiche sie vor dem Flug mit der Tankstation im Schiff. **Profil speichern** übernimmt die Konfiguration. Den heutigen Füllstand setzt du anschließend unter **Tanker → Bestand abgleichen**.

Die Profile liegen lokal in `privat/schiffe.json`. Das Öffnen eines Flugs im Archiv überschreibt sie nicht.

---

[Anwenderhandbuch](https://github.com/Talaren/Flugdeck/wiki/Home) · [Fracht und Kurierflüge](https://github.com/Talaren/Flugdeck/wiki/Fracht) · [Tanker und Flottenbetankung](https://github.com/Talaren/Flugdeck/wiki/Tanker) · [Daten und Sicherung](https://github.com/Talaren/Flugdeck/wiki/Datenschutz)
