# AnalogeDatenauslesung

Liest ein Potentiometer am Analogeingang A3 aus und zeigt den Wert über drei LEDs an.

![Aufbau AnalogeDatenauslesung: Potentiometer an A3 und drei LEDs](WhatsApp%20Image%202026-09-30%20at%2010.51.05.jpeg)

## Hardware

| Pin | Bauteil |
|---|---|
| A3 | Potentiometer (Schleifer) |
| D13 | LED rot |
| D12 | LED gelb |
| D11 | LED blau |

## Verhalten

| Rohwert | LED |
|---|---|
| 0–340 | rot |
| 341–682 | gelb |
| 683–1023 | blau |

- Der Wertebereich ist in drei annähernd gleich große Bereiche geteilt (341 / 342 / 341 Werte).
- Es leuchtet immer genau eine LED.

## Ausgabe (Serial Monitor, 9600 Baud)

```
Analog value: 512
```

Format: `Analog value: <Wert>`, Rohwert 0–1023. Nach jeder Messung wartet der Sketch 10 ms; mit der seriellen Ausgabe kommt etwa alle 30 ms ein neuer Wert.

## Sketch

[AnalogeDatenauslesung.ino](AnalogeDatenauslesung.ino)
