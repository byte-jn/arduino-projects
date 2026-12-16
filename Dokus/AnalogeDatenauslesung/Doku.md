# AnalogeDatenauslesung

Der Sketch liest ein Potentiometer am Analogeingang A3 aus. Je nach Wert leuchtet eine von drei LEDs (rot, gelb, blau). Der Rohwert wird zusätzlich im Serial Monitor ausgegeben.

![Aufbau: Potentiometer an A3 und drei LEDs](../../AnalogeDatenauslesung/WhatsApp%20Image%202026-09-30%20at%2010.51.05.jpeg)

## Schaltung

![Schaltung: Potentiometer an A3, LEDs an D13, D12 und D11](grafiken/schaltung.svg)

| Pin | Bauteil |
|---|---|
| A3 | Potentiometer (Schleifer) |
| 5V / GND | Potentiometer (äußere Anschlüsse) |
| D13 | LED rot (über Vorwiderstand nach GND) |
| D12 | LED gelb (über Vorwiderstand nach GND) |
| D11 | LED blau (über Vorwiderstand nach GND) |

Die Werte der Vorwiderstände sind nicht dokumentiert.

## Wertebereiche

![Wertebereich 0 bis 1023, aufgeteilt in rot, gelb und blau](grafiken/wertebereich.svg)

| Rohwert | Anzahl Werte | LED |
|---|---|---|
| 0–340 | 341 | rot |
| 341–682 | 342 | gelb |
| 683–1023 | 341 | blau |

- Die drei Bereiche sind annähernd gleich groß (341 / 342 / 341 Werte).
- Es leuchtet immer genau eine LED.

## Ausgabe

Serial Monitor mit 9600 Baud. Jede Zeile hat das Format `Analog value: <Wert>`, zum Beispiel:

```
Analog value: 512
```

Nach jeder Messung wartet der Sketch 10 ms. Die serielle Ausgabe einer Zeile dauert bei 9600 Baud etwa 20 ms und läuft parallel zur Pause; so kommt etwa alle 20 ms ein neuer Wert.

## Sketch

[AnalogeDatenauslesung.ino](../../AnalogeDatenauslesung/AnalogeDatenauslesung.ino)
