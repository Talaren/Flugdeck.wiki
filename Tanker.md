Die Tankeransicht beantwortet zwei Fragen. Wie viel H₂ und Quantum ist noch für Kunden an Bord? Wie viel hat jedes Schiff erhalten? Die Spieltelemetrie liefert dafür Kontobewegungen. **Füllstände der Verkaufspods, Kundenbestellungen und Ventilstellungen musst du am Tankterminal ablesen.** Die Treibstoffanzeige im Cockpit betrifft den Eigenverbrauch.

## Vor dem ersten Kunden

1. Setze dich auf den Pilotensitz und prüfe unter **Profil → Verkaufstanks** die Podbelegung und die Verkaufspreise. Die Starfarer hat im Beispiel folgende Konfiguration.

   | Sorte | Pods | Kapazität | Verkaufspreis |
   | --- | --- | ---: | ---: |
   | Wasserstoff (H₂) | P1, P2, S1, S2 | 4 × 16 = 64 SCU | 960 aUEC/SCU |
   | Quantum | P3, S3 | 2 × 16 = 32 SCU | 2.160 aUEC/SCU |

2. Öffne **Tanker → Bestand abgleichen**. Flugdeck geht zunächst von vollen Pods aus. Trage die am Terminal abgelesenen Restmengen zum Zeitpunkt des Öffnens ein. Bei voller Beladung genügt **Alle Pods voll**. Bestätige mit **Stand setzen**.
3. Für eine [Stundenbilanz](https://github.com/Talaren/Flugdeck/wiki/Bordbuch) warte die Abbuchung für die erste Füllung ab und starte die Aufnahme vor dem Losfliegen. Du kannst einen Plan auch schon vorher übernehmen.

## Flottenbetankung planen

Öffne **Tankplan** oder drücke in der Tankeransicht **P**. Fehlen Pods, öffnet sich zuerst das [Schiffsprofil](https://github.com/Talaren/Flugdeck/wiki/Schiffsprofile). Der Rechner benötigt den [lokalen Planer](https://github.com/Talaren/Flugdeck/wiki/Installation).

- Trage Bedarf je Kunde oder Flotte, Reserve, **Einkaufspreise**, weitere Kosten und die gesamte voraussichtliche Dauer ein. Eine eingetragene Gesamtvergütung ersetzt für die betreffende Zeile den Erlös nach SCU-Preis.
- Mit **+ Flottenbeispiel** erhältst du 67 SCU Wasserstoff und 36 SCU Quantum als Bedarf. Bei voller Beispielbelegung fehlen schon ohne Reserve 3 SCU H₂ und 4 SCU Quantum. Plane einen Nachkauf ein. Der Rechner nimmt an jedem Stopp eine vollständige Auffüllung beider Sorten an. Prüfe, ob die Mission Teilabgaben zulässt.
- Wähle **Plan übernehmen**. Jetzt vergleicht die Tankeransicht das Soll mit den seit Planbeginn erfassten Abgaben dieses Schiffs. Ein Auftragswechsel im selben Schiff beendet den Plan nicht. Ein erreichtes Soll allein belegt keinen Missionsabschluss.

Beim Bearbeiten bleiben Startbestand und bisherige Abgaben erhalten. **Neuer Plan** beginnt nach der Übernahme mit dem aktuellen Bestand. **Plan beenden** entfernt den Sollvergleich. Bestandsabgleiche, Abgaben und Bordbuch bleiben erhalten.

## Während der Betankung

Verfolge die Tankmission im Spiel. Schalte dort den Tankmodus ein, docke an und bediene die Ventile an der Tankstation. Bei einem stockenden Manöver kannst du mit **M** eine [Marke für die Diagnose](https://github.com/Talaren/Flugdeck/wiki/Fluginstrumente) setzen.

Flugdeck gruppiert positive Kontobewegungen zu Fuß nach dem Tankmodus während desselben Terminalbesuchs und derselben Auftragsrevision. Wiederholte Andockversuche ohne Zahlung erzeugen keine zusätzliche Abgabe. Bei einer Flotte lohnt sich ein Blick auf den Empfängernamen nach jedem Kunden.

![Beispiel einer geschätzten Wasserstoffabgabe an eine Origin 400i mit 58,50 SCU Restbestand](https://raw.githubusercontent.com/wiki/Talaren/Flugdeck/bilder/Tanker.png)

**Beispiel mit einer Origin 400i.** Mehrere passende Teilzahlungen ergeben zusammen 5.280 aUEC. Bei 960 aUEC pro SCU sind das geschätzt **5,50 SCU Wasserstoff**. Von den anfänglichen 64 SCU bleiben **58,50 SCU**. Der Quantumvorrat bleibt bei 32 SCU.

Die automatische Zuordnung sucht mehrere typische Teilzahlungen von jeweils ungefähr 0,23 SCU zum eingestellten Preis. Bei **prüfen** bleibt die Menge bis zur Klärung offen. Fremde Gutschriften, Prämien oder fehlende Daten können die Schätzung verfälschen.

## Eine Abgabe korrigieren

Klicke in der Zeile rechts unter **Auswertung** auf den angezeigten Status. Ergänze bei Bedarf den **Empfänger**. Fehlt der gesamte Vorgang, wähle **+ Abgabe**.

| Auswahl | Wann du sie verwendest |
| --- | --- |
| **Auto** | Die Zahlungsserie soll wieder automatisch ausgewertet werden. |
| **H₂** oder **Quantum** | Du kennst die Sorte. Die App rechnet die Zahlung mit dem Verkaufspreis um. |
| **Manuell** | Du kennst die tatsächlich abgegebenen Mengen. Trage beide Sorten getrennt ein. |
| **Ignorieren** | Die Gutschrift gehört beispielsweise zu einer Prämie. Sie soll keinen Treibstoff abziehen. |

Bestätige mit **Übernehmen**. Diese Korrektur betrifft die Mengen. Die Kontobewegung bleibt im Bordbuch erhalten. Prüfe nach einem Verbindungsabbruch und nach jedem Nachkauf den Bestand erneut. Wechselt während einer Eingabe das Schiff oder die Sitzung, öffne den Dialog für das gewünschte Schiff noch einmal.

Der Tankplan ist eine Prognose. Wie viel dir nach der Rückkehr zur Station wirklich bleibt, ermittelst du mit der [Voll-zu-voll-Bilanz im Bordbuch](https://github.com/Talaren/Flugdeck/wiki/Bordbuch).

---

[Anwenderhandbuch](https://github.com/Talaren/Flugdeck/wiki/Home) · [Bordbuch und Stundenverdienst](https://github.com/Talaren/Flugdeck/wiki/Bordbuch) · [Aufnahme und Wiedergabe](https://github.com/Talaren/Flugdeck/wiki/Flugarchiv) · [Flug, Landung und Diagnose](https://github.com/Talaren/Flugdeck/wiki/Fluginstrumente)
