# Widerstandsmessen

Messübung: An mehreren Widerständen auf dem Steckbrett wurden Stromstärke (A), Widerstand (Ω) und Spannung (V) nachgemessen. Die Messwerte sind im Repository nicht festgehalten.

![Aufbau Widerstandsmessen: Widerstände auf dem Steckbrett an D13 und GND](../../Wiederstandsmessen/WhatsApp%20Image%202026-10-28%20at%2011.11.19.jpeg)

## Aufbau

**Annahme (nur aus Foto und Sketch abgeleitet, nicht in der Projektbeschreibung):** Gemessen wurde mit einem Multimeter, Strom und Spannung nacheinander. Der Uno dient als Spannungsquelle: Die Messschaltung hängt an D13 und GND, und der Sketch setzt `LED_BUILTIN` (beim Uno D13) dauerhaft auf HIGH (≈ 5 V). Mehr macht der Sketch nicht.

![Schaltplan: D13 über Widerstand R nach GND, Multimeter als Strommesser in Reihe und als Spannungsmesser parallel zu R](grafiken/messaufbau.svg)

## Grenzwerte

![Diagramm: Strom I = 5 V / R und Leistung P = 25 V² / R über R von 50 Ω bis 1000 Ω mit Grenzen 20 mA und 0,25 W](grafiken/grenzwerte.svg)

- Ein I/O-Pin des ATmega328P soll dauerhaft nur etwa 20 mA liefern (absolutes Maximum 40 mA). Nach I = U / R fließen bei 5 V unter ca. 250 Ω mehr als 20 mA; real etwas weniger, weil die Pinspannung unter Last sinkt.
- Nimmt man statt D13 den 5V-Pin als Quelle, entfällt die 20-mA-Grenze des Pins, aber nicht die Belastungsgrenze des Widerstands: Nach P = U² / R nimmt ein Widerstand unter 100 Ω bei 5 V mehr als 0,25 W auf, so viel wie ein üblicher 1/4-W-Widerstand verträgt.
- Kleine Widerstände deshalb nur mit einem Vorwiderstand in Reihe an D13 oder 5V betreiben. Für eine reine Widerstandsmessung im Ω-Bereich des Multimeters braucht es keine Quelle.

## Sketch

[Wiederstandsmessen.ino](../../Wiederstandsmessen/Wiederstandsmessen.ino)
