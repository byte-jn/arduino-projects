# Reaktionszeit

Ein Reaktionsspiel: Nach einer zufälligen Wartezeit leuchtet eine LED auf, und der Spieler drückt so schnell wie möglich den Taster. Die Reaktionszeit erscheint in Millisekunden im Serial Monitor.

![Aufbau Reaktionszeit: Uno mit LED und Taster auf dem Steckbrett](WhatsApp%20Image%202026-09-16%20at%2011.10.41.jpeg)

## Hardware

| Pin | Bauteil |
|---|---|
| D13 | LED (Ausgang, mit Vorwiderstand) |
| D12 | Taster gegen GND (`INPUT_PULLUP`, gedrückt = LOW) |

Serial Monitor auf **9600 Baud** stellen.

## Ablauf

1. LED aus: `loop()` wartet `random(1000, 3000)` ms (also 1000–2999 ms), merkt sich `millis()` als Startzeit und schaltet die LED ein.
2. Taster gedrückt: Die Differenz zur Startzeit wird als `<n> ms` ausgegeben, die LED geht aus, die nächste Runde beginnt.

## Einschränkungen und wie man es besser machen würde

| Einschränkung | Besser |
|---|---|
| Während der Wartezeit wird der Taster nicht abgefragt, weil `delay()` blockiert; ein Fehlstart wird nicht erkannt. | Wartezeit mit `millis()` statt `delay()` abwarten, den Taster dabei abfragen und einen Druck vor dem Aufleuchten als Fehlstart melden. |
| Wer den Taster gedrückt hält, bekommt in der nächsten Runde ca. 0 ms. | Vor jeder Runde warten, bis der Taster losgelassen ist. |
| Der Taster wird nicht entprellt. | Auf die Flanke HIGH → LOW reagieren und Prellen ca. 20–50 ms ignorieren. |
| `randomSeed(millis())` läuft direkt nach dem Start, daher wiederholt sich die Folge der Wartezeiten nach jedem Reset. | `randomSeed(analogRead(A0))` an einem offenen Analogpin. |
| Die Zeitvariablen `start`, `end` und `diff` sind `int`; auf dem Uno sind das nur 16 Bit, Reaktionszeiten über ca. 32 s werden falsch angezeigt. | `start`, `end` und `diff` als `unsigned long` deklarieren, wie `millis()` es liefert. |

## Sketch

[Reaktionszeit.ino](Reaktionszeit.ino) · Kurzbeschreibung: [Reaktionszeit.txt](Reaktionszeit.txt) · Zurück zur [Übersicht](../README.md)
