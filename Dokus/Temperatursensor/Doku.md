# Temperatursensor

Ein DHT11 misst die Temperatur. Drei LEDs zeigen sie als Ampel an. Zusätzlich gibt der Sketch den Wert etwa alle 500 ms im Serial Monitor aus (9600 Baud; neu gemessen wird laut Adafruit-Bibliothek höchstens alle 2 s, dazwischen wiederholt sich der letzte Wert), z. B. „Temperatur: 24.00 °C“.

![Aufbau: DHT11 und Ampel-LEDs auf dem Steckbrett](../../Temperatursensor/WhatsApp%20Image%202026-09-23%20at%2011.02.36.jpeg)

## Schaltung

![Schaltung: DHT11 an D2, LEDs an D11, D12 und D13](grafiken/schaltung.svg)

| Pin am Uno | Bauteil |
|---|---|
| 5V | DHT11 VCC |
| D2 | DHT11 DATA (Modul mit eingebautem Pull-up; nackter 4-Pin-Sensor: zusätzlich 10 kΩ von DATA nach 5V) |
| GND | DHT11 GND, LEDs |
| D11 | LED grün (OK), über Vorwiderstand |
| D12 | LED gelb (Warnung), über Vorwiderstand |
| D13 | LED rot (zu warm), über Vorwiderstand |

## Ampel-Schwellen

![Ampel-Schwellen: grün bis 25,0 °C, gelb bis 26,0 °C, rot darüber](grafiken/ampel.svg)

| Temperatur | LED |
|---|---|
| bis 25,0 °C | grün (D11) |
| über 25,0 °C (`warnTemp`) bis 26,0 °C (`badTemp`) | gelb (D12) |
| über 26,0 °C (`badTemp`) | rot (D13) |

Die Werte stehen oben im Sketch: `warnTemp = 25.0`, `badTemp = 26.0`. Viele DHT11 liefern nur ganze Grad; dann heißt das praktisch: 25 °C grün, 26 °C gelb, ab 27 °C rot.

## Einschränkung

Ein Sensorfehler wird nicht abgefangen. `readTemperature()` liefert dann „nan“. Der Serial Monitor zeigt „nan“, und die grüne LED leuchtet, als wäre alles in Ordnung. Grund: Vergleiche mit „nan“ sind immer falsch, deshalb landet der Sketch im `else`-Zweig.

**Lösung:** Den Messwert mit `isnan(currentTemp)` prüfen und einen Fehler anzeigen, z. B. mit blinkender roter LED wie beim [Sensor der Laptop-Kühlung](../../LaptopKuehlung/Sensor/README.md).

## Bibliotheken

| Bibliothek | Version |
|---|---|
| DHT sensor library (Adafruit) | 1.4.7 |
| Adafruit Unified Sensor | 1.1.15 |

Installation: siehe [Haupt-README](../../README.md#bibliotheken-libraries).

## Sketch

[Temperatursensor.ino](../../Temperatursensor/Temperatursensor.ino)
