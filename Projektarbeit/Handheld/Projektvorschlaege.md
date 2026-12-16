# Projektarbeit LF07 - Vorschläge und Plan

Stand: 09.12.2026. Ausgangsidee: Doom auf dem Arduino.

Hinweis: Diese Datei ist der Stand vom 09.12.2026. Der "Plan für Vorschlag 5" (Arduino Uno mit PC-Gateway) ist überholt. Der aktuelle Plan (ESP32-Handheld) steht in [README.md](README.md).

## Anforderungen aus der Aufgabe

Grundlage: Aufgabenblatt "Erstellen einer Projektdokumentation" (A. Franz, 03.12.2026) und Beispielprojekt Gewächshaus, beides Unterlagen LF07.

- Cyberphysisches System nach dem Schema der Aufgabe: Sensor, Informationsverarbeitung, Aktor, Kommunikationssystem, Vernetzung
- Dokumentation mit Deckblatt, Verzeichnissen, Projektziel, Projektbeteiligten, Ausgangssituation
- Stückliste mit genauen Typenbezeichnungen und Datenblättern
- Softwarekomponenten, Schnittstellen und Softwarearchiv mit Versionen
- Kommunikationsprotokolle mit Begründung der Auswahl
- Abbildungen (Verkabelung, Fotos, Screenshots), Projekttagebuch, Bedienungsanweisung, Zusammenfassung
- Bestellung über die Bestellliste der Schule, zurzeit nur bei Berrybase und Reichelt

## Hardware für Doom

- Arduino Uno R3 (ATmega328P): 32 KB Flash, 2 KB SRAM. Das originale Doom läuft darauf nicht.
- Raspberry Pi Pico (RP2040): Doom läuft mit dem Shareware-WAD, CPU auf 270 MHz übertaktet.
- ESP32 mit PSRAM: Doom läuft als Proof of Concept (4 MiB Flash, 4 MiB PSRAM), Menüs stürzen teilweise ab.
- nRF52840: Doom läuft mit 256 KB RAM und externem QSPI-Speicher, etwa 30 FPS.

## Vorschläge

### Echtes Doom

1. **Doom pur auf ESP32-S3 oder Pico**
   - Hardware: ESP32-S3 mit PSRAM oder Raspberry Pi Pico, Display
   - Vorteil: echtes Spiel
   - Nachteil: kein Sensor, kein Aktor, keine Vernetzung, kaum Eigenleistung
   - Bewertung: passt nicht zur Aufgabe

2. **Doom auf ESP32-S3 als CPS**
   - Hardware: ESP32-S3 mit PSRAM, Display, Gyro oder Joystick, Vibrationsmotor oder LEDs
   - Vernetzung: WLAN auf dem Board, Spielwerte per MQTT an ein Node-RED-Dashboard
   - Vorteil: echtes Doom und alle Teile des CPS-Schemas
   - Nachteil: instabiler Port, wenig Rechenleistung neben Doom für WLAN und MQTT (nicht geprüft)
   - Risiko: hoch

3. **Doom auf Raspberry Pi Pico als CPS**
   - Hardware: Pico mit VGA oder LCD, Sensoren und Aktor wie bei 2
   - Vernetzung: Pico ohne WLAN, daher über PC oder zweiten Controller (Pico W nicht geprüft)
   - Nachteil: übertaktet, beide Kerne mit Doom ausgelastet
   - Risiko: mittel bis hoch

4. **Doom auf nRF52840 als CPS**
   - Hardware: nRF52840-Board (z. B. Adafruit CLUE) plus externer QSPI-Speicher
   - Vorteil: sparsam, etwa 30 FPS
   - Nachteil: aufwendiger Aufbau, Arduino Nano 33 BLE nicht bestätigt
   - Risiko: hoch

### Doom-artige Nachbauten auf dem Arduino Uno

5. **doom-nano auf Uno oder Nano als CPS (Empfehlung)**
   - Hardware: Arduino Uno, 128x64-I2C-OLED (SSD1306), Taster, Gyro oder Joystick, Vibrationsmotor oder LEDs
   - Vernetzung: Uno sendet Spielwerte seriell an den PC, ein Python-Skript gibt sie per MQTT an ein Dashboard weiter (alternativ ESP32 als Gateway)
   - Vorteil: günstig, läuft auf dem Unterrichtsboard, viel Eigenleistung, Edge und Gateway klar getrennt
   - Nachteil: kein echtes Doom, sondern ein Raycaster im Doom-Stil; 2 KB RAM sind knapp (nicht geprüft), Ausweichlösung Arduino Mega (8 KB SRAM)
   - Risiko: niedrig bis mittel

