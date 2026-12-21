## Eine Ladung, zwei Stopps

Du hast zwei Kisten mit je 1 SCU und zwei Empfänger. Beide Kisten passen gleichzeitig in eine Pisces C8X. Du musst einmal laden und zweimal abliefern. Deshalb zeigt Flugdeck **eine Ladung** und **zwei Stopps**.

![Beispiel mit einer geschätzten Lieferung auf HUR-L5 und einer offenen Lieferung in HDPC-Farnesway](https://raw.githubusercontent.com/wiki/Talaren/Flugdeck/bilder/Lieferungen.png)

Im Beispiel gilt die erste Kiste auf HUR-L5 als **geschätzt** geliefert. Die zweite soll nach HDPC-Farnesway. Die Anzeige **Missionsziele 3 / 4** zählt auch andere Auftragsschritte wie die Abholung.

## Auftrag und Kistengröße prüfen

1. Verfolge den gewünschten Auftrag im Spiel. Wähle **Fracht**, um die Ansicht während des Flugs festzuhalten.
2. Prüfe links die Grids. Über **Grids bearbeiten** kommst du zum [Schiffsprofil](https://github.com/Talaren/Flugdeck/wiki/Schiffsprofile).
3. Öffne **Auftrag bearbeiten**. Ergänze die Werte aus dem Auftrag und vom Frachtaufzug. In diesen drei Feldern bedeutet **0** jeweils „unbekannt“.

| Feld | Was gehört hinein? |
| --- | --- |
| **Gesamtvolumen** | Alle SCU des Auftrags. Ein Zähler im HUD kann sich nur auf das aktuelle Ziel beziehen. |
| **Maximal erlaubt je Kiste** | Die Obergrenze im Auftrag. „Bis 32 SCU“ kann auch lauter kleine Kisten bedeuten. |
| **Größte tatsächliche Kiste** | Größe des größten wirklich bereitgestellten Containers. |

Kann dein Schiff höchstens 4 SCU pro Kiste transportieren, ist ein erlaubtes Limit von 32 SCU zunächst ein Prüfhinweis. Liegt tatsächlich eine 32-SCU-Kiste im Aufzug, fehlt ein passendes Grid. Mehrere kleine Flächen lassen sich für diese Kiste nicht addieren. Die reine Volumenrechnung liefert nur die Mindestzahl der Ladungen.

## Ladeplan übernehmen

1. Öffne **Laderaumplaner** oder drücke **P**. Prüfe Schiff und Kistenlimit. Ohne Limit rechnet der Planer bis 32 SCU.
2. Ergänze Abholort, Ware, Menge und **alle** Lieferziele. Das aktuell sichtbare HUD-Ziel kann vorgefüllt sein. Für das Beispiel trägst du je 1 SCU für HUR-L5 und HDPC-Farnesway ein.
3. Prüfe die vorgeschlagene Kistenverteilung. Bei widersprüchlichen Größenangaben prüfe einen als Vergleich gekennzeichneten Plan vor dem Laden.
4. Klicke **Plan übernehmen**. Kontrolliere in der Frachtansicht, dass beide Empfänger getrennt auftauchen. **Ganze Ladung als geliefert markieren** setzt im Entwurf alle zugehörigen Lieferungen auf erledigt. Das kann mehrere Empfänger betreffen.

**Schließen** verwirft den Entwurf. Mit **Letzter Plan** kannst du den zuletzt übernommenen Plan bis zum Beenden der App erneut aufrufen. Bei einem neuen Auftrag musst du die Übernahme bewusst bestätigen. Mit **P** kannst du schon auf der Startseite ohne Spiel planen.

## Lieferungen nachführen

| Anzeige | Was du daraus ablesen kannst |
| --- | --- |
| **HUD-Ziel** | Dieses Ziel verfolgt das Spiel gerade. |
| **Gemeldet** | Die übertragene SCU-Menge ließ sich der Lieferung zuordnen. |
| **Geschätzt** oder **≈** | Das Flugdeck hat aus Auftragsschritt, Ort und Ziel eine Abgabe abgeleitet. Prüfe die Menge. Beim letzten Ziel kann auch eine zeitnahe Gutschrift eingehen, deren Grund unbekannt ist. |

Fehlt eine Abgabe, klicke **Eintragen** oder **Korrigieren** in der passenden Zeile. Gib die **insgesamt bereits gelieferte Menge dieser Zeile** an. Waren 2 SCU erledigt und kommen 3 hinzu, trägst du 5 ein. Hier bedeutet **0** ausdrücklich „noch nichts geliefert“. Wähle **Alles geliefert** für die volle Zeilenmenge und bestätige mit **Übernehmen**.

Deine Angabe gilt, bis du **Automatik wiederherstellen** wählst. Ein Stopp zählt erst dann als erledigt, wenn alle Waren am selben Ziel geliefert sind. Bei Fortschritt blendet Flugdeck den alten Packvorschlag aus. Öffne den Planer erneut und berechne die Restladung mit den aktuellen Abgaben.

## Handkisten und Planlinks

Bei einer Kuriermission kann eine Handkiste ohne SCU-Angabe vorkommen. Lass die Größe in diesem Fall offen. Nutze das sichtbare Auftragsziel und setze bei Bedarf eine [Marke in der Aufnahme](https://github.com/Talaren/Flugdeck/wiki/Flugarchiv). Flugdeck kennt weder den physischen Inhalt des Laderaums noch die Ablage im Regal, Frachtaufzug oder an der Expressstation.

**Link einfügen** liest auf Wunsch einen kopierten [SCU-Planer-Link](https://sc.wocher.eu/scu-planer/). **Weblink kopieren** ist für kompatible Standardprofile verfügbar. Eigene Grids und manche neueren Schiffe kann die ältere Webversion nicht abbilden. Ein Link enthält deine Frachteingaben. Prüfe ihn vor der Weitergabe.

---

[Anwenderhandbuch](https://github.com/Talaren/Flugdeck/wiki/Home) · [Schiffsprofile](https://github.com/Talaren/Flugdeck/wiki/Schiffsprofile) · [Aufnahme und Wiedergabe](https://github.com/Talaren/Flugdeck/wiki/Flugarchiv) · [Fehlerhilfe](https://github.com/Talaren/Flugdeck/wiki/Fehlerhilfe)
