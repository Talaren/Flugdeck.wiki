## Star Citizen vorbereiten

Starte das Spiel und lade ins Universum. Öffne **Options → Comms, FOIP, VR & Head Tracking** und scrolle zum Bereich für die Telemetrie.

| Spieleinstellung | Wert | Wofür? |
| --- | --- | --- |
| Game Telemetry | **Yes** | Stellt die Messwerte bereit |
| Local Services Access | **Local Only** | Begrenzt die Verbindung auf diesen Rechner |
| Game Telemetry Debug Info | Optional **Yes** | Ergänzt Server-FPS, Client-FPS, Ping und Paketverlust |
| Game Telemetry Actions | Kann ausgeschaltet bleiben | Flugdeck liest den Datenstrom und sendet keine Spielbefehle |

Halte die **Game Telemetry Passphrase** aus dem Spiel bereit. Dein RSI-Passwort und das Masterpasswort von KeePassXC gehören niemals ins Flugdeck.

## Einmalig verbinden

1. Starte `./anzeige` und wähle **Live**. Mit `./anzeige --live` öffnest du die Verbindung direkt.
2. Falls bereits ein freigegebener Eintrag existiert, verwendet ihn Flugdeck automatisch. Andernfalls gib die Telemetrie-Passphrase in das verdeckte Feld ein.
3. Für eine einmalige Eingabe entferne den voreingestellten Haken bei **In KeePassXC speichern oder aktualisieren**. Ein vorhandener Eintrag bleibt erhalten.
4. Wähle **Verbinden**. Sobald die ersten gültigen Daten eintreffen, läuft die Uhr unter **LIVE**. Öffne mit **B** die Live-Bilanz. Die Aufnahme startest du separat.

## Passphrase in KeePassXC speichern

Aktiviere in KeePassXC die Secret-Service-Integration, wähle die freigegebene Standardgruppe und entsperre die Datenbank. Die D-Bus-Dienste von KeePassXC und Secret Service müssen zur selben Instanz gehören.

Lasse beim Verbinden den Haken gesetzt. Erst nach gültigen Spieldaten speichert Flugdeck den Eintrag **Flugdeck · Star Citizen Game Telemetry**. Die Zuordnung berücksichtigt Anwendung, Dienst, Host und Port. Bei mehreren passenden Einträgen bricht die Suche ab.

| Was passiert? | So gehst du vor |
| --- | --- |
| Speichern hat funktioniert, Lesen wird abgelehnt | Datenbank entsperren. Im Anmeldedialog **Freigabe anfragen** oder **KeePassXC prüfen** wählen. Die Freigabe für diesen Eintrag in KeePassXC bestätigen. |
| Live läuft, Speichern ist fehlgeschlagen | In KeePassXC die Freigabe prüfen und **Erneut speichern** wählen. Die Verbindung bleibt bestehen. |
| Das Spiel weist die Passphrase zurück | **Erneut verbinden** wählen und die aktuelle Passphrase eingeben oder den korrigierten Eintrag mit **KeePassXC prüfen** laden. |
| Der Zugriff bleibt gesperrt | Manuell verbinden und das Speichern abwählen. Die [Fehlerhilfe](https://github.com/Talaren/Flugdeck/wiki/Fehlerhilfe) erklärt die weiteren Prüfungen. |

## Verbindung beenden

Bei kurzen Aussetzern versucht Flugdeck die Verbindung erneut und behält die Live-Bilanz. Nach einer Sekunde ohne neue Daten blendet es veraltete Messwerte aus. Für diese Wiederverbindungen hält es die Passphrase im Arbeitsspeicher.

Warte bei laufender Aufnahme erst **Aufnahme stoppen** und das Speichern ab. **Trennen** beendet die Sitzung und öffnet die Startauswahl. Ein Eintrag in KeePassXC bleibt für den nächsten Start bestehen.

[Telemetrie-Einstellungen im CIG-SDK](https://github.com/cig-oss/starcitizen-sdk/blob/sc-5.0.4/docs/telemetry-service.md)

---

[Anwenderhandbuch](https://github.com/Talaren/Flugdeck/wiki/Home) · [Fenster, Tasten und Neustart](https://github.com/Talaren/Flugdeck/wiki/Bedienung) · [Aufnahme und Wiedergabe](https://github.com/Talaren/Flugdeck/wiki/Flugarchiv)
