# Satellite1 Top Plate mit geschlossenem LED-Ring (ohne Mehrfarbsystem)

*[English version](README.md)*

**Eine Top Plate für das Satellite1-Squircle-Gehäuse, bei der der LED-Diffusor direkt mitgedruckt wird. Kein Einsetzen, kein Klemmen, nur ein Filamentwechsel.**

## Warum?

Bei der Single-Material-Version werden Top Plate und transparenter Diffusorring getrennt gedruckt. Danach drückt man den Ring in die Nut. Bei mir ging das nicht: Der Ring passte nicht hinein und bildete beim Eindrücken eine Schlaufe.

Der Grund liegt in den Maßen meiner Projektdatei: Ring und Nut sind dort gleich groß (außen je ca. 86,28 mm), dazu kommt ein Rastwulst mit 0,25 mm Überstand pro Seite. Schon kleine Drucktoleranzen reichen dann, damit der dünne Ring zu lang für die Nut ist und ausweicht.

## Was ist anders?

- Die Ringnut ist an der Sichtseite mit einem 0,6 mm dicken Fenster verschlossen. Dahinter bleibt sie für das Licht der LEDs offen.
- Die ersten 0,6 mm der ganzen Platte werden transparent gedruckt, der Rest in der Gehäusefarbe.
- Taster, Tasterspalte und alle anderen Öffnungen der Top Plate sind unverändert.
- Über dem transparenten Teil liegen 11 geschlossene Farbschichten (ca. 0,9 mm), damit das Füllmuster nicht durchscheint.
- Grundlage ist die aktuelle Top Plate mit Unterstützung für Dichtungen (Stand 29.12.2026).

Der separate Diffusorring entfällt.

## Dateien

| Datei | Zweck |
|---|---|
| `Sat1.x Top Plate - closed LED ring.3mf` | OrcaSlicer-Projekt, fertig zum Slicen, mit Pause zum Filamentwechsel |
| `source/LED ring window 0.6 mm.stl` | Nur das ergänzte Fenster |
| `source/Sat1.x - Top Plate (original geometry).stl` | Unveränderte Top Plate in Drucklage, passend zum Fenster ausgerichtet |
| `source/Sat1.x - Top Plate single material (original).step` | Original-CAD-Datei von FutureProofHomes |
| `LICENSE.txt` | CERN-OHL-S-2.0 |

**Anderer Slicer:** Beide STL-Dateien zusammen als *ein Objekt mit mehreren Teilen* laden, nicht verschieben und vor der Schicht, die bei 0,6 mm beginnt, eine Pause einfügen.

## So wird gedruckt

1. Datei in OrcaSlicer öffnen und den eigenen Drucker und das eigene Filament auswählen.
2. Mit **transparentem PETG** starten. Die Sichtseite liegt unten.
3. Nach 0,6 mm, vor der Schicht bei 0,68 mm, hält der Drucker an. In der Vorschau prüfen, ob die Pause dort angezeigt wird.
4. Auf **PETG in Gehäusefarbe** wechseln, gut spülen, Reste von der Düse entfernen und fortsetzen.

| Einstellung | Wert |
|---|---|
| Düse | 0,4 mm |
| Schichthöhe | 0,08 mm, erste Schicht 0,2 mm |
| Stützen | keine |
| Brim | 3 mm |
| Material | ca. 57 g, davon ca. 8 g transparent |
| Druckzeit | ca. 3 h 30 min plus Wechsel, Pause nach ca. 25 min (Creality K1C, laut Slicer) |

## Gut zu wissen

- **Beide Filamente sollten PETG sein.** PLA und PETG haften schlecht aneinander, und die Taster bestehen aus beiden Lagen.
- Das transparente PETG vorher trocknen, damit keine Fäden die Tasterspalte zusetzen.
- Bei anderer Schichthöhe die Pause neu auf 0,6 mm setzen. Erkennt der eigene Drucker den Befehl `PAUSE` nicht, die Pause im Slicer neu einfügen.
- Die ganze Oberseite bekommt eine klare Deckschicht. Neben dem Ring kann ein leichter Lichtschein entstehen.

## Status

Die Datei wurde in OrcaSlicer ohne Warnungen gesliced. **Ein Testdruck steht noch aus.**

## Quelle und Lizenz

Original: **Satellite1-Enclosures von FutureProofHomes** und den Mitwirkenden des Projekts (u. a. G4Cab und alextrical)
https://github.com/FutureProofHomes/Satellite1-Enclosures

Verwendete Vorlage: „Sat 1.x Enclosure large - singlematerial (Orca Slicer Projectfile).3mf“ aus dem Ordner „OEM Enclosures/Satellite1.1 Smart Speaker Enclosure Kit“. Dort liegen auch die STEP-Dateien. Grundlage ist die Top Plate **mit Dichtungsunterstützung** (Stand 29.12.2026).

Lizenz des Originals und dieser Bearbeitung: **CERN Open Hardware Licence Version 2 – Strongly Reciprocal (CERN-OHL-S-2.0)**
Siehe [LICENSE.txt](LICENSE.txt).

**Geändert am 31.12.2026:** LED-Ringnut mit 0,6-mm-Fenster verschlossen, Pause zum Filamentwechsel eingefügt, geschlossene Bodenschichten auf 17 erhöht, Brim auf 3 mm gesetzt. Dies ist eine inoffizielle Bearbeitung und kein Produkt von FutureProofHomes. Bereitstellung ohne Gewähr.
