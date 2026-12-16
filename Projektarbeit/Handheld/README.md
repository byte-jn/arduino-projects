# Projektplan: Handheld-Spielkonsole mit ESP32

Projektarbeit LF07 - Cyberphysische Systeme. Team: Jannis, Alex, Max. Stand: 14.12.2026.

Grundlage: Aufgabenblatt "Erstellen einer Projektdokumentation" (A. Franz, 03.12.2026, Unterlagen LF07), Vorschläge in [Projektvorschlaege.md](Projektvorschlaege.md), Idee von Alex (Handheld mit Arcade-Spielen, Gehäuse aus dem 3D-Drucker), E-Mail von A. Franz an die 11ITS3 (Dezember 2026).

## Rahmen

Vorgaben aus der E-Mail von A. Franz und aus der Bestellliste der Schule:

- Größeres Projekt im 2. Halbjahr, Teams mit 1 bis 3 Personen.
- Kosten pro Team 20 bis höchstens 30 Euro. Vieles ist in der Schule schon vorhanden.
- Die Materialbestellliste muss vor Weihnachten abgegeben werden. Bestellt wird nur bei Berrybase und Reichelt.
- Die Dokumentation der Vorüberlegungen fließt in die Bewertung des 1. Halbjahres ein. Sie hat eine ähnliche Funktion wie der Projektantrag bei der IHK. Form und Inhalt bespricht A. Franz noch, eine Vorlage kommt auf die Lernplattform. Unser Entwurf: [Vorueberlegungen.md](Vorueberlegungen.md).
- Das Projekt soll in sinnvolle Ausbaustufen geteilt werden, die Reihenfolge wird dokumentiert.
- Umfang eines Halbjahresprojekts: nicht zu groß, aber auch nicht zu einfach.
- Eine Verbindung mit LF09 ist erwünscht.

## Projektziel

Eine tragbare Spielkonsole mit eigenem Gehäuse, auf der ein selbst entwickeltes Labyrinth-Spiel und ein Spiel im Doom-Stil laufen. Gesteuert wird durch Kippen der Konsole und über Taster. Die Konsole gibt Rückmeldung per Vibration, misst ihren Akkustand und sendet Spielwerte und Highscores per WLAN an ein Dashboard.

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

Verbindung mit LF09: Der Vernetzungsteil ist die Brücke zur Netzwerktechnik. Ergebnisse dazu: IP-Plan für ESP32, Broker und Laptop, Port 1883 für MQTT, Vergleich Schul-WLAN gegen eigenen Hotspot.

## Systemüberblick

```mermaid
flowchart LR
  subgraph Handheld
    GYRO[MPU-6050<br>Neigung] -->|I2C| ESP[ESP32]
    BTN[6 Taster] -->|GPIO| ESP
    AKKU[LiPo-Akku<br>Schutz klären] --> LADE[Lademodul] --> SW[Schalter] --> BOOST[Step-up 5 V] -->|Schottky-Diode| ESP
    AKKU -->|Spannungsteiler, ADC1| ESP
    ESP -->|I2C| OLED[OLED 128x64]
    ESP -->|GPIO, Transistor| VIB[Vibrationsmotor<br>an 3,3 V]
    ESP -->|PWM| BUZ[Summer]
  end
  ESP -->|WLAN, MQTT| BROKER[MQTT-Broker<br>Mosquitto]
  BROKER --> NR[Node-RED<br>Dashboard]
  NR --> USER[Browser / Handy]
```

Display, MPU-6050 und Vibrationsmotor hängen am 3,3-V-Pin des Boards.

## Entscheidungen

| Frage | Entscheidung | Begründung |
| --- | --- | --- |
| Welcher Mikrocontroller? | ESP32 | WLAN eingebaut, mehr Speicher und Takt als der Uno, günstig. Der Uno reicht für doom-nano kaum (99 % Programmspeicher) und hat kein WLAN. |
| Welches Doom? | doom-nano (Variante A) | Läuft auf kleinem Display, eigener Code bleibt einfach erweiterbar. Echtes Doom (Variante B) läuft im bekannten Beispiel auf einem ESP32-S3 mit Farbdisplay. Nach unserem Stand liegt das über dem Budget (Preise nicht recherchiert). |
| Welches Display? | OLED 0,96" 128x64 mit SSD1306 | Passt zu doom-nano, billig, nur zwei Leitungen (I2C). |
| Welche Kommunikation? | MQTT über WLAN | Im Unterricht behandelt, im Team schon genutzt (Laptop-Kühlung), leichtgewichtig. |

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

Hinweise zu doom-nano: Auf dem Uno belegt es etwa 99 % des Programmspeichers und läuft mit bis zu 14 FPS. Die Display-Ansteuerung ist eine angepasste SSD1306-Bibliothek von Adafruit mit eigener I2C-Ansteuerung bei 400 kHz. Laut README reichen 4 Taster, der Code liest 5 Eingänge (oben, unten, links, rechts, Feuer). Eine Lizenz ist im Repository nicht angegeben (siehe Risiken).

## Ausbaustufen

Nach jeder Stufe gibt es ein lauffähiges Gerät, das man vorzeigen kann. Stufe 1 bis 3 sind der Kern: Danach sind Sensor, Aktor, Informationsverarbeitung und Kommunikation erfüllt. Stufe 4 und 5 bauen das Gerät aus, Stufe 6 ist optional.

| Stufe | Inhalt | Ergebnis | Neue Teile |
| --- | --- | --- | --- |
| 1. Basis | ESP32, OLED, Taster, Menü, eigenes Labyrinth-Spiel | Spiel läuft auf dem Breadboard | ESP32, OLED, Taster, Stiftleisten, Breadboard, Kabel |
| 2. CPS-Kern | Kippsteuerung mit MPU-6050 (Glättung, Kalibrierung), Vibrationsmotor, Summer | Steuerung durch Kippen, Rückmeldung per Summer, Vibration nach Nachbestellung des Motors | MPU-6050, Motor mit Transistor, Diode, Widerständen, Summer |
| 3. Vernetzung | WLAN, MQTT, Broker, Node-RED-Dashboard | Highscores und Status im Dashboard | keine |
| 4. Doom | doom-nano auf den ESP32 portieren, Kippsteuerung anbinden | Zweites Spiel im Doom-Stil | keine |
| 5a. Strom | Akku, Lademodul, Step-up, Schalter, Akkumessung, auf dem Breadboard | Gerät läuft ohne USB-Kabel | Akku, Lademodul, Step-up, Schalter, Schottky-Diode, Elko, Widerstände, Kondensator |
| 5b. Gehäuse | Lochrasterplatine löten, Gehäuse konstruieren und drucken | Fertiges Handheld | Lochrasterplatine, Filament |
| 6. Optional | Echtes Doom mit Retro-Go auf einem ESP32-S3 | Ausblick, nur wenn Zeit bleibt | ESP32-S3, Farbdisplay (nach unserem Stand nicht im Budget, Preise nicht recherchiert) |

