# Quadrant Light Sensor PCB

Ein kleines PCB mit vier Photodioden in Quadranten-Anordnung. Aus den vier
Helligkeitswerten lässt sich bestimmen, **aus welcher Richtung das Licht kommt**
– z. B. für einen Sonnen-Tracker, eine Laserpunkt-Positionserkennung oder
einen lichtfolgenden Roboter.

> Hauptzweck dieses Repos: **PCB-Design lernen** – vom Schaltplan über das
> Layout bis zur Bestellung und Inbetriebnahme. Fehler und Revisionen sind
> ausdrücklich Teil des Projekts und werden dokumentiert.

## Funktionsprinzip

```
        ┌─────────┬─────────┐
        │   Q1    │   Q2    │         X = (Q2 + Q4) − (Q1 + Q3)
        │  (A)    │  (B)    │         Y = (Q1 + Q2) − (Q3 + Q4)
        ├─────────┼─────────┤
        │   Q3    │   Q4    │         normiert durch Summe Q1..Q4
        │  (C)    │  (D)    │
        └─────────┴─────────┘
```

Jede Photodiode liefert einen kleinen Strom proportional zur Lichtmenge.
Ein Transimpedanzverstärker (TIA) wandelt ihn in eine Spannung, die ein ADC
oder Mikrocontroller einliest. Ein Steg/Shade zwischen den Quadranten
verstärkt den Richtungseffekt.

## Geplante Hardware (Rev A – Entwurf)

| Block            | Vorschlag                          | Warum                                   |
|------------------|------------------------------------|-----------------------------------------|
| Sensoren         | 4× BPW34 (oder 4-Quadranten-Diode) | günstig, gut dokumentiert, handlötbar   |
| Verstärker       | MCP6004 (4× Rail-to-Rail OpAmp)    | ein IC für alle vier Kanäle, 3,3–5 V    |
| ADC (optional)   | ADS1115 (16 bit, 4 Kanäle, I²C)    | Ausgabe direkt digital                  |
| Versorgung       | 3,3 V oder 5 V über Pin-Header     | einfach an Arduino/ESP32/Raspberry Pi   |
| Anschluss        | 2,54-mm-Header (VCC, GND, SDA, SCL bzw. 4× analog) | Breadboard-freundlich |
| Platine          | 2 Lagen, ca. 30 × 30 mm            | billig bei JLCPCB/PCBWay/Aisler         |

Details und Begründungen: [docs/design-notes.md](docs/design-notes.md)

## Repo-Struktur

```
hardware/      KiCad-Projekt (Schaltplan, Layout, Footprints)
docs/          Design-Notizen, Lernlog, Bilder
datasheets/    Links zu Datenblättern (PDFs werden nicht eingecheckt)
firmware/      Testcode zum Auslesen (z. B. Arduino/ESP32)
```

## Tools

- [KiCad](https://www.kicad.org/) (Version 9 oder neuer)
- Optional: [KiBot](https://github.com/INTI-CMNB/KiBot) für automatische Gerber/BOM-Exports

## Status

- [ ] Anforderungen festlegen
- [ ] Schaltplan
- [ ] Footprints zuordnen
- [ ] Layout & DRC
- [ ] Review
- [ ] Bestellung Rev A
- [ ] Bestückung & Test
- [ ] Lessons Learned → Rev B

Fortschritt und Gelerntes: [docs/learning-log.md](docs/learning-log.md)

## Lizenz

Copyright 2026 FeunLx

Dieses Projekt (Hardware-Design und Dokumentation) steht unter der
**CERN Open Hardware Licence Version 2 – Permissive** (CERN-OHL-P-2.0),
siehe [LICENSE](LICENSE).

SPDX-License-Identifier: CERN-OHL-P-2.0

Das Design wird „wie besehen“ bereitgestellt, ohne jegliche Gewährleistung
(siehe Abschnitt 5 der Lizenz).