6. **doom-avr auf dem Uno als CPS**
   - Wie 5, laut Projektseite mit der Levelgeometrie von E1M1 (nicht geprüft)
   - Projekt neuer und weniger verbreitet als doom-nano
   - Risiko: mittel

### Ohne Doom

7. **Reaktionsspiel mit Online-Highscore**
   - Baut auf dem Reaktionstest vom 16.09.2026 auf
   - Sensoren als Eingabe, LEDs oder Summer als Aktor, Highscore per MQTT auf ein Dashboard
   - Vorteil: vorhandener Code, passt sicher zur Aufgabe
   - Nachteil: weniger auffällig als Doom

## Plan für Vorschlag 5 (doom-nano)

### Systemaufbau

| Teil | Komponente | Aufgabe |
| --- | --- | --- |
| Sensor | Gyro (z. B. MPU6050) oder Joystick, Taster | Steuerung des Spielers |
| Verarbeitung (Edge) | Arduino Uno mit doom-nano | Spiel, Auswertung der Sensoren |
| Aktor | Vibrationsmotor mit Transistor, LEDs | Rückmeldung bei Treffer oder Schaden |
| Anzeige | OLED 128x64, I2C | Spielbild |
| Gateway | PC mit Python-Skript (oder ESP32) | Serielle Daten lesen, per MQTT senden |
| Vernetzung | MQTT-Broker, Node-RED-Dashboard | Spielwerte anzeigen (Leben, Munition, Treffer, Spielzeit) |

### Phase 0: Abklären

- Mit A. Franz klären, ob ein Spiel als CPS-Projekt angenommen wird
- Team, Rollen und Abgabetermin festhalten
- Lizenz von doom-nano prüfen (für Softwarearchiv und Dokumentation)

### Phase 1: Machbarkeitstest

- doom-nano mit OLED und Tastern auf dem Uno aufbauen und flashen
- Speicherbelegung (Flash, SRAM) aus der Arduino IDE notieren
- Probehalber Sensorcode ergänzen und prüfen, ob der RAM reicht
- Entscheidung: Uno oder Mega

### Phase 2: Material

- Stückliste mit genauen Typenbezeichnungen und Datenblättern erstellen
- Bestellung über die Bestellliste der Schule (Berrybase, Reichelt)

### Phase 3: Sensoren als Steuerung

- Gyro oder Joystick einlesen und in die Steuerung der Engine einbauen
- Werte glätten (gleitender Mittelwert) und kalibrieren

### Phase 4: Aktor

- Vibrationsmotor oder LEDs bei Treffer oder Schaden ansteuern

### Phase 5: Kommunikation

- Uno sendet Spielwerte mit Zeitstempel (Millisekunden) über die serielle Schnittstelle
- Python-Skript am PC liest die Werte, ergänzt Datum und Uhrzeit und sendet sie per MQTT
- Node-RED-Dashboard zeigt die Werte an
- Protokollauswahl begründen (seriell zwischen Uno und PC, MQTT zwischen PC und Dashboard)

### Phase 6: Test

- Gesamtsystem testen, Fehler im Projekttagebuch festhalten

### Phase 7: Dokumentation

- Gliederung nach dem Aufgabenblatt "Erstellen einer Projektdokumentation"
- Blockdiagramm, Verkabelungsplan, Fotos, Screenshots
- Projekttagebuch ab Phase 0 laufend führen

### Risiken

- SRAM des Uno reicht nicht: Wechsel auf Arduino Mega
- Spiel wird nicht als CPS akzeptiert: Wechsel auf Vorschlag 7
- Lieferzeit der Bauteile: früh bestellen

## Quellen

- doom-nano: https://github.com/daveruiz/doom-nano
- doom-avr: https://hackaday.io/project/206181-doom-avr
- rp2040-doom: https://github.com/kilograham/rp2040-doom
- esp32-doom: https://github.com/espressif/esp32-doom
- ESP-DOOM: https://github.com/rear16/ESP-DOOM
- Doom auf nRF52840: https://hackaday.io/project/181224
- Doom auf EFR32xG24: https://github.com/next-hack/MG24_Doom_BLE
- Arduino Uno: https://www.wikipedia.org/wiki/Arduino_Uno
