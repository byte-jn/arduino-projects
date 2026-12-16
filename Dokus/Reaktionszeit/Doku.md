# Reaktionszeit

Ein Reaktionsspiel: Nach einer zufälligen Wartezeit leuchtet eine LED auf, und der Spieler drückt so schnell wie möglich den Taster. Die Reaktionszeit erscheint in Millisekunden im Serial Monitor (9600 Baud).

![Foto](../../Reaktionszeit/WhatsApp%20Image%202026-09-16%20at%2011.10.41.jpeg)

## Schaltung

![Schaltung](grafiken/schaltung.svg)

| Pin | Bauteil |
|---|---|
| D13 | LED über Vorwiderstand gegen GND (Ausgang); Wert des Widerstands nicht dokumentiert |
| D12 | Taster gegen GND (`INPUT_PULLUP`, gedrückt = LOW) |
| GND | gemeinsame Masse für LED und Taster |

## Ablauf

![Ablauf](grafiken/ablauf.svg)

1. `loop()` prüft, ob die LED aus ist.
2. Wenn ja: Es wird `random(1000, 3000)` ms gewartet, also 1000–2999 ms. `delay()` blockiert dabei, der Taster wird nicht abgefragt.
3. Danach wird `millis()` als Startzeit gemerkt und die LED eingeschaltet.
4. `loop()` prüft bei jedem Durchlauf, ob der Taster gedrückt ist (Pin 12 = LOW).
5. Wenn ja: Die Differenz zur Startzeit wird als `<n> ms` ausgegeben, die LED geht aus, die nächste Runde beginnt.

## Einschränkungen und wie man es besser machen würde

| Einschränkung | Besser |
|---|---|
| Während der Wartezeit wird der Taster nicht abgefragt, weil `delay()` blockiert; ein Fehlstart wird nicht erkannt. | Wartezeit mit `millis()` statt `delay()` abwarten, den Taster dabei abfragen und einen Druck vor dem Aufleuchten als Fehlstart melden. |
| Wer den Taster gedrückt hält, bekommt in der nächsten Runde ca. 0 ms. | Vor jeder Runde warten, bis der Taster losgelassen ist. |
| Der Taster wird nicht entprellt (wirkt sich hier kaum aus, weil danach 1–3 s `delay()` folgen). | Auf die Flanke HIGH → LOW reagieren und Prellen ca. 20–50 ms ignorieren; nötig, sobald man ohne `delay()` arbeitet. |
| `randomSeed(millis())` läuft direkt nach dem Start, daher wiederholt sich die Folge der Wartezeiten nach jedem Reset. | `randomSeed(analogRead(A0))` an einem offenen Analogpin. |
| `start`, `end` und `diff` sind `int` (auf dem Uno 16 Bit); Reaktionszeiten über ca. 32 s werden falsch angezeigt. | Die drei Variablen als `unsigned long` deklarieren, wie `millis()` es liefert. |

## Sketch

[Reaktionszeit.ino](../../Reaktionszeit/Reaktionszeit.ino)
