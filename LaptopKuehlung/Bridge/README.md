# Bridge der Laptop-Kühlung

Verbindet die beiden Unos mit dem MQTT-Broker. Die Unos haben kein WLAN, die Brücke läuft deshalb auf dem Laptop.

Überblick über das ganze Projekt: [Laptop-Kühlung im Haupt-README](../../README.md#laptop-kühlung).

```
Sensor-Uno (COM7) ─USB─► bridge.py ◄─MQTT─► Mosquitto ◄─MQTT─► bridge.py ─USB─► Lüfter-Uno (COM3)
```

## Voraussetzungen

- Python 3.11 und `python -m pip install --user -r requirements.txt`
- Docker Desktop

## Start

Im Ordner `LaptopKuehlung/Bridge`:

```bash
docker compose up -d
```

```bash
python bridge.py
```

Arduino IDE bzw. Serial Monitor vorher schließen, sonst sind die Ports belegt. Beenden mit Strg+C, Broker stoppen mit `docker compose down`.

| Option | Standard |
|---|---|
| `--sensor` | `COM7` (`none` = ohne Sensor-Uno) |
| `--luefter` | `COM3` (`none` = ohne Lüfter-Uno) |
| `--broker` / `--port` | `127.0.0.1` / `1883` |
| `--logdir` | `logs` neben `bridge.py` |
| `--debug` | Schalter, standardmäßig aus. DEBUG-Zeilen (rohe Rahmen) stehen immer in der CSV, `--debug` zeigt sie zusätzlich auf der Konsole |

## Ablauf pro Messung

1. Der Sensor-Uno schickt einen Datenrahmen `@D` mit Temperatur und ggf. Luftfeuchte.
2. Die Brücke publiziert `laptop/luftfeuchte` (falls vorhanden), `laptop/temperatur` und, falls noch nicht gesetzt, `laptop/sensor/status` = `ok`, jeweils mit QoS 1 und retained.
3. Erst wenn der Broker alles innerhalb von 0,5 s bestätigt hat, bekommt der Sensor-Uno `@A`. Sonst (auch bei Zeitüberschreitung) `@N` mit `grund=mqtt_offline`.
4. Die Brücke empfängt `laptop/temperatur` wieder vom Broker und schickt `@T` (mit `hum`, wenn bekannt) an den Lüfter-Uno. Retained Temperaturwerte vom Broker werden verworfen, damit der Lüfter keinen alten Wert für aktuell hält.
5. Außerdem leitet sie `laptop/sensor/status` als `@S` und `laptop/luefter/set` als `@C` an den Lüfter-Uno weiter.

## Start-Diagnose

Die Brücke loggt beim Start WLAN (verbunden und sichtbare Netze, nur unter Windows), alle COM-Ports und ob der Broker erreichbar ist. Ist der Broker nach **2 Versuchen** nicht erreichbar, beendet sie sich mit Exit-Code 2. Ein belegter oder fehlender COM-Port wird alle 5 s neu versucht.

## MQTT-Topics

| Topic | Inhalt |
|---|---|
| `laptop/temperatur`, `laptop/luftfeuchte` | Messwerte (retained) |
| `laptop/sensor/status` | `ok`, `error`, `offline` |
| `laptop/luefter/set` | Befehl `ON`, `OFF`, `AUTO` |
| `laptop/luefter/status`, `/mode`, `/failsafe` | Zustand des Lüfters |
| `laptop/sensor/stats`, `laptop/luefter/stats` | Zusammenfassung, jede Minute |
| `laptop/bridge/status` | `online` / `offline` |
| `laptop/log` | jede Log-Zeile als JSON |

## Logs

Konsole und `logs/laptopkuehlung_<datum>.csv` (Ordner per `--logdir` änderbar) mit den Spalten `datum;zeit_ms;geraet;level;ereignis;details`.

## Testen ohne Sensor

```bash
docker exec laptopkuehlung-mosquitto mosquitto_pub -t laptop/temperatur -m 27.5
```

```bash
docker exec laptopkuehlung-mosquitto mosquitto_sub -t "laptop/#" -v
```
