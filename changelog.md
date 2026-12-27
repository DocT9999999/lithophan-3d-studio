# Changelog

Alle nennenswerten Änderungen an **Lithophan 3D Studio** sind in dieser Datei dokumentiert.

## [v2.8.6] - 2026-12-27

### Hinzugefügt
- Hinweisbox im Tab **3. Prompt & Bett** zur erforderlichen Mesh-Reparatur bzw. Union bei überlappenden Teilkörpern.
- Erweiterter Export-Toast beim Export eines Lampenschirms (`im Slicer ggf. reparieren/unionen`).

### Geändert
- Versionsnummer einheitlich auf `v2.8.6` angehoben (`<title>`, Header-Badge, Footer).

## [v2.8.5] - 2026-12-27

### Hinzugefügt
- 1024-stufige Tonwert-LUT (`buildToneLUT()` / `applyToneLUT()`) für Kontrast, Gamma und Invertierung (inkl. `adjustedBgTone()`).

### Geändert
- Obergrenze für `segV` in `rebuildScene()` eingeführt (`Math.min(segU, 220)` für offene Formen, `Math.round(segU * 1.35)` für geschlossene Formen).

## [v2.8.4] - 2026-12-27

### Behoben
- Herz-Umlaufrichtung über `computeSignedHeartArea()` auf negative XZ-Orientierung normiert (konsistent zu Zylinder und Welle).
- `minRay` beim Herz auf `state.width * 0.10` skaliert; `cachedMinWall` nutzt `minDist = 0`.
- Winkelspreizung der Herz-Strebenanker auf `hitCenter` bezogen.

## [v2.8.3] - 2026-12-27

### Hinzugefügt
- Gezielte Strebenanker (`getLampSpokeAnchors()`) für den Herz-Lampenschirm (3 oder 4 Streben) und Normalenprüfung über signierte Fläche.

## [v2.8.2] - 2026-12-27

### Behoben
- NaN-sichere Validierung für `feetCount`, `lampSpokes` und `imgRotation`.
- `saveTimer` wird nach dem Schreiben auf `null` gesetzt; gespeicherte Breiten werden auf 2-mm-Schritte gerastet.

## [v2.8.1] - 2026-12-27

### Hinzugefügt
- Vollständige `localStorage`-Validierung & Clamping (`validateAndClampState()`), 250-ms-Save-Debounce, `beforeunload`-Flush und echter Reset auf `DEFAULT_STATE`.
- Einheitliche Toggle-Logik (`setToggleGroupActive()`) für Füßchen- und Streben-Buttons sowie Bildlade-Fehlerbehandlung inkl. Input-Reset.

## [v2.8.0] - 2026-12-27

### Hinzugefügt
- EXIF-Orientierung über `createImageBitmap` (mit Fallback), drehungsgerechtes Pan, versionierter `localStorage`-Speicher (`lithoStudio.v1`) und Ausblenden von `rowHeightAuto` bei nicht unterstützten Formen.

## [v2.7.10] - 2026-12-27

### Behoben
- Drehrichtung in `inverseRotateUV()` korrigiert (`↻ 90°` / `↺ 90°`).
- Smoothstep-Naht-Überblendung in `getThicknessWrapped()` gegen `getThicknessAt(0, v)` korrigiert.
- Konsistentes `heightAuto`-Start- und Toast-Verhalten.

## [v2.7.9] - 2026-12-27

### Hinzugefügt
- `heightAuto`-Flag mit Checkbox, `flushRebuild()` mit `rebuildToken` vor STL-Export, Dicken-Grid-Cache, `cachedBgTone`, `requestAnimationFrame`-Bündelung, Fuß-Clamping, Rotations-Seitenverhältnis im KI-Prompt und `_rot<deg>` im STL-Dateinamen.

## [v2.7.8] - 2026-12-27

### Hinzugefügt
- Bilddrehung (`0°`, `90°`, `180°`, `270°`) und Universal-CSS-Reset `*, *::before, *::after`.

## [v2.6.6 – v2.7.7]

- Vorgängerstände (u. a. 4-stufige Qualität, Collage-Prompt, Lampenschirm-Modus, 8-Punkt-Trapez-Prismen, `sharedMaterials`, symmetrisches 20-mm-Druckbett-Grid, 72-Winkel-Abtastung mit Cache).
