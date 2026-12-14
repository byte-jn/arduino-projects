# Projektplan: Handheld-Spielkonsole mit ESP32

Projektarbeit LF07 - Cyberphysische Systeme. Team: Jannis, Alex, Max. Stand: 14.12.2026.

Grundlage: Aufgabenblatt "Erstellen einer Projektdokumentation" (A. Franz, 03.12.2026, Unterlagen LF07), Vorschläge in [Projektvorschlaege.md](Projektvorschlaege.md), Idee von Alex (Handheld mit Arcade-Spielen, Gehäuse aus dem 3D-Drucker), E-Mail von A. Franz an die 11ITS3 (Dezember 2026).

## Rahmen

Vorgaben aus der E-Mail von A. Franz:

- Größeres Projekt im 2. Halbjahr, Teams mit 1 bis 3 Personen.
- Kosten pro Team 20 bis höchstens 30 Euro. Vieles ist in der Schule schon vorhanden.
- Die Materialbestellliste muss vor Weihnachten abgegeben werden.
- Die Dokumentation der Vorüberlegungen fließt in die Bewertung des 1. Halbjahres ein. Sie hat eine ähnliche Funktion wie der Projektantrag bei der IHK. Form und Inhalt bespricht A. Franz noch, eine Vorlage kommt auf die Lernplattform. Unser Entwurf: [Vorueberlegungen.md](Vorueberlegungen.md).
- Das Projekt soll in sinnvolle Ausbaustufen geteilt werden, die Reihenfolge wird dokumentiert.
- Umfang eines Halbjahresprojekts: nicht zu groß, aber auch nicht zu einfach.
- Eine Verbindung mit LF09 ist erwünscht.

## Projektziel

Eine tragbare Spielkonsole mit eigenem Gehäuse, auf der ein Doom-ähnliches Spiel und ein selbst entwickeltes Labyrinth-Spiel laufen. Gesteuert wird durch Kippen der Konsole und über Taster. Die Konsole gibt Rückmeldung per Vibration, misst ihren Akkustand und sendet Spielwerte und Highscores per WLAN an ein Dashboard.

Damit erfüllt das Projekt das Schema der Aufgabe: Sensor, Informationsverarbeitung, Aktor, Kommunikationssystem und Mensch-Maschine-Schnittstelle.

## Einordnung als cyberphysisches System

| Teil im Schema der Aufgabe | Umsetzung |
| --- | --- |
| Sensor | Beschleunigungs- und Drehratensensor (Neigung der Konsole), Taster, Akkuspannung |
| Informationsverarbeitung | ESP32: Spiele, Auswertung der Sensoren, Glättung, Kalibrierung |
| Aktor | Vibrationsmotor, Summer |
| Mensch-Maschine-Schnittstelle | Display, Taster, Kippsteuerung |
| Kommunikationssystem | WLAN, MQTT zum Broker |
| Vernetztes System | Broker und Dashboard (Highscores, Akkustand, Status) |
| Energieversorgung | LiPo-Akku mit Ladeschaltung |

Verbindung mit LF09: Der Vernetzungsteil (WLAN, IP-Adressen, MQTT-Broker im Netz, eigener Hotspot für die Präsentation) ist die Brücke zur Netzwerktechnik.

## Systemüberblick

```mermaid
flowchart LR
  subgraph Handheld
    GYRO[MPU-6050<br>Neigung] -->|I2C| ESP[ESP32]
    BTN[6 Taster] -->|GPIO| ESP
    AKKU[LiPo-Akku] --> LADE[TP4056 Laden] --> BOOST[Step-up 5 V] --> ESP
    AKKU -->|Spannungsteiler, ADC1| ESP
    ESP -->|I2C| OLED[OLED 128x64]
    ESP -->|GPIO, Transistor| VIB[Vibrationsmotor]
    ESP -->|PWM| BUZ[Summer]
  end
  ESP -->|WLAN, MQTT| BROKER[MQTT-Broker<br>Mosquitto]
  BROKER --> NR[Node-RED<br>Dashboard]
  NR --> USER[Browser / Handy]
```

## Varianten für das Doom-Spiel

