# Widerstandsmessen

Messübung: Stromstärke (A), Widerstand (Ω) und Spannung (V) an verschiedenen Widerständen auf dem Steckbrett nachgemessen.

## Versuch

Mehrere Widerstände wurden nacheinander gemessen. Die Messwerte sind im Repository nicht festgehalten.

![Aufbau Widerstandsmessen: Widerstände auf dem Steckbrett an D13 und GND](WhatsApp%20Image%202026-10-28%20at%2011.11.19.jpeg)

## Aufbau

**Annahme (nur aus Foto und Sketch abgeleitet, nicht in der Projektbeschreibung):** Gemessen wurde mit einem Multimeter. Der Uno dient als Spannungsquelle: Die Messschaltung hängt an D13 und GND, und der Sketch setzt `LED_BUILTIN` (beim Uno D13) dauerhaft auf HIGH (≈ 5 V). Mehr macht der Sketch nicht.

## Hinweis

- Ein I/O-Pin liefert dauerhaft nur etwa 20 mA. Nach I = U / R fließen bei 5 V unter ca. 250 Ω mehr als 20 mA.
- 5V-Pin und GND als Quelle schützen zwar den Pin, aber nicht den Widerstand: Nach P = U² / R nimmt ein Widerstand unter 100 Ω bei 5 V mehr als 0,25 W auf.
- Kleine Widerstände deshalb immer mit einem Vorwiderstand in Reihe messen.

## Sketch

[Wiederstandsmessen.ino](Wiederstandsmessen.ino)