Begründung der Reihenfolge:

- Stufe 1 zuerst, weil alles andere darauf aufbaut und das eigene Spiel ohne fremden Code sicher machbar ist.
- Stufe 2 vor der Vernetzung, weil Sensor und Aktor den Kern eines cyberphysischen Systems bilden.
- Stufe 3 vor Doom, weil die Kommunikation zur Aufgabe gehört, Doom dagegen nicht. Stufe 3 braucht nur einen ESP32 und kann deshalb schon parallel zu Stufe 1 und 2 beginnen.
- Stufe 4 erst danach, weil der Port von doom-nano das größte technische Risiko ist. Scheitert er, ist das Projekt trotzdem vollständig.
- Stufe 5a läuft parallel zu Stufe 4: Doom ist reine Software, die Stromversorgung reine Hardware. So wird die Stromversorgung früh getestet und nicht erst am Ende.
- Stufe 5b am Ende, weil Platine und Gehäuse erst gebaut werden können, wenn die Schaltung feststeht. Ein Probedruck für Display und Taster startet schon während Stufe 2.

## Stückliste

Gleiche Bezeichnungen wie in der [Kostenabschätzung](#kostenabschätzung). Vor der Bestellung Datenblatt und Lieferbarkeit prüfen und in die Bestellliste der Schule (Unterlagen LF07) eintragen.

| Anzahl | Teil | Typ | Stufe | Zweck | Hinweis |
| --- | --- | --- | --- | --- | --- |
| 1 | ESP32-Board | ESP32 NodeMCU (ESP-WROOM-32, 38 Pin) | 1 | Rechner mit WLAN | Stiftleisten nicht eingelötet. Breit: auf einem 830er Breadboard bleibt meist nur eine freie Lochreihe |
| 2 | Stiftleiste | 1x19, Raster 2,54 mm | 1 | ESP32 aufs Breadboard | Nötig, das Board kommt ohne eingelötete Leisten |
| 1 | OLED 0,96" SSD1306 I2C | DEBO OLED2 0.96 | 1 | Spielbild | SSD1306, nicht SSD1315 oder SH1106 |
| 6 | Taster 6x6 mm | Kurzhubtaster | 1 | Steuerkreuz, A, B | |
| 1 | Breadboard 830 | | 1 | Prototyp | Für Taster zweites Breadboard oder Lochraster, falls vorhanden |
| 1 | Jumperkabel | Set | 1 | Prototyp | |
| 1 | MPU-6050 | MPU-6050-Modul | 2 | Kippsteuerung | Zurzeit schlecht lieferbar, siehe Risiken |
| 1 | Vibrationsmotor 3 V | VM 0610 A 3.0, 150 mA | 2 | Rückmeldung | Bauform im Shop nicht angegeben. Nicht in der Erstbestellung, siehe Bestellliste |
| 1 | Transistor NPN | BC337-25 | 2 | Motor schalten | Pin des ESP32 nicht direkt belasten |
| 1 | Diode 1N4148 | 1N4148 | 2 | Freilaufdiode am Motor | |
| 1 | Widerstand 1 kOhm | Metallschicht | 2 | Basiswiderstand | |
| 1 | Widerstand 10 kOhm | Metallschicht | 2 | Basis nach Masse | Motor zuckt beim Start nicht |
| 1 | Summer passiv | DEBO BUZZER P1 | 2 | Ton | Bauart im Shop nicht angegeben, Stromaufnahme prüfen |
| 1 | LiPo-Akku 3,7 V | mit Schutzschaltung, 900 bis 1200 mAh | 5a | Mobile Versorgung | Nur mit nachgewiesener Schutzschaltung bestellen |
| 1 | Lademodul | Ladeplatine TC4056A, USB-C | 5a | Akku laden | Kein Schutzbaustein (DW01) angegeben |
| 1 | Step-up 5 V | DEBO DCDC BOOST, fest 5 V | 5a | ESP32 über 5-V-Pin versorgen | 500 bis 600 mA laut Reichelt, Strom im Prototyp messen |
| 1 | Schottky-Diode | 1N5819 | 5a | Rückspeisung verhindern | Zwischen Step-up und 5-V-Pin |
| 1 | Elko | 220 bis 470 µF, mindestens 10 V | 5a | Puffer für WLAN-Spitzen | Am 5-V-Pin |
| 1 | Schiebeschalter | Printmontage | 5a | Ein/Aus | |
| 2 | Widerstand 100 kOhm | Metallschicht | 5a | Spannungsteiler Akkumessung | |
| 1 | Kondensator 100 nF | Keramik | 5a | ADC-Eingang glätten | Parallel zum unteren Widerstand |
| 1 | JST-Stecker | passend zum Akku | 5a | Akku anschließen | |
| 1 | Lochrasterplatine | 50x100 mm | 5b | Fester Aufbau | |
| - | Kleinteile | Schrauben, Kabel, Schrumpfschlauch | 5b | Gehäuse und Verdrahtung | |
| - | Filament | PLA | 5b | Gehäuse | 3D-Drucker in der Schule klären |

## Kostenabschätzung

Preise von Berrybase und Reichelt, abgerufen am 14.12.2026, brutto inklusive Mehrwertsteuer. Je Teil das günstigste passende Angebot, mit zwei bewussten Ausnahmen: Das OLED kommt von Reichelt (6,99 Euro, SSD1306), weil das billigere Berrybase-Modul (6,80 Euro) einen SSD1315 mit Grove-Stecker hat. Das Lademodul kommt von Berrybase (1,40 Euro, USB-C), Reichelt wäre mit Micro-USB 10 Cent billiger. "Seite" heißt auf der Produktseite gelesen, "Liste" nur in der Suchergebnisliste gesehen.

| Teil | Stufe | Shop | Artikel | Anzahl | Preis | Gesamt | Geprüft |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ESP32-Board | 1 | Berrybase | [ESP32 NodeMCU Development Board](https://www.berrybase.de/esp32-nodemcu-development-board) | 1 | 6,80 | 6,80 | Seite |
| OLED 0,96" SSD1306 I2C | 1 | Reichelt | [DEBO OLED2 0.96](https://www.reichelt.de/de/de/shop/produkt/entwicklerboards_-_display_0_96_oled-display_ssd1306-266107) | 1 | 6,99 | 6,99 | Seite |
| Taster 6x6 mm | 1 | Berrybase | [Kurzhubtaster 6x6 mm, H 7 mm](https://www.berrybase.de/kurzhubtaster-vertikale-printmontage-6x6mm-h-7mm) | 6 | 0,08 | 0,48 | Seite |
| Breadboard 830 | 1 | Berrybase | [Breadboard mit 830 Kontakten](https://www.berrybase.de/breadboard-mit-830-kontakten) | 1 | 1,90 | 1,90 | Seite |
| Jumperkabel | 1 | Berrybase | [Jumper-Kabel-Set, 65 Stück](https://www.berrybase.de/jumper-kabel-kit-set-mit-65-kabeln-in-4-laengen-fuer-breadboards) | 1 | 1,40 | 1,40 | Seite |
| MPU-6050 | 2 | Reichelt | [DEBO MPU-6050](https://www.reichelt.de/de/de/shop/produkt/entwicklerboards_-_beschleunigung_gyroskop_3-achsen_mpu-6050-282539) | 1 | 3,25 | 3,25 | Seite, zurzeit nicht lieferbar |
| Vibrationsmotor 3 V | 2 | Reichelt | [VM 0610 A 3.0](https://www.reichelt.de/de/de/shop/produkt/vibrationsmotor_3_v_150_ma_10_000_u_min-152129) | 1 | 3,50 | 3,50 | Liste |
| Transistor NPN | 2 | Reichelt | [BC 337-25](https://www.reichelt.de/de/de/shop/produkt/bipolartransistor_npn_45v_0_8a_0_625w_to-92-219081) | 1 | 0,05 | 0,05 | Liste |
| Diode 1N4148 | 2 | Reichelt | [1N 4148](https://www.reichelt.de/de/de/shop/produkt/schalt-diode_100_v_150_ma_do-35-1730) | 1 | 0,02 | 0,02 | Liste |
| Widerstand 1 kOhm | 2 | Berrybase | [Metallschicht 1,0 kOhm](https://www.berrybase.de/metallschichtwiderstand-1-0-kohm-1-4w-1-0207-axial-durchsteckmontage) | 1 | 0,05 | 0,05 | Seite |
| Summer passiv | 2 | Reichelt | [DEBO BUZZER P1](https://www.reichelt.de/de/de/shop/produkt/entwicklerboards_-_summer_passiv-282661) | 1 | 1,60 | 1,60 | Seite |
| LiPo-Akku 3,7 V | 5a | Reichelt | [RD XT 900 S1](https://www.reichelt.de/de/de/shop/produkt/akku-pack_li-polymer_3_7_v_900_mah-336953) (900 mAh, Schutzschaltung nicht angegeben) | 1 | 8,75 | 8,75 | Seite |
| Lademodul | 5a | Berrybase | [Ladeplatine 3,7 V, USB-C, 1000 mA](https://www.berrybase.de/ladeplatine-fuer-3-7v-liion-lipo-akkus-mit-ausgang-usb-type-c-buchse-loetpads-1000ma) | 1 | 1,40 | 1,40 | Seite |
| Step-up 5 V | 5a | Reichelt | [DEBO DCDC BOOST](https://www.reichelt.de/de/de/shop/produkt/entwicklerboards_-_spannungsregler_0_9_5_v_dc_dc-wandler_m25-282574) | 1 | 1,80 | 1,80 | Seite |
| Schiebeschalter | 5a | Berrybase | [Schiebeschalter 8,6x4,3 mm](https://www.berrybase.de/schiebeschalter-printmontage-on-on-2-stellig-8.6x4.3x4mm-gerade) | 1 | 0,70 | 0,70 | Seite |
| Widerstand 100 kOhm | 5a | Berrybase | [Metallschicht 100 kOhm](https://www.berrybase.de/metallschichtwiderstand-100-0-kohm-1-4w-1-0207-axial-durchsteckmontage) | 2 | 0,05 | 0,10 | Seite |
| Lochrasterplatine | 5b | Reichelt | [H25PR050, 50x100 mm](https://www.reichelt.de/de/de/shop/produkt/lochrasterplatine_hartpapier_50x100mm-8268) | 1 | 1,32 | 1,32 | Liste |

Ohne Preis, weil noch nicht recherchiert: Stiftleisten, Widerstand 10 kOhm, Schottky-Diode 1N5819, Elko, Kondensator 100 nF, JST-Stecker, Schrauben, Kabel, Schrumpfschlauch, Filament. Das sind Kleinteile, zuerst im Schulbestand suchen.

Akku: Der eingerechnete Reichelt-Akku erfüllt die Bedingung "nur mit nachgewiesener Schutzschaltung" bisher nicht, sein Preis gilt nur, wenn der Schutz nachgewiesen wird. Alternative: Berrybase [LP-503562](https://www.berrybase.de/lp-503562-lithium-polymer-lipo-akku-3-7v-1200mah-mit-2-pin-jst-stecker), 1200 mAh, mit Schutzelektronik, 5,50 Euro, am 14.12.2026 nicht lieferbar. Lieferbarkeit am Bestelltag prüfen.

Summen ohne Versand. Alle Summen enthalten den MPU-6050 mit 3,25 Euro, der zurzeit nicht lieferbar ist:

| Umfang | Summe |
| --- | --- |
| Stufe 1 (Basis) | 17,57 Euro |
| Stufe 2 (CPS-Kern) | 8,47 Euro |
| Stufe 5a (Strom) | 12,75 Euro |
| Stufe 5b (Gehäuse) | 1,32 Euro |
| Alles | 40,11 Euro |
| Alles ohne Breadboard und Kabel | 36,81 Euro |
| Stufe 1 und 2 ohne Breadboard und Kabel | 22,74 Euro |

Versand (beides nicht auf der Shopseite geprüft): Reichelt ab 5,95 Euro, Berrybase laut Suchergebnis 4,95 Euro.

| Bestellung | Teile | Ware | Versand | Summe |
| --- | --- | --- | --- | --- |
| Stufe 1 und 2 ohne Breadboard und Kabel, zwei Shops | wie oben | 22,74 | 10,90 | 33,64 Euro |
| Stufe 1 und 2 ohne Breadboard und Kabel, nur Reichelt | ESP32 Reichelt 11,80, Taster 6 x 0,25, Widerstand 0,08, Rest wie oben | 28,79 | 5,95 | 34,74 Euro |
| Alles, zwei Shops | wie oben | 40,11 | 10,90 | 51,01 Euro |

Folgerungen:

- Mit allen Teilen bleibt keine Variante unter 30 Euro. Die [Bestellliste](#bestellliste) beschränkt sich deshalb auf Stufe 1 und 2 ohne Vibrationsmotor, alles bei Reichelt. Den MPU-6050 für 3,25 Euro gibt es zurzeit nicht, die Bestellliste nimmt das lieferbare Modul mit Stiftleiste für 5,50 Euro.
- Bei A. Franz klären: Zählen Versand und Filament zu den 30 Euro? Bündelt die Schule die Bestellungen der Teams? Darf Stufe 5a später nachbestellt werden?
- Stufe 3 und 4 brauchen keine neuen Teile. Mosquitto und Node-RED laufen auf einem Laptop.

### Bestellliste

Ziel: unter 30 Euro einschließlich Versand, und das Gerät funktioniert für Stufe 1 bis 4. Deshalb alles bei Reichelt, dann fällt der Versand nur einmal an. Bei Berrybase fehlen zurzeit ein lieferbarer Lage-Sensor mit Stiftleiste und ein OLED mit SSD1306. Stand 14.12.2026, Preise brutto, alle Positionen auf der Produktseite geprüft und lieferbar (1 bis 2 Werktage).

| Pos. | Artikel-Nr. | Bezeichnung | Stufe | Menge | Einzelpreis | Gesamt |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | [DEBO JT ESP32](https://www.reichelt.de/de/de/shop/produkt/nodemcu_esp32_wifi-_und_bluetooth-modul-219897) | ESP32 NodeMCU (Joy-IT), Micro-USB | 1 | 1 | 7,30 | 7,30 |
| 2 | [DEBO OLED2 0.96](https://www.reichelt.de/de/de/shop/produkt/entwicklerboards_-_display_0_96_oled-display_ssd1306-266107) | OLED 0,96", 128x64, SSD1306, I2C | 1 | 1 | 6,99 | 6,99 |
| 3 | [DIP DTS-61K](https://www.reichelt.de/de/de/shop/produkt/kurzhubtaster_printmontage_1_schliesser_6_x_6_x_4_3_mm-360041) | Kurzhubtaster 6x6 mm | 1 | 6 | 0,25 | 1,50 |
| 4 | [ECON SL40G1](https://www.reichelt.de/de/de/shop/produkt/stiftleiste_1_x_40_polig_gerade_rastermass_2_54_mm-404316) | Stiftleiste 1x40, 2,54 mm | 1 | 1 | 0,75 | 0,75 |
| 5 | [DEBO SENS 3AXISH](https://www.reichelt.de/de/de/shop/produkt/entwicklerboards_-_beschleunigung_gyroskop_mit_header_mpu-60-266105) | MPU-6050 mit Stiftleiste, 3,3 bis 5 V | 2 | 1 | 5,50 | 5,50 |
| 6 | [DEBO BUZZER P1](https://www.reichelt.de/de/de/shop/produkt/entwicklerboards_-_summer_passiv-282661) | Summer passiv | 2 | 1 | 1,60 | 1,60 |
| | | Ware | | | | 23,64 |
| | | Versand DHL ([Versandkosten](https://www.reichelt.de/de/de/shop/service/-12_28)) | | | | 5,95 |
| | | **Summe** | | | | **29,59 Euro** |

Hinweise zur Liste:

- Ob das Joy-IT-Board 30 oder 38 Pins hat und ob die Stiftleisten eingelötet sind, steht nicht auf der Produktseite. Die [Pinbelegung](#pinbelegung) nutzt nach unserer Erfahrung nur GPIOs, die beide Varianten haben, am Board prüfen. Position 4 reicht für zwei Leisten mit 19 Pins, falls wir selbst löten müssen.
- Taster nutzen die internen Pull-up-Widerstände, das OLED und der MPU-6050 bringen ihre I2C-Pull-ups mit. Dafür sind keine weiteren Widerstände nötig.
- Bis Stufe 5a läuft das Gerät über USB (Laptop oder Powerbank).

Vorausgesetzt aus dem Schulbestand, nicht bestellt:

| Teil | Falls nicht vorhanden |
| --- | --- |
| Breadboard 830 und Steckkabel m/m | Reichelt BREADBOARD1 830 (3,85) und DEBO KABELSET11 (1,40). Dann 34,84 Euro mit Versand, nur im Budget, wenn der Versand nicht zählt (28,89 Euro Ware) |
| Lötkolben und Lötzinn | ausleihen |
| Micro-USB-Kabel | von zu Hause |

Nicht in der Erstbestellung, weil das Budget nicht reicht:

- Vibrationsmotor mit Ansteuerung: VM 0610 A 3.0 (3,50), BC 337-25 (0,05), 1N 4148 (0,02), Widerstände 1 kOhm (0,08) und 10 kOhm (0,07), zusammen 3,72 Euro. Mit Motor läge die Bestellung bei 33,31 Euro. Bis dahin geben Summer und Display die Rückmeldung. Nachbestellen, wenn der Versand nicht zählt oder die Schule einen Motor hat.
- Stufe 5a: Am 14.12.2026 hat keiner der beiden Shops einen lieferbaren LiPo mit angegebener Schutzschaltung. Stufe 5a bestellen wir deshalb später als eigene Bestellung, mit Akku, Lademodul, Step-up, Schalter, 1N 5819 (0,05), Elko RAD 470/16 (0,10), Kondensator X7R-5 100N (0,05), zwei Widerständen 100 kOhm (je 0,09) und JST-PH-Stecker.
- Stufe 5b: Lochrasterplatine, Schrauben und Filament zuerst im Schulbestand suchen.

## Pinbelegung

Die genaue Belegung legen wir nach dem Kauf anhand des Pinouts des Boards fest. Das NodeMCU-Board mit 38 Pins hat nach unserer Erfahrung dieselben GPIO-Nummern wie das ESP32-DevKitC, am Board prüfen. Regeln für den ESP32:

- Akkumessung nur an einem ADC1-Pin (GPIO 32 bis 39). ADC2 ist belegt, solange WLAN läuft.
- GPIO 34 bis 39 sind nur Eingänge. Gut für die Akkumessung, für Taster nur mit externem Pull-up-Widerstand.
- GPIO 6 bis 11 hängen am Flash-Speicher und bleiben frei.
- Strapping-Pins (GPIO 0, 2, 5, 12, 15) beeinflussen den Start und bleiben frei. Die Liste stammt aus der Erfahrung, im Datenblatt (Abschnitt Strapping Pins) prüfen.
- GPIO 14 gibt beim Start kurz ein Signal aus (Erfahrungswert, am Board prüfen). Als Taster-Eingang ist das harmlos.
- I2C für Display und MPU-6050 gemeinsam. Die Adressen sind meist 0x3C (Display, manchmal 0x3D) und 0x68 (MPU-6050, 0x69 wenn AD0 auf High), mit einem I2C-Scanner prüfen.

Vorschlag zum Start (am Board prüfen):

| Funktion | GPIO |
| --- | --- |
| I2C SDA / SCL | 21 / 22 |
| Taster oben, unten, links, rechts | 32, 33, 25, 26 (interner Pull-up) |
| Taster A, B | 27, 14 (interner Pull-up) |
| Vibrationsmotor (über Transistor) | 13 |
| Summer | 4 |
| Akkuspannung (Spannungsteiler) | 35 |

Motortreiber: GPIO 13 über 1 kOhm an die Basis des BC337, 10 kOhm von der Basis nach Masse. Motor zwischen 3,3 V und Kollektor, 1N4148 parallel zum Motor (Kathode an 3,3 V). Mit 1 kOhm fließen etwa 2,6 mA Basisstrom, das reicht für 150 mA Motorstrom (Rechnung, Datenblatt des BC337 vor dem Bau prüfen).

## Stromversorgung

Kette: Akku mit Schutzschaltung -> Lademodul -> Schalter -> Step-up 5 V -> Schottky-Diode 1N5819 -> 5-V-Pin des ESP32. Display, MPU-6050 und Vibrationsmotor hängen am 3,3-V-Pin des Boards.

- Schutz: Beim Lademodul ist kein Schutzbaustein (DW01) angegeben. Schutz vor Tiefentladung und Kurzschluss gibt es sicher nur, wenn der Akku eine eigene Schutzschaltung hat. Deshalb nur Akkus mit nachgewiesener Schutzschaltung (Datenblatt oder Auskunft des Shops). Zusätzlich geht der ESP32 unter etwa 3,3 V in den Tiefschlaf. Das senkt den Verbrauch, ersetzt aber keinen Akkuschutz, weil der Step-up weiter am Akku hängt.
- Laden: Beim Laden das Gerät ausschalten. Hängt die Last am Akku, erkennt das Lademodul das Ladeende nicht sauber. Das Modul lädt mit 1 A, das ist für einen Akku mit 900 mAh etwas mehr als 1 C. Erlaubten Ladestrom im Datenblatt des Akkus prüfen. Beim TP4056 gilt I = 1200 V / R_PROG (1,2 kOhm ergibt 1 A, 2 kOhm etwa 600 mA), beim TC4056A im Datenblatt prüfen.
- Strom: Der Step-up liefert laut Reichelt 500 bis 600 mA. Schätzung (nicht gemessen): ESP32 mit WLAN kurzzeitig 300 bis 500 mA, Motor 150 mA, OLED etwa 20 mA. Das ist knapp. Deshalb Elko 220 bis 470 µF am 5-V-Pin, Strom im Prototyp messen und WLAN nur kurz zum Senden nutzen.
- Rückspeisung: Die Schottky-Diode verhindert, dass Step-up und USB des ESP32 sich gegenseitig speisen. Sie senkt die Spannung am 5-V-Pin um etwa 0,3 bis 0,5 V (Erfahrungswert), deshalb die Spannung dort messen. Zum Programmieren trotzdem den Schalter auf Aus.
- Akkumessung: Die Akkuspannung liegt zwischen etwa 3,0 und 4,2 V. Der Spannungsteiler 100 kOhm / 100 kOhm halbiert sie auf höchstens 2,1 V. 100 nF parallel zum unteren Widerstand, weil der ADC des ESP32 sonst an der hochohmigen Quelle zu niedrige und schwankende Werte liefert. Beim Laden liegt die Spannung höher, die Prozentanzeige gilt nur ohne Ladevorgang.
- Abgleich mit der Aufgabe "Stromversorgung" aus dem Unterricht (Unterlagen LF07).

## Software

### Werkzeuge

| Werkzeug | Zweck |
| --- | --- |
| Arduino IDE 2 mit ESP32-Boardpaket | Programmierung des ESP32 |
| Bibliothek für SSD1306 (z. B. Adafruit SSD1306 oder U8g2) | Display |
| Bibliothek für MPU-6050 (z. B. Adafruit MPU6050) | Lage-Sensor |
| PubSubClient | MQTT-Client auf dem ESP32 |
| Mosquitto | MQTT-Broker auf einem Laptop, Einrichtung wie in [LaptopKuehlung_Bridge](../../LaptopKuehlung_Bridge/) (Docker) |
| Node-RED mit Dashboard 2.0 | Anzeige von Highscores und Status. Das ältere Paket node-red-dashboard gilt als abgelöst (Erfahrungswert, beim Einrichten prüfen), Version festhalten |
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
| `power.cpp/.h` | Akkuspannung messen, umrechnen, bei Unterspannung Tiefschlaf |
| `net.cpp/.h` | WLAN, MQTT, Puffer bei fehlender Verbindung |
| `menu.cpp/.h` | Spielauswahl, Highscores, Kalibrierung |
| `game_doom.cpp/.h` | Port von doom-nano |
| `game_maze.cpp/.h` | Eigenes Labyrinth-Spiel |
| `view_serial.cpp/.h`, `view_oled.cpp/.h` | Ausgabe des Spielstands in der Konsole und auf dem OLED (Plan A) |
| `game_mini.cpp/.h` | Minispiele (Plan B) |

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

1. Code aus dem Repository laden und auf einem Uno einmal original testen.
2. AVR-spezifische Stellen anpassen. Im Code gefunden: `PROGMEM`, `pgm_read_byte` und `memcpy_P` in der Display-Ansteuerung, eine eigene I2C-Ansteuerung (`TWI_Master`) mit 400 kHz und der Ton an Pin 9, der an einen Timer des Uno gebunden ist. Auf dem ESP32 die I2C-Ansteuerung durch `Wire` mit 400 kHz und den Ton durch die PWM des ESP32 ersetzen.
3. Als Vorlage dient der Port für das ESPboy (ESP8266) von RomanS: https://github.com/ESPboy-edu/ESPboy_doom-nano (noch nicht angesehen).
4. Die 5 Eingänge von doom-nano (oben, unten, links, rechts, Feuer) durch unser Modul `input` ersetzen.
5. Treffer und Schaden an `feedback` und das Spielende an `net` melden.

### Eigenes Labyrinth-Spiel

- Spielfeld aus Kacheln, z. B. 16 x 8 Kacheln zu 8 x 8 Pixel auf 128 x 64.
- Figur sammelt Punkte ein, Gegner verfolgen sie mit einfacher Logik (Richtung zur Figur, zufällige Abweichung).
- Steuerung über Kippen oder Steuerkreuz, umschaltbar im Menü.
- Vibration bei Treffer durch einen Gegner, Ton beim Einsammeln.
- Name und Grafik selbst gestalten, nicht das Original nachbauen.

### Spielideen

Vier Pläne, wie wir Spiele auf dem Handheld umsetzen. "Konsole" heißt hier Textausgabe am Laptop über USB (Serial Monitor oder Terminal), "OLED" das Display des Handhelds.

**Plan A: ein Spielkern, zwei Ausgaben (Stufe 1)**

Die Spiellogik des Labyrinths kennt die Anzeige nicht. Zwei Ausgaben greifen auf denselben Spielstand zu:

- Konsole: Spielfeld als Text (`#` Wand, `@` Spieler), Steuerung über Taster oder Tastatur (w, a, s, d).
- OLED: dasselbe Spielfeld als Grafik, später mit Kippsteuerung.

Vorteil: Wir können vor der Lieferung am Laptop anfangen und die Logik ohne Display testen. Für die Dokumentation ein Beispiel für die Trennung von Logik und Ausgabe. Nachteil: Der Serial Monitor der Arduino IDE wertet nach unserer Erfahrung keine ANSI-Steuerzeichen aus (Bild neu zeichnen, Farben). Für eine flüssige Textversion brauchen wir ein Terminal wie PuTTY. Am Werkzeug prüfen.

**Plan B: Minispiel-Sammlung mit Menü (Stufe 2)**

Mehrere kleine Spiele, jedes zeigt einen anderen Teil des cyberphysischen Systems:

| Spiel | Ausgabe | Eingabe | Zeigt |
| --- | --- | --- | --- |
| Reaktionstest: Auf das Signal so schnell wie möglich drücken, Zeit in ms | Konsole und OLED | Taster | Zeitmessung, Highscore |
| Kipp-Balance: Punkt eine Zeit lang in der Zielzone halten | Konsole (Balken) und OLED | MPU-6050 | Sensor, Glättung, Kalibrierung |
| Ton-Gedächtnis: Tonfolge nachspielen, die jede Runde länger wird | OLED und Summer | Taster | Aktor Summer |
| Snake | OLED | Taster, später Kippen | Spielschleife, Kollision |
| Weltraum-Shooter: Schiff durch Kippen lenken, mit A schießen | OLED | MPU-6050 und Taster | Sensor und Grafik zusammen |

Vorteil: Der Umfang lässt sich anpassen. Jedes Spiel ist für sich in wenigen Stunden fertig, bei Zeitmangel reichen zwei. Nachteil: Viele kleine Teile statt eines großen Ergebnisses, der Zusammenhang muss in der Dokumentation erklärt werden.

**Plan C: vernetztes Spiel (Stufe 3, Bezug zu LF09)**

Der Laptop ist Gegenspieler oder Spielleiter, die Nachrichten laufen über MQTT:

- Quiz: Node-RED schickt Fragen, wir antworten mit den Tastern, die Rangliste steht im Dashboard.
- Schiffe versenken: Handheld gegen Laptop. Das OLED zeigt das Feld, am Laptop läuft eine Textversion in der Konsole über `mosquitto_pub` und `mosquitto_sub`.
- Pong übers Netz: Handheld gegen Browser im Dashboard.

Vorteil: Die Vernetzung ist Teil des Spiels und nicht nur der Versand der Highscores. Nachteil: Im Budget ist nur ein Handheld, der Gegner ist daher immer der Laptop. Quiz und Schiffe versenken laufen in Runden, dort stört Verzögerung nicht. Bei Pong kann die Verzögerung über WLAN und Broker das Spiel ruckeln lassen, das müssen wir messen.

**Plan D: 3D-Labyrinth (Stufe 4, Rückfallebene zu doom-nano)**

Ein eigener, einfacher Raycaster zeigt die Gänge des Labyrinths aus Plan A in Pseudo-3D, gesteuert durch Kippen. Der Code ist von uns, es gibt also keine offene Lizenzfrage wie bei doom-nano. Nachteil: der anspruchsvollste Plan (Strahlen, Winkel, Bildrate am Display). Die Bildrate messen wir am Board.

**Vorschlag:** Plan A in Stufe 1. Aus Plan B Kipp-Balance und Ton-Gedächtnis in Stufe 2, damit Sensor und Summer einzeln vorführbar sind. Aus Plan C Quiz oder Schiffe versenken in Stufe 3. Plan D in Stufe 4, falls der Port von doom-nano nicht gelingt.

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
- Anzeige im Menü in Prozent, Warnung unter etwa 3,4 V, Tiefschlaf unter etwa 3,3 V.

### Vernetzung

MQTT-Topics:

| Topic | Inhalt | Wann |
| --- | --- | --- |
| `lf07/handheld/status` | online / offline (Last Will) | Verbindungsaufbau, Abbruch |
| `lf07/handheld/battery` | Spannung und Prozent | alle 30 s |
| `lf07/handheld/score` | Spiel, Punkte, Spielzeit | Spielende |
| `lf07/handheld/event` | Ereignisse wie neuer Highscore | bei Bedarf |

Beispiel für eine Nachricht auf `lf07/handheld/score`:

```json
{ "game": "maze", "score": 1240, "duration_s": 95 }
```

- Den Zeitstempel setzt Node-RED beim Empfang. NTP auf dem ESP32 bräuchte Internet, das ein Hotspot ohne mobile Daten nicht hat.
- Nachrichten kurz halten: PubSubClient hat einen kleinen Puffer (Standard 256 Byte, mit `setBufferSize` änderbar; Erfahrungswert, in der Bibliothek prüfen).
- Ohne Verbindung die letzten Ergebnisse zwischenspeichern und später senden.
- Für die Präsentation einen eigenen Hotspot (Handy) und den Broker auf einem Laptop nutzen. Gründe: Das Schul-WLAN trennt eventuell Geräte voneinander oder sperrt Ports, und eine Anmeldung mit Benutzername (WPA2-Enterprise) ist mit dem ESP32 umständlich.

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

- Maße nach dem Prototyp festlegen: Display, Taster, Akku, Platine messen.
- Öffnungen für Display, Taster, Ladebuchse, Schalter, USB-Buchse des ESP32 (zum Programmieren), evtl. Lautsprecherloch.
- Zweiteilig mit Schrauben, damit man an die Elektronik kommt.
- Probedruck für Display und Taster schon während Stufe 2.
- 3D-Drucker der Schule oder Kontakt von Alex.

## Arbeitspakete

Verantwortliche sind ein Vorschlag, das Team legt sie fest. Die Wochen sind ein Entwurf mit der Annahme von etwa 16 Projektwochen im 2. Halbjahr. Wir passen sie an, sobald die Termine feststehen.

| Nr | Arbeitspaket | Stufe | Ergebnis | Vorschlag | Zeit |
| --- | --- | --- | --- | --- | --- |
| AP 0 | Vorüberlegungen: Themeneingrenzung, Ausbaustufen, Kosten, [Vorueberlegungen.md](Vorueberlegungen.md), Projekt bei A. Franz vorstellen | - | Freigabe, Doku für die Bewertung | alle | vor Weihnachten |
| AP 1 | Bestellung: Schulbestand (Breadboard, Kabel, Motor) und Alex fragen, Bestellliste prüfen und mit Datenblättern abgeben | - | Bestellliste abgegeben | Max | vor Weihnachten |
| AP 2 | Machbarkeit: doom-nano auf einem Uno testen, falls ein OLED 128x64 vorhanden ist | 4 | Einschätzung, ob Stufe 4 realistisch ist | Jannis | parallel zu AP 1, hält die Bestellung nicht auf |
| AP 3 | Basis: Breadboard, I2C-Scanner, Taster, Menü, Labyrinth-Spiel | 1 | Spiel läuft | Jannis, Alex | Woche 1 bis 3 |
| AP 4 | Vernetzung: WLAN, MQTT, Broker, Node-RED-Dashboard | 3 | Highscores im Dashboard | Max | Woche 2 bis 6, parallel zu AP 3 und AP 5 |
| AP 5 | CPS-Kern: Modul `input` mit Glättung und Kalibrierung, Vibration, Ton | 2 | Kippsteuerung, Rückmeldung | Jannis, Alex | Woche 4 bis 6 |
| AP 6 | Doom: Port von doom-nano | 4 | Zweites Spiel | Jannis, Max | Woche 7 bis 10 |
| AP 7 | Strom: Akku, Lademodul, Step-up, Akkumessung auf dem Breadboard | 5a | Läuft ohne USB-Kabel | Alex | Woche 7 bis 9, parallel zu AP 6 |
| AP 8 | Gehäuse: Probedruck, Lochrasterplatine, Enddruck, Einbau | 5b | Fertiges Gerät | Alex, Max | Probedruck ab Woche 5, Rest Woche 10 bis 13 |
| AP 9 | Test: Testfälle durchgehen, Fehler beheben | alle | Testprotokoll | alle | nach jeder Stufe, Abschluss Woche 14 bis 15 |
| AP 10 | Doku: laufend ab AP 0, Abschluss, Präsentation | alle | Projektdokumentation | alle | laufend, Abschluss Woche 16 |

## Tests

| Stufe | Test | Erwartung |
| --- | --- | --- |
| 1 | I2C-Scanner | Display und MPU-6050 werden gefunden |
| 1 | Taster | Jeder Druck wird genau einmal erkannt |
| 2 | Kippen | Figur bewegt sich in die richtige Richtung, steht in Ruhelage still |
| 2 | Vibration, Ton | Muster wie in der Tabelle, Motor zuckt beim Start nicht |
| 3 | WLAN weg | Spiel läuft weiter, Ergebnisse werden später gesendet |
| 3 | MQTT | Ergebnis erscheint im Dashboard mit Zeitstempel |
| 4 | doom-nano | Läuft flüssig, Steuerung durch Kippen und Feuer-Taster |
| 5a | Stromaufnahme | Spitzenstrom am 5-V-Pin unter 500 mA, Spannung dort mindestens 4,5 V (Richtwert) |
| 5a | Akkumessung | Abweichung zum Multimeter unter 0,1 V |
| 5a | Unterspannung | ESP32 geht unter etwa 3,3 V in den Tiefschlaf |
| 5a | Akkubetrieb | Laufzeit messen und dokumentieren |
| 5a | Laden | Akku lädt über USB bei ausgeschaltetem Gerät, Ladeende an der Lade-LED, falls das Modul eine hat |

## Risiken

| Risiko | Folge | Gegenmaßnahme |
| --- | --- | --- |
| A. Franz akzeptiert kein Spiel | Projekt muss neu geplant werden | AP 0 zuerst, CPS-Teile betonen |
| MPU-6050 nicht lieferbar | Keine Kippsteuerung, Stufe 2 fehlt der Sensor | Schulbestand und Alex fragen, Lieferbarkeit am Bestelltag prüfen. Nach Recherche vom 14.12.2026 gibt es in den beiden Shops nur ein Makeblock-Modul für 19,90 Euro, zu teuer. Notfalls Analog-Joystick als Sensor, Kippen dann als Ausbau (nicht recherchiert) |
| Port von doom-nano dauert zu lange | Zeitverzug | Doom ist erst Stufe 4, das Projekt ist nach Stufe 3 schon vollständig |
| Zeit im Halbjahr wird knapp | Gerät nicht fertig | Ausbaustufen: Nach jeder Stufe gibt es ein vorzeigbares Ergebnis, spätere Stufen fallen notfalls weg. Stufe 3 läuft parallel zu Stufe 1 und 2, Stufe 5a parallel zu Stufe 4 |
| Bestellliste kommt zu spät | Teile fehlen zu Beginn des 2. Halbjahres | Bestellung vor Weihnachten, unabhängig vom doom-nano-Test |
| Lizenz von doom-nano unklar | Probleme beim Veröffentlichen des Quelltexts | Nur für die Schule nutzen, im Softwarearchiv auf das Original verweisen, eigene Änderungen getrennt halten, evtl. Autor fragen |
| Schul-WLAN blockiert MQTT | Kein Dashboard in der Präsentation | Eigener Hotspot, Broker auf Laptop |
| Budget von 30 Euro reicht nicht | Teile fehlen | Bestellliste ohne Vibrationsmotor, nur ein Shop, vorhandene Teile nutzen, nur Fehlendes bestellen, Stufe 5a notfalls später oder ohne Akku (Betrieb über USB-Powerbank) |
| Akku ohne Schutzschaltung | Tiefentladung, Kurzschluss, Brandgefahr | Nur Akku mit nachgewiesener Schutzschaltung, Polarität prüfen, erst über USB testen. Der Tiefschlaf in Software ersetzt den Schutz nicht |
| Step-up zu schwach | ESP32 startet neu, wenn WLAN sendet | Elko am 5-V-Pin, Strom und Spannung messen, WLAN nur kurz nutzen |
| Kein 3D-Drucker | Kein Gehäuse | Kontakt von Alex, sonst Gehäuse aus Holz oder Kunststoffbox |

## Offene Fragen

- Welche Teile hat die Schule schon da (ESP32, MPU-6050, Breadboard, Kabel, Widerstände, Taster, Kondensatoren, Lötkolben)?
- Welches Board hat Alex (Typ genau)?
- Zählen Versand und Filament zu den 30 Euro, und bündelt die Schule die Bestellungen?
- Darf Stufe 5a später nachbestellt werden?
- Hat die Schule einen 3D-Drucker, den wir nutzen dürfen?
- Welche Form sollen die Vorüberlegungen haben (Vorlage auf der Lernplattform abwarten)?
- Wie viele Projektwochen hat das 2. Halbjahr, bis wann sind Abgabe und Präsentation?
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
| Bedienungsanweisung | Einschalten, Laden (nur ausgeschaltet), Kalibrieren, Spielen, Dashboard öffnen |
| Zusammenfassung | Rückblick, Fehler, Ausbaustufen (z. B. echtes Doom mit Retro-Go) |

## Quellen

| Quelle | Inhalt | Geprüft |
| --- | --- | --- |
| https://github.com/daveruiz/doom-nano | doom-nano: Hardware, 99 % Programmspeicher, bis 14 FPS, keine Lizenz angegeben, 5 Eingänge, PROGMEM, eigene I2C-Ansteuerung mit 400 kHz | README und Quelltext gelesen |
| https://hackaday.io/project/164830/log/200972 | Port von doom-nano auf das ESPboy von RomanS, Link zum Quelltext | gelesen |
| https://github.com/ESPboy-edu/ESPboy_doom-nano | Quelltext des ESPboy-Ports | nicht geöffnet |
| https://blog.arduino.cc/2023/09/12/your-arduino-nano-es32-can-run-doom/ | Echtes Doom auf dem Arduino Nano ESP32 mit Retro-Go | gelesen |
| https://docs.arduino.cc/hardware/nano-esp32/ | Arduino Nano ESP32: ESP32-S3, 16 MB Flash | gelesen, PSRAM dort nicht angegeben |
| https://docs.espressif.com/projects/esp-idf/en/v4.2.5/esp32/api-reference/peripherals/adc.html | ADC1 an GPIO 32 bis 39, ADC2 nicht nutzbar bei WLAN | Suchergebnis |
| https://docs.espressif.com/projects/esp-faq/en/latest/software-framework/peripherals/adc.html | ADC2 und WLAN | Suchergebnis |
| https://documentation.espressif.com/esp32_datasheet_en.pdf | ESP32-Datenblatt (Pins, Strapping-Pins, Speicher) | nicht gelesen |
| Unterrichtsmaterial LF07 | Aufgabe Projektdokumentation, Arduino und Sensoren, MQTT | gelesen |
| https://www.berrybase.de, https://www.reichelt.de | Preise und Lieferbarkeit, Links in der Kostenabschätzung | 14.12.2026, je Zeile gekennzeichnet |
| E-Mail von A. Franz an die 11ITS3 (Dezember 2026) | Rahmen: Budget, Bestellliste, Ausbaustufen, Bewertung der Vorüberlegungen | gelesen |

Nicht geprüft und vor dem Bau zu klären: Pinout des gekauften Boards, I2C-Adressen der gekauften Module, Stromaufnahme von Motor und Summer, Strapping-Pins im Datenblatt, Schutzschaltung des Akkus, ob doom-nano ohne größere Änderungen auf dem ESP32 läuft. Die elektrischen Angaben zu Strom, Ladestrom und ADC beruhen auf Erfahrungswerten und Überschlagsrechnung.
