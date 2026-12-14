# Vorüberlegungen: Handheld-Spielkonsole mit ESP32

Projektarbeit LF07 - Cyberphysische Systeme, Klasse 11ITS3. Team: Jannis Lauer, Alex Kornienko, Max Schmidt. Stand: 14.12.2026.

Entwurf. Form und Gliederung passen wir an, sobald die Vorlage von A. Franz auf der Lernplattform liegt. Details stehen im [Projektplan](README.md).

## Themeneingrenzung

Wir bauen eine tragbare Spielkonsole. Sie wird durch Kippen und über Taster gesteuert, gibt Rückmeldung per Vibration und sendet Highscores und Akkustand per WLAN an ein Dashboard.

Im Projekt enthalten:

- Hardware auf Basis eines ESP32 mit OLED-Display, Lage-Sensor, Tastern und Vibrationsmotor
- Ein selbst entwickeltes Labyrinth-Spiel
- Vernetzung über MQTT mit einem Dashboard in Node-RED
- In späteren Stufen: ein Spiel im Doom-Stil (Port von doom-nano), Akkubetrieb und Gehäuse aus dem 3D-Drucker

Nicht enthalten:

- Echtes Doom (braucht mehr Speicher und ein Farbdisplay, liegt über dem Budget, höchstens als Ausblick)
- Eigene Platine aus der Fertigung, wir löten auf Lochraster
- Mehrspieler über das Netz

## Ausgangssituation

Aus dem Unterricht kennen wir Arduino, Sensoren mit Glättung und Kalibrierung sowie MQTT. Im Team gibt es schon ein Projekt mit MQTT-Broker (Laptop-Kühlung in diesem Repository). Alex bringt ein Arduino-Board und Kabel mit.

## Projektziel

Ein funktionsfähiges Handheld, das alle Teile eines cyberphysischen Systems zeigt:

| Teil | Umsetzung |
| --- | --- |
| Sensor | Lage-Sensor MPU-6050, Taster, Akkuspannung |
| Informationsverarbeitung | ESP32 mit den Spielen und der Auswertung der Sensoren |
| Aktor | Vibrationsmotor, Summer |
| Kommunikation | WLAN und MQTT |
| Vernetztes System | Broker und Dashboard |

Die Vernetzung (WLAN, IP-Adressen, Broker, Hotspot) verbindet das Projekt mit LF09.

## Ausbaustufen

| Stufe | Inhalt | Ergebnis |
| --- | --- | --- |
| 1. Basis | ESP32, OLED, Taster, eigenes Labyrinth-Spiel | Spiel läuft auf dem Breadboard |
| 2. CPS-Kern | Kippsteuerung mit MPU-6050, Vibration, Ton | Steuerung durch Kippen, Rückmeldung |
| 3. Vernetzung | WLAN, MQTT, Dashboard | Highscores und Status im Dashboard |
| 4. Doom | Port von doom-nano auf den ESP32 | Zweites Spiel im Doom-Stil |
| 5. Mobil | Akku, Ladeschaltung, Platine, Gehäuse | Handheld ohne Kabel |
| 6. Optional | Echtes Doom auf einem ESP32-S3 | Ausblick |

Reihenfolge: Jede Stufe baut auf der vorigen auf und endet mit einem vorzeigbaren Gerät. Nach Stufe 3 ist die Aufgabe vollständig erfüllt. Das größte Risiko (Port von doom-nano) liegt bewusst in Stufe 4, das Gehäuse in Stufe 5, weil es erst geplant werden kann, wenn die Schaltung feststeht.

## Kostenabschätzung

Erlaubt sind 20 bis 30 Euro pro Team. Preise von Berrybase und Reichelt vom 14.12.2026, ohne Versand, Einzelpositionen im [Projektplan](README.md#kostenabschätzung):

| Umfang | Summe |
| --- | --- |
| Stufe 1 (ESP32, Display, Taster, Breadboard, Kabel) | 17,57 Euro |
| Stufe 2 (Lage-Sensor, Vibrationsmotor, Summer, Kleinteile) | 8,47 Euro |
| Stufe 3 und 4 | keine neuen Teile |
| Stufe 5 (Akku, Laden, Step-up, Schalter, Platine) | 14,07 Euro |
| Alles | 40,11 Euro |

Damit wir unter 30 Euro bleiben, nutzen wir vorhandene Teile der Schule und von Alex (z. B. Breadboard, Kabel, Widerstände, Taster) und bestellen nur, was fehlt. Was dann noch fehlt, betrifft Stufe 5 und wird notfalls weggelassen oder vereinfacht.

## Umfang und Zeit

- Halbjahresprojekt im 2. Halbjahr.
- Stufe 1 bis 3 sind der Pflichtteil, Stufe 4 und 5 der Ausbau. Wird die Zeit knapp, fallen spätere Stufen weg, ohne dass das Projekt unvollständig ist.
- Vor Weihnachten: Vorüberlegungen und Bestellliste. Danach je Stufe ein Abschnitt im Projekttagebuch.

## Team und Rollen

Vorschlag, wird im Team festgelegt:

| Person | Schwerpunkt |
| --- | --- |
| Jannis | Spiele, Eingabe, doom-nano-Port |
| Alex | Hardware-Aufbau, Stromversorgung, Gehäuse |
| Max | Bestellung, Vernetzung, Dashboard |

Dokumentation und Tests machen alle.

## Risiken

| Risiko | Gegenmaßnahme |
| --- | --- |
| Port von doom-nano gelingt nicht | Erst Stufe 4, Projekt ist vorher vollständig |
| Budget reicht nicht | Vorhandene Teile nutzen, Stufe 5 notfalls weglassen |
| Schul-WLAN blockiert MQTT | Eigener Hotspot, Broker auf dem Laptop |
| Kein 3D-Drucker | Kontakt von Alex, sonst einfache Box |
