# Design-Notizen

Hier werden Entscheidungen festgehalten – **mit Begründung**. Das ist später
das Wertvollste beim Lernen ("warum hab ich das so gemacht?").

## Anforderungen (zu klären)

- Wofür genau? (Sonnen-Tracker / Laserpunkt / Roboter) → bestimmt Lichtstärke & Verstärkung
- Versorgung: 3,3 V oder 5 V?
- Ausgang: analog (4 Pins) oder digital (I²C mit ADS1115)?
- Größe / Befestigungslöcher (z. B. M3)?
- Handlöten → eher 0805/1206 und SOIC statt winziger Bauteile

## Schaltungsblöcke

### 1. Photodiode + Transimpedanzverstärker (pro Kanal)

```
           Rf (z. B. 100k–1M)
        ┌───/\/\/\───┐
        │    Cf      │
        ├────||──────┤
        │            │
  PD ───┴──(−)       │
  (K)      OpAmp ────┴──── Vout = I_pd · Rf
  GND ─────(+)  ← bzw. Vref (z. B. VCC/2 oder kleiner Offset)
```

- **Rf** bestimmt die Verstärkung: helleres Licht → kleineres Rf.
- **Cf** (einige pF) verhindert Schwingen und begrenzt Bandbreite/Rauschen.
- Photovoltaischer Betrieb (0 V über der Diode) = wenig Dunkelstrom, gut für Anfang.
- Bei Single-Supply: nicht-invertierenden Eingang leicht über GND legen,
  damit der OpAmp nicht an der unteren Rail klebt.

### 2. ADC (optional)

- ADS1115: Adresse per ADDR-Pin wählbar, Pull-ups für SDA/SCL (z. B. 4,7k)
  – prüfen, ob der Mikrocontroller schon welche hat.

### 3. Versorgung & Entkopplung

- 100 nF Keramik direkt an jedem IC-VCC-Pin, plus 1–10 µF Bulk am Eingang.

## Layout-Regeln, die ich anwenden will

- Durchgehende **GND-Fläche** auf der Unterseite.
- Photodioden **symmetrisch** um den Mittelpunkt (Koordinaten exakt setzen!).
- TIA-Eingänge kurz halten – hochohmige Knoten sind störempfindlich.
- Entkoppelkondensatoren so nah wie möglich am Pin.
- Hersteller-Design-Rules (Leiterbahnbreite, Abstände, Bohrungen) im DRC einstellen.
- Beschriftung: Pinbelegung der Header + Rev + Datum auf den Silkscreen.

## Offene Fragen

- …
