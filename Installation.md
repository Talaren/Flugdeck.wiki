Du kannst das Archiv und den Laderaumplaner ohne laufendes Spiel benutzen. Für **Live** brauchst du Star Citizen auf demselben Linux-Rechner.

## 1. Voraussetzungen prüfen

Dieses Handbuch beschreibt den Linux-Release-Kandidaten **v1.8.4**. Die Anleitung setzt eine entpackte Arbeitskopie von Flugdeck voraus. Das Handbuch kann bereits verfügbar sein, bevor die Programmdateien veröffentlicht sind.

| Bestandteil | Getesteter Stand und Zweck |
| --- | --- |
| Desktop | Linux x86-64 mit X11 oder XWayland und Qt-Plattformmodul XCB |
| Python | Python 3.14.10 mit `venv` und `pip` |
| Python-Systempakete | PySide6 6.12.1 und Protobuf 7.37.0 für die Anzeige |
| Virtuelle Umgebung | `requirements.txt` ergänzt grpcio 1.86.1 und typing-extensions 4.16.0 |
| Optional für die Planung | Qt WebEngine für PySide6 und ein kompatibler SCU-Laderaum-Planer |
| Optional für gespeicherte Zugänge | KeePassXC mit Secret Service, PyGObject und libsecret |

Installiere die Systempakete für dieselbe Python-Version wie die virtuelle Umgebung. Die Paketnamen hängen von deiner Distribution ab. Die beiden Einträge in `requirements.txt` allein reichen für die grafische Anzeige nicht aus.

## 2. Flugdeck einrichten

Öffne ein Terminal im Ordner, der den Unterordner `Flugdeck` enthält.

```bash
umask 077
cd Flugdeck
python3.14 -m venv --system-site-packages .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -c 'from PySide6 import QtWidgets; import google.protobuf, grpc'
./anzeige --version
```

Beim Importtest bedeutet eine leere Ausgabe Erfolg. Danach sollte `Flugdeck v1.8.4` erscheinen. Die Startskripte verwenden die Umgebung `.venv` direkt.

## 3. Bildschirm auswählen

```bash
xrandr --query
./anzeige
```

Die Vorgabe ist `DP-1`. Gibt es den Ausgang bei dir nicht, ersetze im folgenden Beispiel `HDMI-1` durch den Namen eines verbundenen Bildschirms. Achte auf Groß- und Kleinschreibung.

```bash
./anzeige --monitor HDMI-1 --fenster
```

Beim Start darf der gewählte Bildschirm höchstens doppelt so breit wie hoch sein. 1920 × 1080 passt, 3440 × 1440 überschreitet die Grenze. Das gilt auch mit `--fenster`. Nach dem Start kannst du das Fenster an der freien Kopfleiste oder am Hintergrund der Startseite auf einen anderen Bildschirm ziehen. **F11** wechselt dort ins Vollbild.

**Live** und **Archiv** erscheinen zur Auswahl. Ein leeres Archiv ist bei einer neuen Installation normal.

## 4. Optional den Planer anbinden

Flugdeck verwendet den lokalen [SCU-Laderaum-Planer](https://github.com/Talaren/scu-laderaum-planer) mit seinem Schiffskatalog und Rechenkern. Für v1.8.4 ist der Integrationsstand `0.1.5-rc.1` (Commit `c4785f3`) vorgesehen. Die frühere Webversion 0.1.4 reicht für die Einbettung nicht aus. Prüfe, ob deine Arbeitskopie bereits die Einbettungsschnittstelle, `index.html` und `data/ship-catalog.js` enthält.

```text
Projekte/
├── Flugdeck/
│   └── anzeige
└── scu-laderaum-planer/
    ├── index.html
    └── data/ship-catalog.js
```

Bei anderer Ablage kannst du den Projektordner für einen Start ausdrücklich angeben. Ersetze den Beispielpfad durch deinen absoluten Pfad.

```bash
FLUGDECK_PLANER="/pfad/zum/scu-laderaum-planer" ./anzeige
```

Drücke auf der Startseite **P**. Wenn sich der Laderaumplaner öffnet, kannst du bereits einen Flug planen. Ohne diesen Zusatz kannst du weiterhin fliegen, aufzeichnen und das Bordbuch verwenden.

## 5. Spielpfad für Live prüfen

Öffne `recorder.py`. Die Konstante `LIVE` muss auf den Ordner mit `build_manifest.id` zeigen. Voreingestellt ist

```text
/games/lug/star-citizen/drive_c/Program Files/Roberts Space Industries/StarCitizen/LIVE
```

Passe bei Bedarf nur den Pfad in `LIVE = Path("…")` an. Flugdeck prüft den Spielzweig `sc-alpha-5.0.0`. Bei einem anderen Zweig brauchst du eine dazu passende Flugdeck-Version. Der Deskriptor des SDK `sc-5.0.4` ist im Projekt enthalten.

Richte jetzt die [Telemetrie im Spiel](https://github.com/Talaren/Flugdeck/wiki/Live-und-KeePassXC) ein.

---

[Anwenderhandbuch](https://github.com/Talaren/Flugdeck/wiki/Home) · [Live und KeePassXC](https://github.com/Talaren/Flugdeck/wiki/Live-und-KeePassXC) · [Fehlerhilfe](https://github.com/Talaren/Flugdeck/wiki/Fehlerhilfe)
