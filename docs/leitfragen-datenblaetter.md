# Leitfragen: Datenblätter lesen

Keine Antworten, nur Fragen. Ziel: jeden Wert, den ich ins Design übernehme,
**selbst gefunden und begründet** haben. Antworten (mit Seitenzahl!) in
[design-notes.md](design-notes.md) eintragen.

## Wie man ein Datenblatt liest (allgemein)

1. **Seite 1 zuerst**: Features, Anwendungen, Blockschaltbild – passt das Teil überhaupt?
2. **Absolute Maximum Ratings**: Grenzen, die *nie* überschritten werden dürfen (≠ Betriebswerte!).
3. **Electrical Characteristics**: die eigentlichen Werte. Achte auf *Min/Typ/Max* und die
   **Testbedingungen** in der Spalte daneben (Spannung, Temperatur, Last).
4. **Diagramme**: zeigen, wie sich Werte ändern (Temperatur, Spannung, Licht ...).
5. **Application Information / Typical Application**: der Hersteller zeigt, wie er es verschalten würde.
6. **Package / Land Pattern**: Maße für den Footprint.

Faustregel: Wenn du einen Wert benutzt, schreib dazu, ob es *typ* oder *max* ist – und warum du diesen nimmst.

---

## BPW34 (Photodiode)

1. Welche Fläche hat die aktive Zone? Warum ist das für einen Quadrantensensor interessant?
2. Wie viel **Fotostrom** liefert die Diode – und bei welcher Beleuchtung ist das angegeben?
   Wie verhält sich der Strom, wenn das Licht 10× heller wird?
3. Bei welcher **Wellenlänge** ist die Diode am empfindlichsten? Passt das zu Sonnenlicht, LED oder Laser?
4. Was ist der **Dunkelstrom**, und wovon hängt er ab? Warum stört er dich?
5. Welche **Kapazität** hat die Diode, und wie ändert sie sich mit der Sperrspannung?
   (Merken – wird beim OpAmp wichtig.)
6. Wie groß ist der **Öffnungswinkel** (Halbwinkel)? Was bedeutet das für die Richtungserkennung?
7. Welcher Pin ist **Anode**, welcher **Kathode**, und wie erkennt man das am Bauteil?
8. Bonus: Was ist der Unterschied zwischen *photovoltaischem* und *photoconductive* Betrieb –
   und welchen willst du?

## MCP6004 (OpAmp)

1. In welchem **Versorgungsspannungsbereich** läuft er? Passt 3,3 V und 5 V?
2. Was heißt **Rail-to-Rail Input/Output** – und wie nah kommt der Ausgang *wirklich* an 0 V und VDD?
   (Testbedingungen beachten!)
3. Wie groß ist der **Input Bias Current**? Vergleiche mit dem Fotostrom der BPW34 – ist er vernachlässigbar?
4. Wie groß ist die **Offsetspannung**? Was macht sie mit deinem Signal, wenn Rf groß ist?
5. Was ist das **Gain-Bandwidth Product**? Brauchst du viel davon, um Licht zu messen?
6. Welche **Gehäuse** gibt es für die 4-fach-Version? Welches kannst du gut von Hand löten?
7. Wie ist die **Pinbelegung** des gewählten Gehäuses? Wo liegen VDD und VSS?
8. Was empfiehlt das Datenblatt zur **Entkopplung** der Versorgung?

## ADS1115 (ADC)

1. Was ist der Unterschied zwischen **single-ended** und **differential** Messung?
   Wie viele Kanäle hast du jeweils?
2. Was macht der **PGA** (Full-Scale Range)? Welcher Bereich passt zu deinem TIA-Ausgang?
3. Welchen Spannungsbereich dürfen die **Analogeingänge** haben – und was passiert darüber?
4. Wie werden die **I²C-Adressen** eingestellt? Wie viele ADS1115 könnte man an einen Bus hängen?
5. Wie viele **Samples pro Sekunde** sind möglich? Wie viele brauchst du?
6. Was ist der **ALERT/RDY**-Pin, und brauchst du ihn?
7. Was steht zu **Pull-up-Widerständen** an SDA/SCL?
8. Was steckt in der **Bestellnummer** (z. B. das Gehäusekürzel)? Welches Gehäuse ist das,
   und wie fein ist der Pinabstand? Kannst du das löten?
9. Prüfe: Gehört *ads1115l.pdf* oder *ads1115.pdf* zu deinem Bauteil?

---

## Danach: die Fragen, die alles verbinden

- Wenn die BPW34 bei deinem Licht Strom **I** liefert und der ADC maximal **U** messen soll:
  Welches **Rf** brauchst du? (Ohmsches Gesetz reicht!)
- Was passiert bei viel helleren Licht als geplant? Wie würdest du das abfangen?
- Wofür braucht man **Cf** parallel zu Rf? (Stichwort: Diodenkapazität + OpAmp = Schwingen?)
