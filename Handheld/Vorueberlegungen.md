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

- Echtes Doom (braucht mehr Speicher und ein Farbdisplay, nach unserem Stand über dem Budget, höchstens als Ausblick)
- Eigene Platine aus der Fertigung, wir löten auf Lochraster
- Mehrspieler über das Netz

## Ausgangssituation

Aus dem Unterricht kennen wir Arduino, Sensoren mit Glättung und Kalibrierung sowie MQTT. Im Team gibt es schon ein Projekt mit MQTT-Broker (Laptop-Kühlung in diesem Repository). Alex hat angeboten, ein Arduino-Board und Kabel mitzubringen. Welches Board das ist und ob es für das Projekt passt, klären wir noch.

## Projektziel

Ein funktionsfähiges Handheld, das alle Teile eines cyberphysischen Systems zeigt:

| Teil | Umsetzung |
| --- | --- |
| Sensor | Lage-Sensor MPU-6050, Taster, Akkuspannung |
| Informationsverarbeitung | ESP32 mit den Spielen und der Auswertung der Sensoren |
| Aktor | Vibrationsmotor, Summer |
| Kommunikation | WLAN und MQTT |
| Vernetztes System | Broker und Dashboard |

Die Vernetzung verbindet das Projekt mit LF09: IP-Plan für ESP32, Broker und Laptop, MQTT über Port 1883, Vergleich Schul-WLAN gegen eigenen Hotspot.

## Entscheidungen

| Frage | Entscheidung | Begründung |
| --- | --- | --- |
| Mikrocontroller | ESP32 | WLAN eingebaut, mehr Speicher als der Uno, günstig |
| Doom-Spiel | doom-nano statt echtem Doom | Läuft auf kleinem Display, eigener Code bleibt erweiterbar, echtes Doom liegt nach unserem Stand über dem Budget |
| Display | OLED 0,96" 128x64 (SSD1306) | Passt zu doom-nano, billig, nur zwei Leitungen |
| Kommunikation | MQTT über WLAN | Im Unterricht behandelt, im Team schon genutzt |

## Ausbaustufen

| Stufe | Inhalt | Ergebnis |
| --- | --- | --- |
| 1. Basis | ESP32, OLED, Taster, eigenes Labyrinth-Spiel | Spiel läuft auf dem Breadboard |
| 2. CPS-Kern | Kippsteuerung mit MPU-6050, Vibration, Ton | Steuerung durch Kippen, Rückmeldung |
| 3. Vernetzung | WLAN, MQTT, Dashboard | Highscores und Status im Dashboard |
| 4. Doom | Port von doom-nano auf den ESP32 | Zweites Spiel im Doom-Stil |
| 5a. Strom | Akku, Ladeschaltung, Akkumessung | Gerät läuft ohne Kabel |
| 5b. Gehäuse | Lochrasterplatine, Gehäuse aus dem 3D-Drucker | Fertiges Handheld |
| 6. Optional | Echtes Doom auf einem ESP32-S3 | Ausblick |

Reihenfolge: Jede Stufe baut auf der vorigen auf und endet mit einem vorzeigbaren Gerät. Nach Stufe 3 ist die Aufgabe vollständig erfüllt. Das größte Risiko (Port von doom-nano) liegt bewusst in Stufe 4. Stufe 3 beginnt schon parallel zu Stufe 1 und 2, Stufe 5a parallel zu Stufe 4, damit alle drei im Team gleichzeitig arbeiten können. Das Gehäuse kommt zum Schluss, weil es erst geplant werden kann, wenn die Schaltung feststeht.

## Abnahmekriterien

Muss (Stufe 1 bis 3):

- Das Labyrinth-Spiel läuft auf dem Display und lässt sich über Taster und durch Kippen steuern.
- Die Kippsteuerung ist geglättet und im Menü kalibrierbar.
- Der Summer gibt bei Treffern und Spielende Rückmeldung, nach der Nachbestellung zusätzlich der Vibrationsmotor.
- Punktzahlen kommen per MQTT im Dashboard an.

Kann (Stufe 4 bis 6):

