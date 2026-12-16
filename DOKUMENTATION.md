# Dokumentation Arduino-Projekte

Stand: 16.12.2026 · Beteiligt: Jannis Lauer, Alex Kornienko, Max Schmidt

Diese Dokumentation beschreibt sieben kleine Arduino-Projekte aus diesem Repository: vier Einzelprojekte und die dreiteilige Laptop-Kühlung. Alle Sketches laufen auf einem Arduino Uno (AVR-Core 1.8.8); die Brücke der Laptop-Kühlung läuft in Python auf dem Laptop. Der Ordner *Projektarbeit* (Handheld) ist nicht Teil dieser Dokumentation. Betrieb, Verdrahtung und Protokoll der Laptop-Kühlung stehen ausführlich im [README](README.md#laptop-kühlung).

## Projektübersicht

Die Projekte sind in der Reihenfolge aufgeführt, in der sie entstanden sind (Datum laut Dateiname des Fotos).

| Projekt | Datum | Board | Bauteile | Kurzbeschreibung |
| --- | --- | --- | --- | --- |
| [Reaktionszeit](#1-reaktionszeit) | 16.09.2026 | Arduino Uno | LED, Taster | Reaktionsspiel, Zeit in ms im Serial Monitor |
| [Temperatursensor](#2-temperatursensor) | 23.09.2026 | Arduino Uno | DHT11, 3 LEDs | Temperatur-Ampel grün / gelb / rot |
| [AnalogeDatenauslesung](#3-analogedatenauslesung) | 30.09.2026 | Arduino Uno | Potentiometer, 3 LEDs | Analogwert 0–1023 in drei Bereichen anzeigen |
| [Wiederstandsmessen](#4-wiederstandsmessen) | 28.10.2026 | Arduino Uno | Widerstände, Multimeter | Strom, Spannung und Widerstand nachmessen |
| [Laptop-Kühlung: Sensor](#51-sensor) | 11.11.2026 | Arduino Uno | DHT22, 3 LEDs | misst alle 5 s, sendet per USB an die Brücke |
| [Laptop-Kühlung: Lüfter](#52-lüfter) | 11.11.2026 | Arduino Uno | Relais, 12-V-Lüfter | schaltet den Lüfter nach Temperatur |
| [Laptop-Kühlung: Brücke](#53-brücke) | 11.11.2026 | Laptop | Python, Docker, Mosquitto | verbindet beide Unos über MQTT |

## Voraussetzungen

Alle Sketches werden mit der Arduino IDE auf einen Arduino Uno geladen: unter **Werkzeuge → Board** „Arduino Uno“ wählen und den COM-Port setzen.

| Was | Version | Für | Installation |
| --- | --- | --- | --- |
| Arduino AVR Boards | 1.8.8 | alle Sketches | bei der Arduino IDE dabei |
| DHT sensor library (Adafruit) | 1.4.7 | Temperatursensor, Laptop-Kühlung: Sensor | Werkzeuge → Bibliotheken verwalten |
| Adafruit Unified Sensor | 1.1.15 | Temperatursensor, Laptop-Kühlung: Sensor | Werkzeuge → Bibliotheken verwalten |
| Python | 3.11 | Laptop-Kühlung: Brücke | python.org |
| paho-mqtt, pyserial | laut requirements.txt | Laptop-Kühlung: Brücke | `python -m pip install --user -r LaptopKuehlung/Bridge/requirements.txt` |
| Docker Desktop | – | Laptop-Kühlung: Broker `eclipse-mosquitto:2` | docker.com |

Der Ordner `libraries/` ist per `.gitignore` vom Repository ausgeschlossen; die Bibliotheken müssen auf jedem neuen Rechner neu installiert werden.

## 1. Reaktionszeit

Ein Reaktionsspiel: Nach einer zufälligen Wartezeit von 1–3 s (genau 1000–2999 ms) leuchtet eine LED auf, und der Spieler drückt so schnell wie möglich den Taster. Die gemessene Reaktionszeit erscheint in Millisekunden im Serial Monitor (9600 Baud).

![Aufbau Reaktionszeit: Uno mit LED und Taster auf dem Steckbrett](Reaktionszeit/WhatsApp%20Image%202026-09-16%20at%2011.10.41.jpeg)

| Pin | Bauteil |
| --- | --- |
| D13 | LED (Ausgang, mit Vorwiderstand) |
| D12 | Taster gegen GND (`INPUT_PULLUP`, gedrückt = LOW) |

**Ablauf**

1. LED aus: `loop()` wartet `random(1000, 3000)` ms, merkt sich `millis()` als Startzeit und schaltet die LED ein.
2. Taster gedrückt: Die Differenz zur Startzeit wird als „<n> ms“ ausgegeben, die LED geht aus, die nächste Runde beginnt.

**Einschränkungen und wie man es besser machen würde**

| Einschränkung | Besser |
| --- | --- |
| Während der Wartezeit wird der Taster nicht abgefragt, weil `delay()` blockiert; ein Fehlstart wird nicht erkannt. | Wartezeit mit `millis()` statt `delay()` abwarten, den Taster dabei abfragen und einen Druck vor dem Aufleuchten als Fehlstart melden. |
| Wer den Taster gedrückt hält, bekommt in der nächsten Runde ca. 0 ms. | Vor jeder Runde warten, bis der Taster losgelassen ist. |
| Der Taster wird nicht entprellt. | Auf die Flanke HIGH → LOW reagieren und Prellen ca. 20–50 ms ignorieren. |
| `randomSeed(millis())` läuft direkt nach dem Start, daher wiederholt sich die Folge der Wartezeiten nach jedem Reset. | `randomSeed(analogRead(A0))` an einem offenen Analogpin. |
| Die Zeitvariablen sind `int`; auf dem Uno sind das nur 16 Bit. | `start`, `end` und `diff` als `unsigned long` deklarieren, wie `millis()` es liefert. |

Sketch: [Reaktionszeit.ino](Reaktionszeit/Reaktionszeit.ino)

## 2. Temperatursensor

Ein DHT11 misst die Temperatur, drei LEDs zeigen sie als Ampel an. Zusätzlich erscheint der Wert etwa alle 500 ms im Serial Monitor (9600 Baud) als „Temperatur: XX.XX °C“.

![Aufbau Temperatursensor: DHT11 und Ampel-LEDs auf dem Steckbrett](Temperatursensor/WhatsApp%20Image%202026-09-23%20at%2011.02.36.jpeg)

| Pin | Bauteil |
| --- | --- |
| D2 | DHT11 Datenleitung |
| D11 | LED grün (OK) |
| D12 | LED gelb (Warnung) |
| D13 | LED rot (zu warm) |

| Temperatur | LED |
| --- | --- |
| bis 25 °C | grün |
| über 25 °C (`warnTemp`) | gelb |
| über 26 °C (`badTemp`) | rot |

**Einschränkung:** Ein Sensorfehler wird nicht abgefangen. Der Serial Monitor zeigt dann „nan“, und die grüne LED leuchtet, als wäre alles in Ordnung. **Besser:** den Messwert mit `isnan(currentTemp)` prüfen und einen Fehler anzeigen, z. B. mit blinkender roter LED wie beim Sensor der Laptop-Kühlung.

Bibliotheken: *DHT sensor library* (Adafruit, 1.4.7) und *Adafruit Unified Sensor* (1.1.15).

Sketch: [Temperatursensor.ino](Temperatursensor/Temperatursensor.ino)

## 3. AnalogeDatenauslesung

Der Sketch liest ein Potentiometer am Analogeingang A3 aus und zeigt den Wert über drei LEDs an. Der Rohwert (0–1023) erscheint im Serial Monitor (9600 Baud) als `Analog value: <Wert>`. Nach jeder Messung wartet der Sketch 10 ms; mit der seriellen Ausgabe kommt etwa alle 30 ms ein neuer Wert.

![Aufbau AnalogeDatenauslesung: Potentiometer an A3 und drei LEDs](AnalogeDatenauslesung/WhatsApp%20Image%202026-09-30%20at%2010.51.05.jpeg)

| Pin | Bauteil |
| --- | --- |
| A3 | Potentiometer (Schleifer) |
| D13 | LED rot |
| D12 | LED gelb |
| D11 | LED blau |

| Rohwert | LED |
| --- | --- |
| 0–340 | rot |
| 341–682 | gelb |
| 683–1023 | blau |

Der Wertebereich ist in drei annähernd gleich große Bereiche geteilt (341 / 342 / 341 Werte); es leuchtet immer genau eine LED.

Sketch: [AnalogeDatenauslesung.ino](AnalogeDatenauslesung/AnalogeDatenauslesung.ino)

## 4. Wiederstandsmessen

In diesem Versuch wurden Stromstärke (A), Widerstand (Ω) und Spannung (V) an verschiedenen Widerständen auf dem Steckbrett nachgemessen. Die Messwerte sind im Repository nicht festgehalten.

![Aufbau Widerstandsmessen: Widerstände auf dem Steckbrett an D13 und GND](Wiederstandsmessen/WhatsApp%20Image%202026-10-28%20at%2011.11.19.jpeg)

**Annahme (nur aus Foto und Sketch abgeleitet, nicht in der Projektbeschreibung):** Gemessen wurde mit einem Multimeter, und der Uno dient als Spannungsquelle. Die Messschaltung hängt an D13 und GND, und der Sketch setzt `LED_BUILTIN` (beim Uno D13) dauerhaft auf HIGH (≈ 5 V). Mehr macht der Sketch nicht.

**Hinweis:** Ein I/O-Pin verträgt dauerhaft nur etwa 20 mA. Nach R = U / I fließen bei 5 V unter ca. 250 Ω mehr als 20 mA. Kleinere Widerstände deshalb nicht direkt zwischen D13 und GND schalten, sondern einen Vorwiderstand in Reihe nehmen oder 5V-Pin und GND als Quelle nutzen.

Sketch: [Wiederstandsmessen.ino](Wiederstandsmessen/Wiederstandsmessen.ino)

## 5. Laptop-Kühlung

Ein Sensor-Uno misst die Temperatur am Laptop, ein zweiter Uno schaltet daraufhin einen 12-V-Lüfter. Da der Uno kein WLAN hat, hängen beide per USB am Laptop; die Python-Brücke verbindet sie über den MQTT-Broker Mosquitto. Zwischen den beiden Unos gibt es keine Kabel.

Dieser Abschnitt gibt nur den Überblick. Verdrahtung, Start, Protokoll, alle MQTT-Topics und Logging stehen im [README](README.md#laptop-kühlung).

```
                         ┌──────────── Laptop ────────────┐
Sensor-Uno (COM7) ──USB──┤► bridge.py ◄──USB──────────────┼── Lüfter-Uno (COM3)
  DHT22 + LED-Ampel      │      ▲                         │    Relais + 12-V-Lüfter
                         │      │ MQTT                    │
                         │      ▼                         │
                         │  Mosquitto (Docker, :1883)     │
                         └────────────────────────────────┘
```

**Ablauf einer Messung**

1. Der Sensor-Uno schickt einen Datenrahmen, z. B. `@D|12|temp=27.3&hum=41*..`, per USB an die Brücke.
2. Die Brücke publiziert Temperatur, Luftfeuchte und ggf. Sensorstatus (QoS 1, retained). Erst wenn der Broker alles quittiert hat, bestätigt sie dem Sensor-Uno (`@A`); bei Fehler oder Timeout (0,5 s) lehnt sie ab (`@N`).
3. Die Brücke bekommt den Wert vom Broker zurück und schickt ihn als `@T`-Rahmen (mit Luftfeuchte, falls bekannt) an den Lüfter-Uno. Sensorstatus und Befehle leitet sie als `@S` bzw. `@C` weiter; alte (retained) Werte verwirft sie.
4. Der Lüfter-Uno bestätigt, regelt und meldet seinen Zustand; die Brücke publiziert ihn nach `laptop/luefter/...`.

### 5.1 Sensor

Der Sensor-Uno misst alle 5 s Temperatur und Luftfeuchte mit einem DHT22 und zeigt die Temperatur zusätzlich als LED-Ampel an; bei einem Sensorfehler blinkt Rot. Bleiben 2 Nachrichten in Folge unbestätigt (Timeout nach 1 s oder Ablehnung), sendet er bis zum nächsten Reset nichts mehr; den Reset löst die Brücke bei ihrem Neustart aus. Messung, Log und Ampel laufen weiter.

![Sensor-Uno: DHT22 und LED-Ampel auf dem Steckbrett](LaptopKuehlung/Sensor/WhatsApp%20Image%202026-11-11%20at%2012.45.18.jpeg)

Verdrahtung und LED-Bedeutung: [README → Verdrahtung](README.md#verdrahtung) · Sketch: [Sensor.ino](LaptopKuehlung/Sensor/Sensor.ino)

### 5.2 Lüfter

Der Lüfter-Uno schaltet einen 12-V-Lüfter über ein Relais an D3. Im Modus AUTO regelt er mit Hysterese (AN ab 23,0 °C, AUS unter 22,0 °C) und schaltet bei Sensorfehler oder 60 s ohne Temperatur ein (Fail-safe). In den Modi ON und OFF gilt der manuelle Befehl, auch bei einem Sensorfehler; der Fail-safe greift dann nicht.

![Lüfter-Uno: Relais-Modul und 12-V-Lüfter](LaptopKuehlung/Luefter/WhatsApp%20Image%202026-11-11%20at%2012.45.28.jpeg)

Verdrahtung: [README → Verdrahtung](README.md#verdrahtung) · Steuerung: [README → Verhalten des Lüfters](README.md#verhalten-des-lüfters) · Sketch: [Luefter.ino](LaptopKuehlung/Luefter/Luefter.ino)

### 5.3 Brücke

Die Brücke ([bridge.py](LaptopKuehlung/Bridge/bridge.py)) läuft auf dem Laptop, liest beide USB-Ports und spricht mit dem Broker `eclipse-mosquitto:2` in Docker auf 127.0.0.1:1883. Sie loggt alles auf die Konsole und in eine CSV-Datei pro Tag.

Start, MQTT-Topics und Logging: [README → Starten](README.md#starten), [MQTT-Topics](README.md#mqtt-topics), [Logging](README.md#logging)

## Quellen

- Projektbeschreibungen: [README.md](README.md) und die `.txt`-Dateien bzw. READMEs in den Projektordnern
- Fotos: aus den jeweiligen Projektordnern
