# Sensor der Laptop-Kühlung

Misst alle 5 s Temperatur und Luftfeuchte und schickt sie per USB an die [Brücke](../Bridge/). Eine LED-Ampel zeigt die Temperatur direkt am Board.

![Sensor-Uno: DHT22 und LED-Ampel auf dem Steckbrett](WhatsApp%20Image%202026-11-11%20at%2012.45.18.jpeg)

Überblick über das ganze Projekt (Verdrahtung, Nachrichten, MQTT-Topics, Starten, Logging): [Haupt-README → Laptop-Kühlung](../../README.md#laptop-kühlung)

## Hardware

| Bauteil | Anschluss |
|---|---|
| Arduino Uno | USB am Laptop (Standard: COM7) |
| DHT22-Modul | `+ → 5V`, `OUT → D2`, `− → GND` |
| LED rot / gelb / grün | `D13` / `D12` / `D11`, je ca. 220 Ω, kurzes Bein an GND |

## Hochladen

Board **Arduino Uno**, Port **COM7**. Bibliotheken: *DHT sensor library* und *Adafruit Unified Sensor*.

## Verhalten

| LED | Bedeutung |
|---|---|
| grün | ≤ 25,0 °C |
| gelb | > 25,0 °C |
| rot | > 26,0 °C |
| rot blinkt | Sensorfehler |

- Jede Messung geht als Rahmen `@D|<nr>|temp=27.3&hum=41*<prüfsumme>` an die Brücke. Die Luftfeuchte ist eine ganze Zahl und fehlt, wenn der DHT22 dafür NaN liefert.
- Bei einem Sensorfehler wird statt `D` bei jeder Messung `@S|<nr>|sensor=error*<prüfsumme>` gesendet, nach der Erholung einmal `sensor=ok`.
- Die Brücke bestätigt erst, wenn der MQTT-Broker die Nachricht hat.
- Ein **Fehlschlag** ist ein Timeout (keine Antwort nach 1 s) oder eine Ablehnung (`N`). Das gilt auch für die Hallo- (`H`) und Status-Rahmen (`S`).
- Nach **2 Fehlschlägen in Folge** gilt die Verbindung als `offline`: Es wird nicht mehr gesendet, bis der Uno zurückgesetzt wird. Das macht die Brücke automatisch, wenn sie neu startet und den Port öffnet. Messung, Log und Ampel laufen weiter; jedes ausgelassene Senden wird als `send_skipped` geloggt.

## Log (USB, 115200 Baud)

```
5012;sensor;INFO;measure;temp=27.3,hum=41
5013;sensor;INFO;send;typ=D,nr=3,link=online
5030;sensor;INFO;send_ok;nr=3,rtt_ms=17,link=online
```

Format: `zeit_ms;geraet;level;ereignis;details`. Jede Minute kommt eine Zusammenfassung (`stats`). Mehr dazu: [Haupt-README → Logging](../../README.md#logging).

## Einstellungen

Oben im Sketch: Pins, Ampel-Schwellen (`WARN_TEMP`, `BAD_TEMP`), Messintervall, `ACK_TIMEOUT_MS`, `MAX_FAILS`, `LOG_FRAMES`.