| | A: doom-nano (Empfehlung) | B: echtes Doom mit Retro-Go |
| --- | --- | --- |
| Was | Raycasting-Engine im Doom-Stil, kein echtes Doom | Echtes Doom über die Firmware Retro-Go |
| Hardware | ESP32 + OLED 128x64 (SSD1306, I2C) | ESP32-S3 (z. B. Arduino Nano ESP32) + Farbdisplay 320x240 |
| Werkzeug | Arduino IDE | Retro-Go-Firmware kompilieren und flashen, Werkzeug noch offen |
| Eigene Sensoren und MQTT | Einfach einzubauen, eigener Code | Aufwendig, Eingriff in fremde Firmware |
| Eigenleistung | Hoch (Port, Steuerung, zweites Spiel) | Gering beim Spiel, hoch beim Einbau |
| Risiko | Port von AVR auf ESP32 | Integration, Displayansteuerung, Speicher |

Entscheidung: Variante A. Variante B bleibt eine optionale Ausbaustufe, wenn alles andere früh fertig ist (siehe [Ausbaustufen](#ausbaustufen)).

Hinweise zu doom-nano: Auf dem Uno belegt es etwa 99 % des Programmspeichers und läuft mit bis zu 14 FPS. Die Display-Ansteuerung ist eine angepasste SSD1306-Bibliothek von Adafruit. Eine Lizenz ist im Repository nicht angegeben (siehe Risiken).

## Ausbaustufen

Nach jeder Stufe gibt es ein lauffähiges Gerät, das man vorzeigen kann. Stufe 1 bis 3 sind der Kern: Danach sind Sensor, Aktor, Informationsverarbeitung und Kommunikation erfüllt. Stufe 4 und 5 bauen das Gerät aus, Stufe 6 ist optional.

| Stufe | Inhalt | Ergebnis | Neue Teile |
| --- | --- | --- | --- |
| 1. Basis | ESP32, OLED, Taster, Menü, eigenes Labyrinth-Spiel | Spiel läuft auf dem Breadboard | ESP32, OLED, Taster |
| 2. CPS-Kern | Kippsteuerung mit MPU-6050 (Glättung, Kalibrierung), Vibrationsmotor, Summer | Steuerung durch Kippen, Rückmeldung per Vibration | MPU-6050, Motor mit Transistor, Diode, Widerstand, Summer |
| 3. Vernetzung | WLAN, MQTT, Broker, Node-RED-Dashboard | Highscores und Status im Dashboard | keine |
| 4. Doom | doom-nano auf den ESP32 portieren, Kippsteuerung anbinden | Zweites Spiel im Doom-Stil | keine |
| 5. Mobil | Akku, Ladeschaltung, Step-up, Akkumessung, Lochrasterplatine, Gehäuse aus dem 3D-Drucker | Fertiges Handheld ohne Kabel | Akku, Lademodul, Step-up, Schalter, Widerstände, Platine, Filament |
| 6. Optional | Echtes Doom mit Retro-Go auf einem ESP32-S3 | Ausblick, nur wenn Zeit bleibt | ESP32-S3, Farbdisplay (nicht im Budget) |

Begründung der Reihenfolge:

- Stufe 1 zuerst, weil alles andere darauf aufbaut und das eigene Spiel ohne fremden Code sicher machbar ist.
- Stufe 2 vor der Vernetzung, weil Sensor und Aktor den Kern eines cyberphysischen Systems bilden.
- Stufe 3 vor Doom, weil die Kommunikation zur Aufgabe gehört, Doom dagegen nicht.
- Stufe 4 erst danach, weil der Port von doom-nano das größte technische Risiko ist. Scheitert er, ist das Projekt trotzdem vollständig.
- Stufe 5 am Ende, weil Gehäuse und Platine erst geplant werden können, wenn die Schaltung feststeht. Bis dahin läuft das Gerät über USB.

## Stückliste

Typen sind Vorschläge. Vor der Bestellung genaue Bezeichnung, Datenblatt und Lieferbarkeit bei Berrybase oder Reichelt prüfen und in die Bestellliste der Schule (Unterlagen LF07) eintragen.

| Anzahl | Teil | Vorschlag Typ | Zweck | Hinweis |
| --- | --- | --- | --- | --- |
| 1 | Mikrocontroller | ESP32-DevKitC (ESP32-WROOM-32) | Rechner mit WLAN | Für Variante B stattdessen ESP32-S3 mit PSRAM |
| 1 | Display | OLED 0,96", 128x64, I2C, SSD1306 | Spielbild | Auf Controller SSD1306 achten, 1,3"-Module haben oft SH1106 |
| 1 | Lage-Sensor | MPU-6050 (Modul GY-521) | Kippsteuerung | I2C, gleicher Bus wie das Display |
| 6 | Taster | Kurzhubtaster 6x6 mm | Steuerkreuz, A, B | |
| 1 | Vibrationsmotor | Münz-Vibrationsmotor 3 V | Rückmeldung | Stromaufnahme aus Datenblatt prüfen |
| 1 | Transistor | NPN, z. B. BC337 oder 2N2222 | Motor schalten | Pin des ESP32 nicht direkt belasten |
| 1 | Diode | 1N4148 | Freilaufdiode am Motor | |
| 1 | Widerstand | 1 kOhm | Basiswiderstand | |
| 1 | Summer | Passiver Piezo-Summer | Ton | Optional |
| 1 | Akku | LiPo 3,7 V, ca. 1000 mAh, mit Schutzschaltung | Mobile Versorgung | Größe passend zum Gehäuse wählen |
| 1 | Lademodul | TP4056 oder TC4056A, USB | Akku laden | In den Shops ist kein Schutzbaustein (DW01) angegeben, dann muss der Akku selbst geschützt sein |
| 1 | Spannungswandler | Step-up mit festen 5 V (MT3608 in beiden Shops nicht erhältlich) | ESP32 über 5-V-Pin versorgen | Ausgangsstrom bis 600 mA, Gesamtstrom prüfen |
| 1 | Schalter | Schiebeschalter | Ein/Aus | |
| 2 | Widerstand | 100 kOhm | Spannungsteiler Akkumessung | |
| 1 | Breadboard + Jumperkabel | | Prototyp | Evtl. von der Schule |
| 1 | Lochrasterplatine | | Fester Aufbau | |
| - | Kleinteile | Schrauben, Kabel, Schrumpfschlauch | Gehäuse und Verdrahtung | |
| - | Filament | PLA | Gehäuse | 3D-Drucker in der Schule klären |

## Kostenabschätzung

Preise von Berrybase und Reichelt, abgerufen am 14.12.2026, brutto inklusive Mehrwertsteuer, ohne Versand. Je Teil das günstigste passende Angebot. "Seite" heißt auf der Produktseite gelesen, "Liste" nur in der Suchergebnisliste gesehen.

| Teil | Stufe | Shop | Artikel | Anzahl | Preis | Gesamt | Geprüft |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ESP32-Board | 1 | Berrybase | [ESP32 NodeMCU Development Board](https://www.berrybase.de/esp32-nodemcu-development-board) (ESP-WROOM-32, Stiftleisten nicht eingelötet) | 1 | 6,80 | 6,80 | Seite |
| OLED 0,96" SSD1306 I2C | 1 | Reichelt | [DEBO OLED2 0.96](https://www.reichelt.de/de/de/shop/produkt/entwicklerboards_-_display_0_96_oled-display_ssd1306-266107) | 1 | 6,99 | 6,99 | Seite |
| Taster 6x6 mm | 1 | Berrybase | [Kurzhubtaster 6x6 mm, H 7 mm](https://www.berrybase.de/kurzhubtaster-vertikale-printmontage-6x6mm-h-7mm) | 6 | 0,08 | 0,48 | Seite |
| Breadboard 830 | 1 | Berrybase | [Breadboard mit 830 Kontakten](https://www.berrybase.de/breadboard-mit-830-kontakten) | 1 | 1,90 | 1,90 | Seite |
| Jumperkabel | 1 | Berrybase | [Jumper-Kabel-Set, 65 Stück](https://www.berrybase.de/jumper-kabel-kit-set-mit-65-kabeln-in-4-laengen-fuer-breadboards) | 1 | 1,40 | 1,40 | Seite |
| MPU-6050 | 2 | Reichelt | [DEBO MPU-6050](https://www.reichelt.de/de/de/shop/produkt/entwicklerboards_-_beschleunigung_gyroskop_3-achsen_mpu-6050-282539) | 1 | 3,25 | 3,25 | Seite, zurzeit nicht lieferbar |
| Vibrationsmotor 3 V | 2 | Reichelt | [VM 0610 A 3.0](https://www.reichelt.de/de/de/shop/produkt/vibrationsmotor_3_v_150_ma_10_000_u_min-152129) (150 mA) | 1 | 3,50 | 3,50 | Liste |
| Transistor NPN | 2 | Reichelt | [BC 337-25](https://www.reichelt.de/de/de/shop/produkt/bipolartransistor_npn_45v_0_8a_0_625w_to-92-219081) | 1 | 0,05 | 0,05 | Liste |
| Diode 1N4148 | 2 | Reichelt | [1N 4148](https://www.reichelt.de/de/de/shop/produkt/schalt-diode_100_v_150_ma_do-35-1730) | 1 | 0,02 | 0,02 | Liste |
| Widerstand 1 kOhm | 2 | Berrybase | [Metallschicht 1,0 kOhm](https://www.berrybase.de/metallschichtwiderstand-1-0-kohm-1-4w-1-0207-axial-durchsteckmontage) | 1 | 0,05 | 0,05 | Seite |
| Summer passiv | 2 | Reichelt | [DEBO BUZZER P1](https://www.reichelt.de/de/de/shop/produkt/entwicklerboards_-_summer_passiv-282661) | 1 | 1,60 | 1,60 | Seite |
| LiPo-Akku 3,7 V | 5 | Reichelt | [RD XT 900 S1](https://www.reichelt.de/de/de/shop/produkt/akku-pack_li-polymer_3_7_v_900_mah-336953) (900 mAh, Schutzschaltung nicht angegeben) | 1 | 8,75 | 8,75 | Seite |
| Lademodul | 5 | Berrybase | [Ladeplatine 3,7 V, USB-C, 1000 mA](https://www.berrybase.de/ladeplatine-fuer-3-7v-liion-lipo-akkus-mit-ausgang-usb-type-c-buchse-loetpads-1000ma) (TC4056A) | 1 | 1,40 | 1,40 | Seite |
| Step-up 5 V | 5 | Reichelt | [DEBO DCDC BOOST](https://www.reichelt.de/de/de/shop/produkt/entwicklerboards_-_spannungsregler_0_9_5_v_dc_dc-wandler_m25-282574) (fest 5 V, bis 600 mA) | 1 | 1,80 | 1,80 | Seite |
| Schiebeschalter | 5 | Berrybase | [Schiebeschalter 8,6x4,3 mm](https://www.berrybase.de/schiebeschalter-printmontage-on-on-2-stellig-8.6x4.3x4mm-gerade) | 1 | 0,70 | 0,70 | Seite |
| Widerstand 100 kOhm | 5 | Berrybase | [Metallschicht 100 kOhm](https://www.berrybase.de/metallschichtwiderstand-100-0-kohm-1-4w-1-0207-axial-durchsteckmontage) | 2 | 0,05 | 0,10 | Seite |
| Lochrasterplatine | 5 | Reichelt | [H25PR050, 50x100 mm](https://www.reichelt.de/de/de/shop/produkt/lochrasterplatine_hartpapier_50x100mm-8268) | 1 | 1,32 | 1,32 | Liste |

Summen ohne Versand:

| Umfang | Summe |
| --- | --- |
| Stufe 1 (Basis) | 17,57 Euro |
| Stufe 2 (CPS-Kern) | 8,47 Euro |
| Stufe 5 (Mobil) | 14,07 Euro |
| Alles | 40,11 Euro |
| Alles ohne Breadboard und Kabel (falls von der Schule) | 36,81 Euro |
| Stufe 1 und 2 ohne Breadboard und Kabel | 22,74 Euro |

Folgerungen:

- Alles zu bestellen liegt über der Grenze von 30 Euro. Mit vorhandenen Teilen der Schule (Breadboard, Kabel, Widerstände, Taster, evtl. ESP32 oder MPU-6050) kann es passen. Das müssen wir vor der Bestellung klären.
- Stufe 3 und 4 brauchen keine neuen Teile. Mosquitto und Node-RED laufen auf einem Laptop.
- Versand ist nicht eingerechnet: Reichelt ab 5,95 Euro, Berrybase laut Suchergebnis 4,95 Euro (beides nicht auf der Shopseite geprüft). Ob die Schule die Bestellungen der Teams bündelt, ist offen. Bei Bestellung über nur einen Shop fällt der Versand nur einmal an.
- Filament für das Gehäuse ist nicht eingerechnet.
- Nicht lieferbar oder nicht wie geplant: Das MPU-6050 bei Reichelt ist zurzeit nicht lieferbar, bei Berrybase gibt es nur ein Makeblock-Modul für 19,90 Euro. Ein MT3608 gibt es in beiden Shops nicht, deshalb ein fester 5-V-Wandler. Einen LiPo mit 1000 mAh gibt es nur bei Reichelt mit 900 mAh, eine Schutzschaltung ist dort nicht angegeben. Bei keinem Lademodul ist der Schutzbaustein DW01 genannt.
- Das ESP32-Board von Berrybase kommt ohne eingelötete Stiftleisten. Fürs Breadboard müssen wir sie einlöten.

## Pinbelegung

Die genaue Belegung legen wir nach dem Kauf anhand des Pinouts des Boards fest. Regeln für den ESP32 (DevKitC):

- Akkumessung nur an einem ADC1-Pin (GPIO 32 bis 39). ADC2 ist belegt, solange WLAN läuft.
- GPIO 34 bis 39 sind nur Eingänge. Gut für die Akkumessung, für Taster nur mit externem Pull-up-Widerstand.
- GPIO 6 bis 11 hängen am Flash-Speicher und bleiben frei.
- Strapping-Pins (u. a. GPIO 0, 2, 12, 15) beeinflussen den Start und bleiben möglichst frei.
- I2C für Display und MPU-6050 gemeinsam. Die Adressen sind meist 0x3C (Display) und 0x68 (MPU-6050), mit einem I2C-Scanner prüfen.

Vorschlag zum Start (am Board prüfen):

| Funktion | GPIO |
| --- | --- |
| I2C SDA / SCL | 21 / 22 |
| Taster oben, unten, links, rechts | 32, 33, 25, 26 (interner Pull-up) |
| Taster A, B | 27, 14 (interner Pull-up) |
| Vibrationsmotor (über Transistor) | 13 |
| Summer | 4 |
| Akkuspannung (Spannungsteiler) | 35 |

## Stromversorgung

Kette: Akku -> TP4056 (Laden und Schutz) -> Schalter -> Step-up 5 V -> 5-V-Pin des ESP32. Display und MPU-6050 hängen am 3,3-V-Pin des Boards.

- Akkuspannung liegt zwischen etwa 3,0 und 4,2 V. Der Spannungsteiler 100 kOhm / 100 kOhm halbiert sie auf höchstens 2,1 V für den ADC.
- Nicht gleichzeitig Akku und USB des ESP32 anschließen, ohne die Schaltung des Boards geprüft zu haben (Rückspeisung).
- Abgleich mit der Aufgabe "Stromversorgung" aus dem Unterricht (Unterlagen LF07).

## Software

### Werkzeuge

| Werkzeug | Zweck |
| --- | --- |
| Arduino IDE 2 mit ESP32-Boardpaket | Programmierung des ESP32 |
| Bibliothek für SSD1306 (z. B. Adafruit SSD1306 oder U8g2) | Display |
| Bibliothek für MPU-6050 (z. B. Adafruit MPU6050) | Lage-Sensor |
| PubSubClient | MQTT-Client auf dem ESP32 |
| Mosquitto | MQTT-Broker auf einem Laptop, Einrichtung wie in [LaptopKuehlung_Bridge](../LaptopKuehlung_Bridge/) (Docker) |
| Node-RED mit Dashboard | Anzeige von Highscores und Status |
| Tinkercad oder Fusion 360 | Gehäuse |
| Git | Quelltexte und Versionen für das Softwarearchiv |

Versionen aller Werkzeuge und Bibliotheken notieren, die Aufgabe verlangt sie im Softwarearchiv.

### Aufbau des Programms

| Datei | Aufgabe |
| --- | --- |
| `Handheld.ino` | Start, Hauptschleife, Zustände |
| `config.h` | Pins, Schwellwerte, Topics |
| `secrets.h` | WLAN-Zugang und Broker-Adresse, nicht in Git und Doku |
| `input.cpp/.h` | Taster entprellen, Neigung lesen, glätten, kalibrieren |
| `feedback.cpp/.h` | Vibrationsmuster und Töne |
| `power.cpp/.h` | Akkuspannung messen und umrechnen |
| `net.cpp/.h` | WLAN, MQTT, Zeit per NTP, Puffer bei fehlender Verbindung |
| `menu.cpp/.h` | Spielauswahl, Highscores, Kalibrierung |
| `game_doom.cpp/.h` | Port von doom-nano |
| `game_maze.cpp/.h` | Eigenes Labyrinth-Spiel |

### Programmablauf

1. Start: Display, Sensoren und WLAN einrichten. Ohne WLAN geht es offline weiter.
2. Menü: Spiel wählen, Highscores ansehen, Steuerung kalibrieren.
3. Spiel läuft: Eingaben lesen, Spiel berechnen, Bild zeichnen, Rückmeldung ausgeben.
4. Spielende: Punktzahl anzeigen, per MQTT senden, zurück ins Menü.
5. Nebenbei alle 30 s: Akkustand und Status senden.

### Eingabe

- Taster mit Entprellung (z. B. 20 ms Sperrzeit), interne Pull-ups.
- Neigung aus dem Beschleunigungssensor: Winkel nach vorne/hinten und links/rechts berechnen.
- Glättung mit gleitendem Mittelwert, wie in der Aufgabe "Arduino und Sensoren".
- Kalibrierung im Menü: Konsole gerade halten, Nullwerte speichern.
- Totzone um die Nulllage, damit die Figur bei ruhiger Hand stehen bleibt.
- Für doom-nano: Kippen links/rechts dreht, vor/zurück läuft, Taster A schießt.

### doom-nano auf den ESP32 bringen

1. Code aus dem Repository laden und auf dem Uno einmal original testen.
2. AVR-spezifische Stellen suchen (Speicherzugriffe, Pin-Funktionen, Timer) und für den ESP32 anpassen. Der vorhandene Port für das ESPboy (ESP8266) dient als Vorlage.
3. Eingabe der 4 Taster durch unser Modul `input` ersetzen.
4. Treffer und Schaden an `feedback` und das Spielende an `net` melden.

### Eigenes Labyrinth-Spiel

- Spielfeld aus Kacheln, z. B. 16 x 8 Kacheln zu 8 x 8 Pixel auf 128 x 64.
- Figur sammelt Punkte ein, Gegner verfolgen sie mit einfacher Logik (Richtung zur Figur, zufällige Abweichung).
- Steuerung über Kippen oder Steuerkreuz, umschaltbar im Menü.
- Vibration bei Treffer durch einen Gegner, Ton beim Einsammeln.
- Name und Grafik selbst gestalten, nicht das Original nachbauen.

### Rückmeldung

| Ereignis | Vibration | Ton |
| --- | --- | --- |
| Treffer, Schaden | kurz (100 ms) | tief |
| Spielende | lang (500 ms) | Tonfolge |
| Neuer Highscore | 3 x kurz | hoch |
| Akku schwach | 2 x kurz beim Menüaufruf | - |

### Akkustand

- Spannung am ADC1-Pin messen, mehrere Messungen mitteln, mit dem Teilerverhältnis zurückrechnen.
- Mit einem Multimeter vergleichen und eine Korrekturtabelle anlegen (Kalibrierung wie in der Aufgabe "Arduino und Sensoren").
- Anzeige im Menü in Prozent, Warnung unter etwa 3,4 V.

### Vernetzung

MQTT-Topics:

| Topic | Inhalt | Wann |
| --- | --- | --- |
| `lf07/handheld/status` | online / offline (Last Will) | Verbindungsaufbau, Abbruch |
| `lf07/handheld/battery` | Spannung und Prozent | alle 30 s |
| `lf07/handheld/score` | Spiel, Punkte, Spielzeit, Zeitstempel | Spielende |
| `lf07/handheld/event` | Ereignisse wie neuer Highscore | bei Bedarf |

Beispiel für eine Nachricht auf `lf07/handheld/score`:

```json
{ "game": "maze", "score": 1240, "duration_s": 95, "time": "2027-01-20T10:15:00" }
```

- Zeitstempel über NTP, sobald WLAN da ist.
- Ohne Verbindung die letzten Ergebnisse zwischenspeichern und später senden.
- Für die Präsentation einen eigenen Hotspot (Handy) und den Broker auf einem Laptop nutzen, falls das Schul-WLAN Geräte voneinander trennt oder Ports sperrt.

### Dashboard

- Node-RED abonniert die Topics vom Broker.
- Anzeige: Highscore-Tabelle je Spiel, Akkustand als Anzeige, Online-Status, Verlauf der letzten Spiele.

## Kommunikationsprotokolle

| Verbindung | Protokoll | Begründung |
| --- | --- | --- |
| ESP32 - Display, MPU-6050 | I2C | Zwei Leitungen für beide Bausteine, von den Modulen vorgegeben |
| ESP32 - Taster, Motor, Summer | GPIO, PWM | Einfache digitale Signale |
| ESP32 - PC (Entwicklung) | USB, seriell | Programmieren, Ausgaben im Serial Monitor |
| ESP32 - Broker | MQTT über TCP/IP im WLAN | Leichtgewichtig, Publish/Subscribe, im Unterricht behandelt |
| Broker - Dashboard | MQTT | Node-RED abonniert die Topics |

## Gehäuse

- Maße erst nach dem Prototyp festlegen: Display, Taster, Akku, Platine messen.
- Öffnungen für Display, Taster, USB-Ladebuchse, Schalter, evtl. Lautsprecherloch.
- Zweiteilig mit Schrauben, damit man an die Elektronik kommt.
- Erst ein Probestück drucken, um Taster und Display anzupassen.
- 3D-Drucker der Schule oder Kontakt von Alex.

## Arbeitspakete

Verantwortliche sind ein Vorschlag, das Team legt sie fest.

| Phase | Aufgaben | Ergebnis | Vorschlag | Termin |
| --- | --- | --- | --- | --- |
| 0. Vorüberlegungen | Themeneingrenzung, Ausbaustufen, Kostenabschätzung, [Vorueberlegungen.md](Vorueberlegungen.md), Projekt bei A. Franz vorstellen | Freigabe, Doku für die Bewertung | alle | vor Weihnachten |
| 1. Bestellung | Klären, was Schule und Alex schon haben, Bestellliste mit Datenblättern ausfüllen | Bestellliste abgegeben | Max | vor Weihnachten |
| 2. Machbarkeit | doom-nano auf einem Uno testen, falls ein OLED 128x64 vorhanden ist | Einschätzung, ob Stufe 4 realistisch ist | Jannis | parallel zu Phase 1, hält die Bestellung nicht auf |
| 3. Stufe 1 | Aufbau auf dem Breadboard, I2C-Scanner, Taster, Menü, Labyrinth-Spiel | Spiel läuft | Alex, Jannis | 2. Halbjahr |
| 4. Stufe 2 | Modul `input` mit Glättung und Kalibrierung, Vibration, Ton | Kippsteuerung, Rückmeldung | Jannis, Alex | 2. Halbjahr |
| 5. Stufe 3 | WLAN, MQTT, Broker, Node-RED-Dashboard | Highscores im Dashboard | Max | 2. Halbjahr |
| 6. Stufe 4 | doom-nano-Port | Zweites Spiel | Jannis, Max | 2. Halbjahr |
| 7. Stufe 5 | Akku, Laden, Step-up, Akkumessung, Platine, Gehäuse | Fertiges Gerät | Alex | 2. Halbjahr |
| 8. Test | Testfälle durchgehen, Fehler beheben | Testprotokoll | alle | nach jeder Stufe, Abschluss am Ende |
| 9. Doku | laufend ab Phase 0, Abschluss am Ende | Projektdokumentation | alle | laufend |

## Tests

| Test | Erwartung |
| --- | --- |
| I2C-Scanner | Display und MPU-6050 werden gefunden |
| Taster | Jeder Druck wird genau einmal erkannt |
| Kippen | Figur bewegt sich in die richtige Richtung, steht in Ruhelage still |
| Vibration, Ton | Muster wie in der Tabelle |
| Akkumessung | Abweichung zum Multimeter unter 0,1 V |
| WLAN weg | Spiel läuft weiter, Ergebnisse werden später gesendet |
| MQTT | Ergebnis erscheint im Dashboard mit richtigem Zeitstempel |
| Akkubetrieb | Laufzeit messen und dokumentieren |
| Laden | Akku lädt über USB, Gerät bleibt bedienbar |

## Risiken

| Risiko | Folge | Gegenmaßnahme |
| --- | --- | --- |
| A. Franz akzeptiert kein Spiel | Projekt muss neu geplant werden | Phase 0 zuerst, CPS-Teile betonen |
| Port von doom-nano dauert zu lange | Zeitverzug | Doom ist erst Stufe 4, das Projekt ist nach Stufe 3 schon vollständig |
| Zeit im Halbjahr wird knapp | Gerät nicht fertig | Ausbaustufen: Nach jeder Stufe gibt es ein vorzeigbares Ergebnis, spätere Stufen fallen notfalls weg |
| Bestellliste kommt zu spät | Teile fehlen zu Beginn des 2. Halbjahres | Bestellung vor Weihnachten, unabhängig vom doom-nano-Test |
| Lizenz von doom-nano unklar | Probleme beim Veröffentlichen des Quelltexts | Nur für die Schule nutzen, im Softwarearchiv auf das Original verweisen, eigene Änderungen getrennt halten, evtl. Autor fragen |
| Schul-WLAN blockiert MQTT | Kein Dashboard in der Präsentation | Eigener Hotspot, Broker auf Laptop |
| Budget von 30 Euro reicht nicht | Teile fehlen | Vorhandene Teile der Schule und von Alex nutzen, nur Fehlendes bestellen, Teile der Stufe 5 notfalls weglassen (siehe Kostenabschätzung) |
| Kein 3D-Drucker | Kein Gehäuse | Kontakt von Alex, sonst Gehäuse aus Holz oder Kunststoffbox |
| Akku falsch angeschlossen | Schaden an Akku oder Board | Lademodul mit Schutzschaltung, Polarität prüfen, erst mit Labornetzteil oder USB testen |

## Offene Fragen

- Welche Teile hat die Schule schon da (Breadboard, Kabel, Widerstände, Taster, Sensoren)?
- Welches Board hat Alex (Typ genau)?
- Hat die Schule einen 3D-Drucker, den wir nutzen dürfen?
- Welche Form sollen die Vorüberlegungen haben (Vorlage auf der Lernplattform abwarten)?
- Bis wann sind Abgabe und Präsentation im 2. Halbjahr?
- Wer übernimmt welche Arbeitspakete?

## Gliederung der Dokumentation

Nach dem Aufgabenblatt "Erstellen einer Projektdokumentation":

| Abschnitt der Aufgabe | Inhalt bei uns |
| --- | --- |
| Deckblatt, Verzeichnisse | Titel, Team, Zeitraum, Foto der Konsole |
| Projektziel | Abschnitt "Projektziel" dieses Plans |
| Projektbeteiligte | Namen und Rollen aus den Arbeitspaketen |
| Ausgangssituation | Vorkenntnisse, Arduino-Unterricht, doom-nano als Grundlage |
| Stückliste | Tabelle mit genauen Typen und Datenblättern |
| Softwarekomponenten | Modultabelle und Blockdiagramm |
| Softwarearchiv | Quelltexte, Plattform, Versionen der Bibliotheken |
| Kommunikationsprotokolle | Tabelle mit Begründung |
| Projektabbildungen | Verkabelungsplan, Fotos, Screenshots des Dashboards |
| Projekttagebuch | Wer hat wann was gemacht, Probleme und Lösungen |
| Bedienungsanweisung | Einschalten, Laden, Kalibrieren, Spielen, Dashboard öffnen |
| Zusammenfassung | Rückblick, Fehler, Ausbaustufen (z. B. echtes Doom mit Retro-Go) |

## Quellen

| Quelle | Inhalt | Geprüft |
| --- | --- | --- |
| https://github.com/daveruiz/doom-nano | doom-nano: Hardware, 99 % Programmspeicher, bis 14 FPS, keine Lizenz angegeben | gelesen |
| https://hackaday.io/project/164830/log/200972 | Port von doom-nano auf das ESPboy | Suchergebnis |
| https://blog.arduino.cc/2023/09/12/your-arduino-nano-es32-can-run-doom/ | Echtes Doom auf dem Arduino Nano ESP32 mit Retro-Go | gelesen |
| https://docs.arduino.cc/hardware/nano-esp32/ | Arduino Nano ESP32: ESP32-S3, 16 MB Flash | gelesen, PSRAM dort nicht angegeben |
| https://docs.espressif.com/projects/esp-idf/en/v4.2.5/esp32/api-reference/peripherals/adc.html | ADC1 an GPIO 32 bis 39, ADC2 nicht nutzbar bei WLAN | Suchergebnis |
| https://docs.espressif.com/projects/esp-faq/en/latest/software-framework/peripherals/adc.html | ADC2 und WLAN | Suchergebnis |
| https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf | ESP32-Datenblatt (Pins, Speicher) | nicht geöffnet |
| Unterrichtsmaterial LF07 | Aufgabe Projektdokumentation, Arduino und Sensoren, MQTT | gelesen |
| https://www.berrybase.de, https://www.reichelt.de | Preise und Lieferbarkeit, Links in der Kostenabschätzung | 14.12.2026, je Zeile gekennzeichnet |
| E-Mail von A. Franz an die 11ITS3 (Dezember 2026) | Rahmen: Budget, Bestellliste, Ausbaustufen, Bewertung der Vorüberlegungen | gelesen |

Nicht geprüft und vor dem Bau zu klären: Pinout des gekauften Boards, I2C-Adressen der gekauften Module, Stromaufnahme des Vibrationsmotors, ob doom-nano ohne größere Änderungen auf dem ESP32 läuft.
