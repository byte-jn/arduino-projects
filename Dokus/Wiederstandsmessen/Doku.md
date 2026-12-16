# Widerstandsmessen

Messübung: An mehreren Widerständen auf dem Steckbrett wurden Stromstärke (A), Widerstand (Ω) und Spannung (V) nachgemessen. Die Messwerte sind im Repository nicht festgehalten.

![Aufbau Widerstandsmessen: Widerstände auf dem Steckbrett an D13 und GND](bilder/foto.jpeg)

## Aufbau

**Annahme (nur aus Foto und Sketch abgeleitet, nicht in der Projektbeschreibung):** Gemessen wurde mit einem Multimeter. Der Uno dient als Spannungsquelle: Die Messschaltung hängt an D13 und GND, und der Sketch setzt `LED_BUILTIN` (beim Uno D13) dauerhaft auf HIGH (≈ 5 V). Mehr macht der Sketch nicht.

![Schaltplan: D13 über Widerstand R nach GND, Multimeter als Strommesser in Reihe und als Spannungsmesser parallel zu R](grafiken/messaufbau.svg)

## Grenzwerte

![Diagramm: Strom I = 5 V / R und Leistung P = 25 V² / R über R von 50 Ω bis 1000 Ω mit Grenzen 20 mA und 0,25 W](grafiken/grenzwerte.svg)

- Ein I/O-Pin liefert dauerhaft nur etwa 20 mA. Nach I = U / R fließen bei 5 V unter ca. 250 Ω mehr als 20 mA.
- 5V-Pin und GND als Quelle schützen zwar den Pin, aber nicht den Widerstand: Nach P = U² / R nimmt ein Widerstand unter 100 Ω bei 5 V mehr als 0,25 W auf.
- Kleine Widerstände deshalb immer mit einem Vorwiderstand in Reihe messen.

## Sketch

[Wiederstandsmessen.ino](../../Wiederstandsmessen/Wiederstandsmessen.ino)
