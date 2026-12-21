## Fenster und Ansichten

**F11** oder das Quadrat oben rechts schaltet zwischen Vollbild und Fenster um. Ziehe das Fenster an einem freien Stück der Kopfzeile auf den gewünschten Bildschirm. Auf der Startseite kannst du auch den Hintergrund greifen. Drücke dort erneut **F11**.

| Auswahl oben | Wann sie hilft |
| --- | --- |
| **Auto** | Wechselt beim Flug, beim Quantensprung und bei der Landung selbstständig. Der Tankmodus öffnet die Tankeransicht. Zu Fuß entscheidet unter anderem der verfolgte Auftrag. |
| **Flugdeck** | Zeigt die Instrumente und zu Fuß die Gesundheitsanzeige, auch während eines Auftrags. |
| **Fracht** | Hält Grids und Lieferliste offen, auch wenn der Auftrag aus dem HUD verschwindet. |
| **Tanker** | Hält Verkaufsvorräte und Abgaben im Blick. |
| **Profil** | Öffnet die Einstellungen für Schiff, Grids, Restlicht und Pods. |

Mit **Auto** kehrst du jederzeit zur automatischen Auswahl zurück. Bei belegtem Sitz kannst du mit **Sitz · Auto** zwischen Traktoransicht, Waffenansicht und automatischer Erkennung wechseln. Das ändert nur die Darstellung.

## Tasten und Schaltflächen

Tasten gelten nur bei aktivem Flugdeck-Fenster. Ein Klick ins Flugdeck kann den Fokus vom Spiel wegnehmen.

| Taste | Funktion |
| --- | --- |
| **B** | Bordbuch öffnen oder schließen |
| **P** | Laderaumplaner öffnen, auch auf der Startseite. In der Tankeransicht öffnet sich die Tankplanung. Fehlen Verkaufstanks, erscheint zuerst das Profil. |
| **R** | Live-Aufnahme starten oder stoppen |
| **M** | Während der Aufnahme eine Marke setzen |
| **Leertaste** | Wiedergabe pausieren oder fortsetzen |
| **←** und **→** | Auf der Wiedergabezeitleiste zehn Sekunden zurück oder vor |
| **1** bis **8** | Sichtbares Kapitel aufrufen |
| **F11** | Zwischen Fenster und Vollbild wechseln |
| **Esc** | Offene Ansicht wie Bordbuch oder Archivliste verlassen. Im Hauptfenster erst Vollbild verlassen, im Fenstermodus die App schließen. |

Klicke in der Wiedergabe auf **1×**, um auf **4×**, **16×**, **32×** und wieder **1×** zu wechseln. Die Zeitleiste ist anklickbar.

## Startoptionen

Führe die Befehle im Flugdeck-Ordner aus. Es kann nur eine Instanz gleichzeitig laufen.

| Befehl | Ergebnis |
| --- | --- |
| `./anzeige` | Auswahl **Live** oder **Archiv** |
| `./anzeige --live` | Direkt zur Verbindung |
| `./anzeige --archiv` | Liste der Aufnahmen. `--replay` führt zur gleichen Liste. |
| `./anzeige --frame 1500` | Nach der Auswahl einer Aufnahme zur angegebenen Meldung springen |
| `./anzeige --monitor HDMI-1 --fenster` | Auf dem angegebenen Ausgang im Fenster starten |
| `./anzeige --live --port 2942` | Port für die Verbindung vorgeben |
| `./anzeige --version` | Installierte Version im Terminal anzeigen |

## Version und Neustart

Klicke auf die Versionsnummer. Hier siehst du die Laufzeit der App und findest **Jetzt prüfen** und **Neustart**. Alle 15 Sekunden vergleicht Flugdeck die laufende Version mit den Dateien im lokalen Projektordner. **Update** kann auch bei geändertem Code derselben Version erscheinen. Der Vergleich ruft keine GitHub-Releases ab und lädt keine Dateien herunter.

Stoppe eine laufende Aufnahme und warte, bis sie gespeichert ist. **Neustart** beendet die Live-Sitzung samt ihrer vorübergehenden Bilanz und öffnet die Startauswahl. Startmonitor, Fenstermodus und ein vorgegebener Port bleiben erhalten.

---

[Anwenderhandbuch](https://github.com/Talaren/Flugdeck/wiki/Home) · [Flug, Landung und Diagnose](https://github.com/Talaren/Flugdeck/wiki/Fluginstrumente)
