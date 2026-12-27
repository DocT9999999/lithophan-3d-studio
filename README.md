# Lithophan 3D Studio

Eigenständige Single-File-Web-App zur Erstellung und zum Export von 3D-Lithophanen (inkl. Sockel, Füßchen, Innenrand/Brim und Lampenschirm-Modus) als Binary-STL.

- **Aktuelle Version:** v2.8.6
- **Urheber:** Dr. Tobias Murthum
- **Hauptdatei:** `lithophan_studio_v2.8.6.html` (bzw. `index.html` im Repository)

## Features

- **Formen:** Grußkarte (`card`), Gebogen/Bogen (`curved`), Zylinder (`cylinder`), Welle (`wave`), Herz (`heart` mit signierter Fläche & Außen-Normalen), Testwürfel (`testcube`).
- **Druckqualität:** 4 Stufen (`Schnell` = 100, `Normal` = 160, `Fein` = 240, `Extra fein` = 320 Segmente) inkl. `segV`-Deckelung bei extremen Seitenverhältnissen (z. B. `320×220`).
- **Sockel & Lampenschirm:** Ohne, Massiv, Füßchen (2–4, mit Fuß-Clamping bei offenen Formen) sowie Lampenschirm-Modus (nur geschlossene Formen: Zylinder, Welle, Herz) mit Fassungsring (`15–70 mm`, geclampt mit sichtbarer `(begrenzt)`-Anzeige) und 3 oder 4 Streben.
- **Bildverarbeitung:** EXIF-Orientierung via `createImageBitmap` (mit Fallback auf `FileReader` + `Image` und Fehler-Toast inkl. HEIC-Hinweis), Bilddrehung (`0°`, `↻ 90°`, `180°`, `↺ 90°`), drehungsgerechtes Pan, `Füllen`/`Einpassen`, Hintergrundton, Kontrast, Gamma, Invertierung sowie 1024-stufige Tonwert-LUT (`buildToneLUT()`).
- **Naht-Überblendung:** Smoothstep-Überblendung an geschlossenen Konturen gegen `getThicknessAt(0, v)` über einen konturlängenabhängigen Bereich.
- **Druckbett-Prüfung:** Symmetrisches 20-mm-Grid (`bedW × bedD`) und Höhenprüfung (`bedH`) mit Warnbanner ohne Export-Sperre.
- **KI-Bild-Prompt:** DE/EN umschaltbar, Clipboard-API mit Fallback, Form-Kontext, rotationsbereinigtes Seitenverhältnis sowie Collage-Modus (2–5 Szenen).
- **Persistenz:** Versionierter `localStorage`-Speicher (`lithoStudio.v1`) mit Whitelist-Validierung, 250-ms-Debounce, `beforeunload`-Flush und echtem Reset auf `DEFAULT_STATE`.
- **STL-Export:** Binary STL (Z-up) mit Qualitäts-, Rotations- und Lampenschirm-Suffix sowie `flushRebuild()` vor dem Export.

## Schnellstart

1. `lithophan_studio_v2.8.6.html` im gewünschten Verzeichnis (z. B. `D:\`) ablegen.
2. Datei im Browser öffnen (Chrome, Safari, Firefox, Edge).
3. Motiv laden (oder Demobild nutzen), Form/Maße anpassen und über **↓ Lithophan STL** exportieren.

> **Hinweis zu Internetzugang:** Tailwind CSS, Schriftarten und Three.js r128 werden über CDN geladen. Ohne Internetzugang startet die 3D-Vorschau nicht.

## Slicer-Hinweis (Reparatur / Union)

Exportierte STL-Dateien mit **Lampenschirm** (Fassungsring + Streben) oder **Innenrand (Brim)** enthalten überlappende Teilkörper. Bitte im Slicer (z. B. PrusaSlicer, Bambu Studio oder Windows-Reparatur) ggf. die Mesh-Reparatur bzw. Vereinigung ausführen.
