# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Was das Repo ist

Dieser Ordner ist das Sketchbook der Arduino IDE (`directories.user` in `~/.arduinoIDE/arduino-cli.yaml` zeigt hierher). Er enthält Übungen aus der Berufsschule, das Projekt Laptop-Kühlung und die Planung der Projektarbeit LF07 (Handheld). Die Projektliste und alle Details zum Betrieb stehen in `README.md`. Doku und Kommentare sind deutsch, Commit-Nachrichten englisch.

- Jeder Ordner mit einer `.ino` ist ein Sketch. Ordnername und `.ino`-Name müssen gleich sein, sonst öffnet die IDE den Sketch nicht. Beim Umbenennen immer beides ändern und die Pfade im `README.md` mitziehen.
- `libraries/` ist der Bibliotheksordner des Sketchbooks und per `.gitignore` ausgeschlossen. Benötigte Bibliotheken und Versionen stehen im `README.md`.
- `**/secrets.h` ist ignoriert, Vorlagen heißen `secrets.example.h`. Beim Verschieben von Ordnern liegen ignorierte Dateien (`secrets.h`, `__pycache__`) nicht in Git und müssen von Hand mit.
- Neues Projekt: Zeile in der Projekttabelle im `README.md` ergänzen (Spalte "Doku" verlinkt die Doku, sonst `–`).
- Dokus der Übungsprojekte liegen gesammelt in `Dokus/<Projekt>/Doku.md`, Grafiken als SVG in `Dokus/<Projekt>/grafiken/`. Fotos bleiben im Projektordner und werden von dort verlinkt (`../../<Projekt>/...`), nicht kopiert. Die Laptop-Kühlung ist in ihren eigenen `README.md` dokumentiert, der Handheld in `Projektarbeit/Handheld/`.

## Bauen und prüfen

Es gibt keine Tests. Geprüft wird durch Kompilieren. Das `arduino-cli` liegt bei der IDE und wird nicht über PATH gefunden. Mit der Konfiguration der IDE aufrufen, damit Sketchbook und `libraries/` stimmen:

```bash
CLI="$LOCALAPPDATA/Programs/Arduino IDE/resources/app/lib/backend/resources/arduino-cli.exe"
"$CLI" compile --config-file "$USERPROFILE/.arduinoIDE/arduino-cli.yaml" --fqbn arduino:avr:uno LaptopKuehlung/Sensor
"$CLI" upload  --config-file "$USERPROFILE/.arduinoIDE/arduino-cli.yaml" --fqbn arduino:avr:uno -p COM7 LaptopKuehlung/Sensor
```

Alle Sketche im Repo sind für den Arduino Uno (`arduino:avr:uno`). Der Uno hat 2 KB RAM: Strings im Sketch stehen deshalb in `F("...")`, und neue Puffer kosten schnell den Rest des Speichers. Die Ausgabe von `compile` zeigt den belegten RAM.

Bridge (Python 3.11, Windows):

```bash
python -m pip install --user -r LaptopKuehlung/Bridge/requirements.txt
python -m py_compile LaptopKuehlung/Bridge/bridge.py     # Syntaxprüfung
docker compose -f LaptopKuehlung/Bridge/docker-compose.yml up -d
python LaptopKuehlung/Bridge/bridge.py --sensor COM7 --luefter COM3 --debug
```

Ein COM-Port kann nur von einem Programm offen sein: Serial Monitor oder Upload und Bridge schließen sich gegenseitig aus.

## Laptop-Kühlung: Aufbau

Drei Teile, die nur über die Bridge miteinander reden. Zwischen den Unos gibt es keine Kabel und kein WLAN:

- `LaptopKuehlung/Sensor/Sensor.ino`: DHT22 und LED-Ampel, sendet Messwerte per USB.
- `LaptopKuehlung/Luefter/Luefter.ino`: Relais und Lüfter, regelt mit Hysterese und Fail-safe.
- `LaptopKuehlung/Bridge/bridge.py`: Je Uno ein Thread (`UnoPort`) liest den COM-Port. `Bridge` publiziert nach MQTT (Mosquitto in Docker) und leitet `laptop/temperatur` vom Broker an den Lüfter-Uno weiter.

Das USB-Protokoll ist dreimal implementiert: in `bridge.py` (`checksum`, `build_frame`, `parse_frame`) und als eigene Kopie in beiden Sketchen (`checksum`, `buildFrame`, `parseFrame`). Rahmenformat `@TYP|NR|key=wert&...*XX` mit XOR-Prüfsumme. Wer Rahmentypen, Felder oder Prüfsumme ändert, muss alle drei Stellen und die Tabellen im `README.md` anpassen.

Weitere Kopplungen, die man leicht übersieht:

- Log-Zeilen haben in allen drei Teilen dasselbe Format `zeit_ms;geraet;level;ereignis;key=wert,...`. Die Bridge parst die Log-Zeilen der Unos (`parse_log_line`) und schreibt alles nach `LaptopKuehlung/Bridge/logs/*.csv`.
- Die Rolle eines Ports legen `--sensor`/`--luefter` fest. Die Bridge vergleicht sie mit dem Feld `geraet` der Log-Zeilen und meldet `falscher_uno`, wenn die Ports vertauscht sind. Der Sketch-Name spielt dabei keine Rolle.
- MQTT-Topics haben das Präfix `PREFIX = "laptop/"` in `bridge.py`.
- Schwellen und Zeiten (z. B. `TEMP_ON`, `TEMP_OFF`, `FAN_ACTIVE_LOW`) stehen oben in den Sketchen unter "Einstellungen".
- `docker-compose.yml` setzt `name: laptopkuehlung_bridge` fest, damit der Compose-Projektname nicht vom Ordnernamen abhängt. Der Container heißt `laptopkuehlung-mosquitto`.

## Projektarbeit Handheld

`Projektarbeit/Handheld/` enthält bisher nur Planung, noch keinen Code: `README.md` (Projektplan mit Stückliste, Bestellliste, Pinbelegung, geplanter Dateiaufteilung und Tests), `Vorueberlegungen.md` (Abgabe an die Schule) und `Projektvorschlaege.md` (veraltet). Zielboard ist ein ESP32, nicht der Uno. Der Sketch soll später als `Projektarbeit/Handheld/Handheld.ino` dort liegen. Preise und Teile in Plan und Vorüberlegungen hängen zusammen: Bei Änderungen beide Dateien anpassen und Summen nachrechnen.
