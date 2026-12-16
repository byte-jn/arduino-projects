# Temperatursensor

Ein DHT11 misst die Temperatur, drei LEDs zeigen sie als Ampel an. Zusätzlich erscheint der Wert etwa alle 500 ms im Serial Monitor (9600 Baud) als „Temperatur: XX.XX °C“.

![Aufbau Temperatursensor: DHT11 und Ampel-LEDs auf dem Steckbrett](WhatsApp%20Image%202026-09-23%20at%2011.02.36.jpeg)

## Pins

| Pin | Bauteil |
|---|---|
| D2 | DHT11 Datenleitung |
| D11 | LED grün (OK) |
| D12 | LED gelb (Warnung) |
| D13 | LED rot (zu warm) |

## Schwellwerte

| Temperatur | LED |
|---|---|
| bis 25 °C | grün |
| über 25 °C (`warnTemp`) | gelb |
| über 26 °C (`badTemp`) | rot |

Die Werte stehen oben im Sketch (`warnTemp = 25.0`, `badTemp = 26.0`).

## Einschränkung

Ein Sensorfehler wird nicht abgefangen. Der Serial Monitor zeigt dann „nan“, und die grüne LED leuchtet, als wäre alles in Ordnung.

**Besser:** den Messwert mit `isnan(currentTemp)` prüfen und einen Fehler anzeigen, z. B. mit blinkender roter LED wie beim [Sensor der Laptop-Kühlung](../LaptopKuehlung/Sensor/README.md).

## Bibliotheken

| Bibliothek | Version |
|---|---|
| DHT sensor library (Adafruit) | 1.4.7 |
| Adafruit Unified Sensor | 1.1.15 |

Installation: siehe [Bibliotheken](../README.md#bibliotheken-libraries) im Haupt-README.

## Sketch

[Temperatursensor.ino](Temperatursensor.ino)
