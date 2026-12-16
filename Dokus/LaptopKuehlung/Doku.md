# Laptop-Kühlung

Der Sensor-Uno misst Temperatur und Luftfeuchte. Der Lüfter-Uno schaltet einen 12-V-Lüfter. Beide Unos hängen per USB am Laptop. Die Python-Brücke (`bridge.py`) verbindet sie über den MQTT-Broker Mosquitto. Zwischen den Unos gibt es kein Kabel.

Verdrahtung, MQTT-Topics, Starten und Logging stehen im [Haupt-README → Laptop-Kühlung](../../README.md#laptop-kühlung).

## Systemübersicht

![Systemübersicht: Sensor-Uno und Lüfter-Uno per USB am Laptop, dort bridge.py und Mosquitto](grafiken/system.svg)

## Ablauf einer Messung

![Ablauf einer Messung als Sequenzdiagramm](grafiken/ablauf.svg)

1. Der Sensor-Uno schickt einen Datenrahmen `@D` mit Temperatur und, falls vorhanden, Luftfeuchte per USB an die Brücke.
2. Die Brücke publiziert Luftfeuchte, ggf. den Sensorstatus und `laptop/temperatur` mit QoS 1 und retained. Erst wenn der Broker alles bestätigt hat, bekommt der Sensor-Uno `@A`; bei einem Fehler oder ohne Bestätigung (je Publish bis 0,5 s) bekommt er `@N` (`grund=mqtt_offline`). Der Sensor wartet höchstens 1 s, danach zählt es als Timeout.
3. Die Brücke empfängt `laptop/temperatur` vom Broker und schickt `@T` an den Lüfter-Uno. Retained Werte (z. B. beim Start der Brücke) gibt sie nicht weiter.
4. Der Lüfter-Uno bestätigt mit `@A`, regelt den Lüfter und meldet seinen Zustand mit `@S` (`fan`, `mode`, `failsafe`) bei Änderung, nach dem Hallo der Brücke und nach jedem Befehl. Die Brücke publiziert das nach `laptop/luefter/...`.

## Sensor

![Sensor-Uno: DHT22 und LED-Ampel auf dem Steckbrett](bilder/sensor.jpeg)

![Schaltplan Sensor-Uno: DHT22 an 5V, D2 und GND, LEDs grün/gelb/rot an D11/D12/D13 über je 220 Ω nach GND](grafiken/schaltung-sensor.svg)

Der Sensor-Uno liest alle 5 s einen DHT22 an D2 aus und schickt das Ergebnis als `@D` an die Brücke. Die LED-Ampel zeigt grün bis 25,0 °C, gelb über 25,0 °C und rot über 26,0 °C; bei einem Sensorfehler blinkt rot und der Uno sendet `@S` mit `sensor=error`. Bleibt die Bestätigung zweimal in Folge aus (Timeout 1 s oder `@N`), sendet er bis zum nächsten Reset nicht mehr; Messung und Ampel laufen weiter.

Sketch: [Sensor.ino](../../LaptopKuehlung/Sensor/Sensor.ino) · Details: [Sensor-README](../../LaptopKuehlung/Sensor/README.md) · [Verdrahtung](../../README.md#verdrahtung)

## Lüfter

![Lüfter-Uno: Relais-Modul und 12-V-Lüfter](bilder/luefter.jpeg)

![Schaltplan Lüfter-Uno: Relais-Modul an 5V, D3 und GND, 12-V-Lüfter über COM/NO an eigenem 12-V-Netzteil](grafiken/schaltung-luefter.svg)

Der Lüfter-Uno schaltet über ein Relais an D3 den 12-V-Lüfter. Im Modus `AUTO` (nach dem Start) geht der Lüfter ab 23,0 °C (`TEMP_ON`) an und unter 22,0 °C (`TEMP_OFF`) aus; dazwischen bleibt der Zustand. Mit `laptop/luefter/set` lässt sich der Modus auf `ON`, `OFF` oder `AUTO` stellen.

Der Fail-safe gilt nur im Modus `AUTO`: Ist der Sensorstatus `error` oder `offline` (Sensor-Port weg, das meldet die Brücke) oder kommt 60 s lang keine Temperatur, geht der Lüfter an. In den Modi `ON` und `OFF` gilt immer der manuelle Befehl.

![Hysterese des Lüfters im Modus AUTO](grafiken/hysterese.svg)

Sketch: [Luefter.ino](../../LaptopKuehlung/Luefter/Luefter.ino) · Details: [Lüfter-README](../../LaptopKuehlung/Luefter/README.md) · [Verdrahtung](../../README.md#verdrahtung)

## Brücke

Die Brücke `bridge.py` läuft auf dem Laptop, liest beide USB-Ports (Standard: Sensor COM7, Lüfter COM3) und spricht mit Mosquitto, der in Docker unter 127.0.0.1:1883 läuft. Sie leitet außerdem `laptop/sensor/status` als `@S` und `laptop/luefter/set` als `@C` an den Lüfter-Uno weiter. Ist der Broker beim Start nach 2 Versuchen nicht erreichbar, beendet sie sich; einen belegten COM-Port versucht sie alle 5 s erneut. Alle Log-Zeilen landen in einer CSV-Datei, auf der Konsole (DEBUG-Zeilen nur mit `--debug`) und bei bestehender MQTT-Verbindung unter `laptop/log`.

Skript: [bridge.py](../../LaptopKuehlung/Bridge/bridge.py) · Details: [Bridge-README](../../LaptopKuehlung/Bridge/README.md) · [MQTT-Topics](../../README.md#mqtt-topics) · [Starten](../../README.md#starten) · [Logging](../../README.md#logging)
