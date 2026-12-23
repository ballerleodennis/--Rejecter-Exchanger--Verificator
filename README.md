Ich sehe mir die Sache an, bevor ich dir Pin-Nummern nenne – das ist ein ICT S7A (Modell S7A42K0MEU3H3, MDB-Firmware 8.26, Euro-Validator, 9–24 V DC).

## Kurzfassung: Was schon steht

**Platine identifiziert:** ICT S7A (S7A42K0MEU3H3), MDB-Firmware 8.26, Euro-Validator, 9–24 V DC, 12-V-„Sleep"-Ausführung. Der 28-polige Stecker ist der Schnittstellenanschluss; die Steckerbelegung als Bild hast du oben.

**Stromversorgung:** Kein separates Netzteil-Pärchen an der Platine – das Gerät holt sich Saft und Daten über denselben Stecker.
- **Pin 1** = DC +12…24 V (Eingang)
- **Pin 20** = GND / Minus
- **Pin 28** = MDB-Masse, zusätzlich auf Pin 20 legen
- Nimm **24 V, mindestens 3 A** (im Betrieb zieht der Motor kurzzeitig bis 2 A).

**RX/TX:** **Pin 6 = MDB_RXD (BA−)**, **Pin 14 = MDB_TXD (BA+)**. **Pin 17 = Wake-Up** – bei 24-V-Normalbetrieb nicht nötig, im Sleep-Betrieb an DTR o. ä.

**Wichtig:** Das sind keine UART-Pegel für einen USB-Seriell-Adapter. MDB ist ein 9-Bit-Bus mit 34-V-Pegeln und braucht einen Master, der pollt. Deshalb der Umweg über eine Konverterbox (MDB-RS232 / MDB2USB von Waferstar) – die liefert 24 V durch, übersetzt auf COM/USB und bringt Testsoftware mit.

## Was noch offen ist

1. **Lötpunkte am Stecker verifizieren:** Pin 1 am eckigen Pad, dann ungerade/gerade Reihen durchzählen. Wegen der Perspektive in den Fotos ist die Zählung nicht 100 % bestätigt – vor dem Anlöten mit Durchgangsprüfer/Multimeter gegen Masse (Pin 20) prüfen.
2. **DIP-Schalter auf MDB stellen** (Werkseinstellung oft Pulse): 1 = OFF, 2 = ON, 3 = OFF, 4 = ON. Firmware 8.26 ist bereits MDB.
3. **Windows-Seite:** Konverterbox (USB-Variante → virtueller COM-Port + Treiber), 24-V/3-A-Netzteil, Testsoftware von Waferstar, MDB-Protokoll V4.3 als Referenz. Kabel/Steckergehäuse für den 28-Pin-Stecker (2,54 mm) besorgen.
4. **Bezel:** Das Gerät läuft nur mit montiertem Einwurf-Trichter zuverlässig – Foto 3 zeigt es ohne.

Sag Bescheid, wenn ich die Pin-Zählung anhand eines schärferen Fotos der Steckerleiste gegenprüfen soll.




PART 2: 

Das Foto ist brauchbar – man sieht das Steckerfeld jetzt von der Lötseite: **zwei Reihen à 14 Pads**, die Steckerleiste selbst sitzt auf der Gegenseite. Die Pads sind schon verzinnt, du lötest also auf vorhandene Lötstellen.

**Was ich sehe:** Die roten Markierungen sitzen links und rechts der beiden Pad-Spalten, die Pfeile zeigen auf den oberen Bereich. Eine Pin-1-Markierung ist im Bild nicht erkennbar (kein „1"-Aufdruck, kein eckiges Pad sichtbar) – deshalb zuerst die Zählrichtung mit dem Multimeter festlegen.

## Pin 1 bestimmen (Durchgangsprüfer, 2 Minuten)

Zählregel bei 2×14: Pin 1 und 2 liegen am selben Ende, ungerade Pins in der einen Reihe, gerade in der anderen. **GND sitzt auf Pin 20 und Pin 28** – das macht die Sache eindeutig:

1. Multimeter auf Durchgang/Piep. Masse-Referenz: Ring der Schraube rechts unten oder Minus am großen Elko.
2. Alle Pads antippen. **Genau zwei Pads piepen** – die sind Pin 20 und Pin 28. Sie liegen 8 Pads auseinander, in derselben Spalte.
3. Das **äußerste** dieser beiden Pads (das am Ende der Spalte) ist **Pin 28**. Diese Spalte ist die gerade Reihe.
4. Die gegenüberliegende Spalte ist die ungerade Reihe – das äußerste Pad am selben Ende ist **Pin 1**.

Gegenprobe für Pin 1: Diodentest von Pin 1 gegen Masse zeigt in einer Richtung ~0,3–0,6 V (Schutzdiode). 0 Ω wäre falsch.

## Positionen (Bezug: das Ende, an dem Pin 1 liegt)

| Signal | Pin | Position |
|---|---|---|
| +12…24 V | 1 | ungerade Spalte, 1. Pad vom Ende |
| MDB_RXD (BA−) | 6 | gerade Spalte, 3. Pad vom Ende |
| MDB_TXD (BA+) | 14 | gerade Spalte, 7. Pad vom Ende |
| Wake-Up | 17 | ungerade Spalte, 9. Pad vom Ende |
| GND | 20 | gerade Spalte, 10. Pad vom Ende |
| MDB-Masse | 28 | gerade Spalte, letztes Pad |

Alle übrigen Pads bleiben frei. Falls die Messung die Zählung spiegelt (die piependen Pads liegen „falsch herum"), gilt die Tabelle spiegelbildlich – dann ist Pin 1 das letzte Pad der ungeraden Spalte und die Positionen zählen vom anderen Ende.

## Löten

- Reihenfolge: erst 20 + 28 (beide auf dieselbe Minus-Ader), dann 6, 14, 17, zuletzt 1.
- 0,14–0,25 mm², dünn und kurz, Flußmittel, zügig arbeiten – die Pads liegen dicht, nicht brücken.
- Vor dem Einschalten: 1 gegen 20 darf **nicht** 0 Ω sein, 20 gegen 28 **muss** 0 Ω sein.
- Adern mit Schrumpfschlauch sichern und am Gehäuse zugentlasten, damit nichts in den Scheinweg hängt.

Sag mir, welche Spalte gepiept hat (links oder rechts) und ob die zwei Pads am oberen oder unteren Ende lagen – dann bestätige ich dir die endgültige Zuordnung, bevor du Strom draufgibst.