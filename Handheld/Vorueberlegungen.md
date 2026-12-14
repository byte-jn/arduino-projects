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
- Der Vibrationsmotor gibt bei Treffern und Spielende Rückmeldung.
- Punktzahlen kommen per MQTT im Dashboard an.

Kann (Stufe 4 bis 6):

- doom-nano läuft auf dem ESP32 mit Kippsteuerung.
- Das Gerät läuft mit Akku, zeigt den Akkustand an und geht bei Unterspannung in den Tiefschlaf.
- Die Elektronik sitzt in einem gedruckten Gehäuse.

## Kostenabschätzung

Erlaubt sind 20 bis 30 Euro pro Team. Preise von Berrybase und Reichelt vom 14.12.2026, Einzelpositionen im [Projektplan](README.md#kostenabschätzung):

| Umfang | Summe ohne Versand |
| --- | --- |
| Stufe 1 (ESP32, Display, Taster, Breadboard, Kabel) | 17,57 Euro |
| Stufe 2 (Lage-Sensor, Vibrationsmotor, Summer, Kleinteile) | 8,47 Euro |
| Stufe 3 und 4 | keine neuen Teile |
| Stufe 5a (Akku, Laden, Step-up, Schalter, Widerstände) | 12,75 Euro |
| Stufe 5b (Lochrasterplatine) | 1,32 Euro |
| Alles | 40,11 Euro |

Alle Summen enthalten den MPU-6050 (3,25 Euro), der zurzeit nicht lieferbar ist. Dazu kommt Versand: bei zwei Shops etwa 10,90 Euro (nicht geprüft). Selbst Stufe 1 und 2 ohne Breadboard und Kabel kosten mit Versand etwa 33,64 Euro. Unter 30 Euro bleiben wir nur, wenn wir vorhandene Teile der Schule und von Alex nutzen und nur bestellen, was fehlt. Was danach noch fehlt, betrifft Stufe 5a und wird notfalls später bestellt oder durch eine USB-Powerbank ersetzt. Ob Versand und Filament zu den 30 Euro zählen, klären wir mit A. Franz.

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
| MPU-6050 zurzeit nicht lieferbar | Schulbestand und Alex fragen, Lieferbarkeit am Bestelltag prüfen. Ersatz in den Shops nur für 19,90 Euro, notfalls Joystick |
| Port von doom-nano gelingt nicht | Erst Stufe 4, Projekt ist vorher vollständig |
| Budget reicht nicht | Vorhandene Teile nutzen, Stufe 5a notfalls später |
| Akku ohne Schutzschaltung | Nur Akku mit nachgewiesener Schutzschaltung bestellen |
| Schul-WLAN blockiert MQTT | Eigener Hotspot, Broker auf dem Laptop |
| Kein 3D-Drucker | Kontakt von Alex, sonst einfache Box |
