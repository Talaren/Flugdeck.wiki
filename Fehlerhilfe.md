## Das Fenster öffnet sich nicht

Starte im Flugdeck-Ordner `./anzeige --version` und dann `./anzeige` in einem Terminal, damit du die Meldung lesen kannst.

| Meldung oder Beobachtung | Nächster Schritt |
| --- | --- |
| **Zielmonitor fehlt oder ist ein Widescreen** | Mit `xrandr --query` einen verbundenen Bildschirm mit höchstens 2:1 wählen. Beispiel mit passendem Namen anpassen und `./anzeige --monitor HDMI-1 --fenster` ausführen. |
| **Flugdeck läuft bereits** | Zum vorhandenen Fenster wechseln. Die App erlaubt eine Instanz. |
| `.venv/bin/python` oder Python-Modul fehlt | [Installation](https://github.com/Talaren/Flugdeck/wiki/Installation) prüfen. Die virtuelle Umgebung muss die Systempakete für PySide6 und Protobuf sehen. |
| Qt meldet ein Problem mit `xcb` | Prüfe die grafische Sitzung, X11 oder XWayland und das XCB-Plattformmodul deiner Qt-Installation. |
| App schließt beim Verschieben | Mit **F11** ins Fenster wechseln und an der freien Kopfzeile ziehen. **Esc** im Fenstermodus schließt die App. |

## Live verbindet sich nicht

1. Lade ins Universum und prüfe [Game Telemetry und Local Only](https://github.com/Talaren/Flugdeck/wiki/Live-und-KeePassXC).
2. Prüfe in `recorder.py` den Pfad `LIVE` und im Spielordner die Datei `build_manifest.id`. Flugdeck v1.8.4 erwartet `sc-alpha-5.0.0`.
3. Führe im Flugdeck-Ordner `./flug probe` aus. Das prüft Spielzweig und lokale Erreichbarkeit ohne Anmeldung. Bei „Authentifizierung noch offen“ ist der Dienst erreichbar. Teste als Nächstes die Passphrase mit **Live**.
4. Standard ist Port `2942`. Den Spielwert liest Flugdeck aus `grpc.client.server.port` in `USER.cfg`. Bei einem abweichenden Port kannst du ihn für Test und Start ausdrücklich angeben, zum Beispiel `./flug probe --port 2943` und `./anzeige --live --port 2943`. Verwende den tatsächlich eingestellten Port.
5. Bei einer Warnung zur Bindung an Loopback stelle im Spiel **Local Services Access** auf **Local Only** und wiederhole den Test.

### KeePassXC speichert, fragt aber beim Lesen nicht nach

Entsperre die Datenbank und kontrolliere, ob KeePassXC den Secret Service bereitstellt und die richtige Standardgruppe freigegeben ist. Wähle im Flugdeck **Freigabe anfragen** oder **KeePassXC prüfen**. Prüfe bei mehreren Treffern, welcher Eintrag zur Anwendung und zum aktuellen Port gehört. Flugdeck wählt bei Mehrdeutigkeit keinen Eintrag aus.

Du kannst mit abgewählter Speicherung und der Telemetrie-Passphrase manuell weiterfliegen. [Anmeldung und Freigabe](https://github.com/Talaren/Flugdeck/wiki/Live-und-KeePassXC)

## Es fehlen Werte oder sie wirken falsch

| Problem | Prüfen |
| --- | --- |
| **Server-FPS fehlen** | Im Spiel **Game Telemetry Debug Info** einschalten. Die Serverstatistik kann später beginnen. In alten Aufnahmen lassen sich fehlende Werte nicht nachholen. |
| **Alle Anzeigen verschwinden kurz** | Bleiben neue Daten länger als eine Sekunde aus, blendet Flugdeck alte Werte aus. Ein eingefrorener Spielclient kann auch den Datenstrom anhalten. Prüfe später die Lücke im Archiv. |
| **Radarhöhe springt am Hangartor** | Die erfasste Fläche kann wechseln. Beachte [Bodenabstand und Vertikaltempo](https://github.com/Talaren/Flugdeck/wiki/Fluginstrumente). |
| **Falsches Schiff oder Restlicht fehlt** | Noch einmal den Pilotensitz belegen oder das [Profil](https://github.com/Talaren/Flugdeck/wiki/Schiffsprofile) auswählen. Für die automatische Erkennung den Verstärker im Cockpit einmal aktivieren. |
| **SCU-Projekt nicht verfügbar** | Planerordner, `FLUGDECK_PLANER`, Katalog, Einbettungsschnittstelle und Qt WebEngine prüfen. Flugdeck nach einer Pfadänderung neu starten. |
| **Lieferung bleibt offen** | Auftragsverfolgung, übernommene Zielzeilen und Ware prüfen. Fehlende Mengen mit [Eintragen oder Korrigieren](https://github.com/Talaren/Flugdeck/wiki/Fracht) nachführen. |
| **Tankstand stimmt nach erneutem Andocken nicht** | Unter [Tanker](https://github.com/Talaren/Flugdeck/wiki/Tanker) jede als **prüfen** markierte Abgabe klären. Nach einer Unterbrechung beide Bestände am Terminal abgleichen. |
| **Stundenwert und Kontoverlauf unterscheiden sich** | Prüfe den gewählten Zeitraum, ausgeklammerte Buchungen, Datenlücken und die letzte Abbuchung im [Bordbuch](https://github.com/Talaren/Flugdeck/wiki/Bordbuch). |

## Der Flug fehlt im Archiv

Prüfe, ob **REC** tatsächlich sichtbar war. Die Live-Bilanz allein erzeugt keine Datei. Warte nach **Aufnahme stoppen** auf den Abschluss. Ein laufender Terminal-Recorder und die grafische Aufnahme teilen sich die Aufnahmesperre. Prüfe mit `./flug status` den Zustand und bei Schreibfehlern freien Speicher und Schreibrechte unter `privat/`.

Für spätere Planvergleiche starte die Aufnahme in der grafischen App und bestätige den Entwurf mit **Plan übernehmen**. Der [Terminal-Recorder](https://github.com/Talaren/Flugdeck/wiki/Terminal) kennt diese Eingaben nicht.

---

[Anwenderhandbuch](https://github.com/Talaren/Flugdeck/wiki/Home) · [Installation unter Linux](https://github.com/Talaren/Flugdeck/wiki/Installation) · [Aufnahme und Wiedergabe](https://github.com/Talaren/Flugdeck/wiki/Flugarchiv) · [Daten und Sicherung](https://github.com/Talaren/Flugdeck/wiki/Datenschutz)
