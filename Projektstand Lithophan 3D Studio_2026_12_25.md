# STATE.md – Lithophan 3D Studio

**Stand:** 2026-12-25  
**Aktuelle Version:** `v2.6.6` (einheitlich in `<title>`, Badge und Footer)  
**Urheber:** Dr. Tobias Murthum (`<meta name="author">` + Footer)

---

## 1. Fertige Dateien

- **`lithophan_studio.html` (`v2.6.6`)**  
  Eigenständige Single-File-Web-App (HTML, Tailwind CSS, Three.js r128, OrbitControls, JavaScript). Sofort lauffähig, keine externen Projektdateien nötig.

---

## 2. Abgeschlossener Stand & Verifizierte Features

### Geometrie & Export
- **Formen:** Grußkarte (`card`), Gebogen/Bogen (`curved`), Zylinder (`cylinder`), Welle (`wave`), Herz (`heart`, geglättete Kontur + Zentrierung), Testwürfel (`testcube`, oben/unten offen, Seite = Breite).
- **Endkappen-Winding:** Korrigiert (`addCap(0, false)` / `addCap(Ende, true)`) – exaktes Sollvolumen an Karten-/Bogen-Sockeln und allen Füßchen.
- **Füßchen an geschlossenen Formen:** Endringe laufen korrekt über die Bogenlänge (`!closeEnds && closed && ...`).
- **Sockel & Nuttiefe (seit v2.6.4–v2.6.6):**
  - `baseFloor` wird unabhängig von der Nuttiefe über **Bodenstärke** (`baseH`) bzw. **Bodenstärke Füßchen** (`footH`) gesteuert.
  - **Nuttiefe** (`slotDepth`) ist separat regelbar (`2.0–12.0 mm`, Standard `6.0 mm`).
  - Gesamthöhe (`baseFloor + slotDepth`) wird bei beiden Reglern einheitlich als `(Σ 14.0)` angezeigt.
  - Explosionsansicht verschiebt nur `lithoMesh.position.y`; STL-Export setzt Y immer auf `0`.
- **Innenrand (Brim):**
  - Nur sichtbar/aktiv bei **Ohne Sockel** und nur für **Grußkarte**, **Gebogen (Bogen)** und **Welle**.
  - Echte, exportierbare Geometrie (`0.8 mm` hoch) mit **`+0.3 mm` Überlappung** in die Lithophan-Wand hinein.
  - Beim Bogen mit geschlossenen Endkappen; wird zusammen mit dem Lithophan in dieselbe STL exportiert.
- **STL-Export:** Binary STL, Z-up, separate Exports für Lithophan (+ Brim) und Sockel.

### UI & Prüfung
- **Druckbett-Prüfung:** Prüft Breite, Tiefe (`bedW × bedD`) **und** Gesamthöhe (`bedH`, Standard `180 mm` für Prusa Mini). Bezieht `brimMesh` und `baseGroup` in die Bounding-Box mit ein. Zeigt Warnung ohne Export-Sperre.
- **Modus „Ohne“:** Blendet wirkungslose Sockel-Regler (inkl. Explosionsansicht) über `baseControlsWrap` sauber aus; Innenrand bleibt sichtbar.
- **Reset-Buttons:** Kamera-Reset sowie `Zoom/Versatz zurücksetzen` (setzt `zoom`, `panX`, `panY` inkl. UI-Werte zurück).
- **KI-Bild-Prompt:** DE/EN umschaltbar mit Kopierfunktion, passendem Seitenverhältnis und Panorama-Hinweis bei geschlossenen Formen.

---

## 3. Offene Bugs / Code-Baustellen

- **Keine bekannten Bugs im Code.** Alle Geometrie-, Winding- und UI-Punkte sind bereinigt.

---

## 4. Nächster Schritt

- **Praxistest / Testdruck (noch offen):**
  1. **Herz (140 mm)** im Slicer prüfen und drucken – einmal mit **massivem Sockel**, einmal mit **3 Füßchen**.
  2. **Grußkarte ohne Sockel mit Innenrand (Brim)** drucken und Haftung sowie Ablösbarkeit prüfen.
  3. Hinweis für Prusa Mini (`180 mm` Bauhöhe): Bei Herz/Welle mit `140 mm` Breite sehr breites Panorama (`~3:1` bis `3.8:1`) verwenden oder Höhe manuell auf `120–150 mm` begrenzen.
