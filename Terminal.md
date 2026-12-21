Der Terminal-Recorder ist eine Alternative für einen reinen Telemetriemitschnitt. Wenn du auch Ladepläne, Tankstände und deine Eingaben im [Flugarchiv](https://github.com/Talaren/Flugdeck/wiki/Flugarchiv) sehen möchtest, starte die Aufnahme über **Live → Aufnahme starten** in der App.

Beide Wege nutzen denselben Speicherort und dieselbe Aufnahmesperre. Es kann nur eine Aufnahme gleichzeitig laufen.

## Verbindung prüfen und Aufnahme starten

Richte [Live im Spiel](https://github.com/Talaren/Flugdeck/wiki/Live-und-KeePassXC) ein und lade ins Universum. Öffne im Flugdeck-Ordner ein Terminal.

```bash
./flug probe
./flug start
```

`probe` prüft Spielzweig und TCP-Verbindung zum lokalen Spiel. Die Anmeldung erfolgt erst beim Start. Verwende die verdeckte Eingabe für die Telemetrie-Passphrase. Gib sie nie als Kommandozeilenargument ein.

Du kannst statt `./flug start` eine dieser Varianten wählen.

| Befehl | Zugang |
| --- | --- |
| `./flug start --dialog` | Verdeckter KDE-Passwortdialog |
| `./flug start --keepassxc` | Vorhandenen freigegebenen Eintrag aus KeePassXC lesen |
| `./flug start --keepassxc-freigabe` | Bei Bedarf die Freigabe für diesen Eintrag anfordern |

Bei einem anderen Port ergänze `--port` mit der Portnummer bei `probe` und `start`. Der Terminal-Recorder schreibt keine Zugangsdaten in KeePassXC.

Starte möglichst vor der Auftragsannahme. Die Meldung „Aufzeichnung läuft, du kannst den Auftrag annehmen“ erscheint nach drei fortschreitenden Meldungen mit aktiver Spielfigur und ohne verfolgten Auftrag. Wenn du schon einen Auftrag verfolgst, prüfe den Empfang über den Status.

## Marken setzen und beenden

Lass das erste Terminal offen. Öffne ein zweites im selben Ordner und prüfe mit `./flug status` die Zähler. Setze Marken jeweils im passenden Moment, etwa `./flug mark anflug` oder `./flug mark teilabgabe`. Mit `./flug mark --help` siehst du die verfügbaren Namen.

Warte die letzte Zahlung ab. Verwende **einen** der folgenden Befehle.

| Befehl | Bedeutung |
| --- | --- |
| `./flug stop abschluss` | Aufnahme mit Abschlussmarke beenden |
| `./flug stop abbruch` | Aufnahme mit Abbruchmarke beenden |
| `./flug stop` | Aufnahme ohne Wertung beenden |

Auch **Strg+C** im laufenden Terminal-Recorder beendet ihn ohne Wertung. Der Stoppbefehl wirkt ebenso auf eine laufende Aufnahme in der grafischen App. Warte die Bestätigung ab, bevor du den Flug im Archiv öffnest.

---

[Anwenderhandbuch](https://github.com/Talaren/Flugdeck/wiki/Home) · [Aufnahme und Wiedergabe](https://github.com/Talaren/Flugdeck/wiki/Flugarchiv) · [Fehlerhilfe](https://github.com/Talaren/Flugdeck/wiki/Fehlerhilfe)