- doom-nano läuft auf dem ESP32 mit Kippsteuerung.
- Das Gerät läuft mit Akku, zeigt den Akkustand an und geht bei Unterspannung in den Tiefschlaf.
- Die Elektronik sitzt in einem gedruckten Gehäuse.

## Kostenabschätzung

Erlaubt sind 20 bis 30 Euro pro Team. Wir bestellen alles bei Reichelt, damit der Versand nur einmal anfällt. Preise vom 14.12.2026, Einzelpositionen in der [Bestellliste](README.md#bestellliste):

| Position | Preis |
| --- | --- |
| ESP32-Board, Display, 6 Taster, Stiftleiste (Stufe 1) | 16,54 Euro |
| Lage-Sensor MPU-6050, Summer (Stufe 2) | 7,10 Euro |
| Versand | 5,95 Euro |
| Summe | 29,59 Euro |

Breadboard und Steckkabel nehmen wir aus dem Schulbestand. Stufe 3 und 4 brauchen keine neuen Teile, bis Stufe 5a läuft das Gerät über USB. Nicht im Budget sind der Vibrationsmotor mit Ansteuerung (3,72 Euro) und Stufe 5a, für die zurzeit kein Akku mit angegebener Schutzschaltung lieferbar ist. Beides bestellen wir nach, wenn die Schule Teile stellt oder der Versand nicht zum Budget zählt. Das klären wir mit A. Franz.

## Zeitplan

Entwurf mit der Annahme von etwa 16 Projektwochen im 2. Halbjahr, wird an die echten Termine angepasst:

| Zeit | Arbeit |
| --- | --- |
| vor Weihnachten | Vorüberlegungen, Bestellliste |
| Woche 1 bis 3 | Stufe 1 |
| Woche 2 bis 6 | Stufe 3, parallel |
| Woche 4 bis 6 | Stufe 2 |
| Woche 7 bis 10 | Stufe 4 |
| Woche 7 bis 9 | Stufe 5a, parallel |
| ab Woche 5 Probedruck, Woche 10 bis 13 | Stufe 5b |
| Woche 14 bis 15 | Tests, Fehler beheben |
| Woche 16 | Dokumentation abschließen, Präsentation |

## Team und Rollen

Vorschlag, wird im Team festgelegt:

| Person | Schwerpunkt |
| --- | --- |
| Jannis | Spiele, Eingabe, doom-nano-Port |
| Alex | Hardware-Aufbau, Stromversorgung, Gehäuse |
| Max | Bestellung, Vernetzung, Dashboard, Gehäuse |

Dokumentation und Tests machen alle.

## Hilfsmittel

- Arduino IDE 2 mit ESP32-Boardpaket, Bibliotheken für Display, MPU-6050 und MQTT
- Mosquitto und Node-RED auf einem Laptop
- Tinkercad oder Fusion 360 für das Gehäuse, 3D-Drucker (Schule oder Kontakt von Alex, noch zu klären)
- Git für Quelltexte und Versionen
- Multimeter und Lötkolben (Schule, noch zu klären)

## Qualitätssicherung

Nach jeder Stufe testen wir die zugehörigen Testfälle aus dem Projektplan (z. B. I2C-Scanner, Taster, Kippen, Akkumessung gegen Multimeter, Stromaufnahme, MQTT im Dashboard) und halten das Ergebnis im Projekttagebuch fest.

## Risiken

| Risiko | Gegenmaßnahme |
| --- | --- |
| MPU-6050 zurzeit nicht lieferbar | Lieferbares Modul mit Stiftleiste bei Reichelt (5,50 Euro) in der Bestellliste, Lieferbarkeit am Bestelltag prüfen |
| Port von doom-nano gelingt nicht | Erst Stufe 4, Projekt ist vorher vollständig |
| Budget reicht nicht | Vorhandene Teile nutzen, Stufe 5a notfalls später |
| Akku ohne Schutzschaltung | Nur Akku mit nachgewiesener Schutzschaltung bestellen |
| Schul-WLAN blockiert MQTT | Eigener Hotspot, Broker auf dem Laptop |
| Kein 3D-Drucker | Kontakt von Alex, sonst einfache Box |
