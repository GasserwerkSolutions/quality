# Modul 09: Medien & Bilder

> Alt-Text, moderne Formate, Lazy Loading, responsive Bilder, SVG, Video.
> 20 Checkpoints | Kategorie: Content

---

## MUST-Checks (Release-Blocker)

### MED-001 — Alle Bilder haben alt-Attribut
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Jedes `<img>` hat ein `alt`-Attribut. Informative Bilder: beschreibender Text. Dekorative Bilder: `alt=""`.
- **Warum:** WCAG 1.1.1 (Level A). Screen Reader lesen ohne alt den Dateinamen vor.
- **Test:** Alle `<img>` Tags auf alt-Attribut pruefen.

### MED-002 — Alt-Text beschreibt den Inhalt
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Alt-Texte beschreiben den INHALT/ZWECK des Bildes, nicht "Bild von..." oder den Dateinamen.
- **Warum:** Guter Alt-Text ermoeglicht blinden Nutzern das Verstaendnis des Bildinhalts. Google nutzt Alt-Text fuer die Bildersuche.
- **Test:** Alt-Texte auf Beschreibungsqualitaet pruefen. Faustregel: Augen schliessen, Alt-Text lesen — versteht man den Kontext?

### MED-003 — Bilder brechen nicht aus dem Container
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Alle Bilder haben `max-width: 100%` (CSS) und ragen nicht ueber ihren Container hinaus.
- **Warum:** Ueberlaufende Bilder verursachen horizontalen Scroll und brechen das Layout auf Mobile.
- **Test:** Viewport auf verschiedene Breiten setzen — kein Bild darf ueber den Container ragen.

### MED-004 — Lazy Loading fuer Below-the-Fold-Bilder
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Bilder unterhalb des sichtbaren Bereichs haben `loading="lazy"`.
- **Warum:** Reduziert die initiale Ladezeit erheblich. Nur die sichtbaren Bilder werden sofort geladen.
- **Test:** `<img>` Tags unterhalb des Viewports auf `loading="lazy"` pruefen.
- **Fehler vermeiden:** LCP-Bild (Hero-Image) NICHT lazy loaden!

### MED-005 — Bildgroesse-Attribute vorhanden
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Bilder haben `width` und `height` Attribute (oder CSS `aspect-ratio`).
- **Warum:** Browser reservieren Platz vor dem Laden — verhindert Layout Shifts (CLS).
- **Test:** `<img>` auf width/height oder CSS aspect-ratio pruefen.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### MED-006 — Moderne Bildformate (WebP/AVIF)
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Bilder werden in WebP (25-35% kleiner als JPEG) oder AVIF (50% kleiner) ausgeliefert.
- **Warum:** Deutlich kleinere Dateigroessen bei gleicher visueller Qualitaet.
- **Test:** Bild-URLs auf Format pruefen. `<picture>` mit `<source type="image/webp">` als Fallback ideal.

### MED-007 — Responsive Images (srcset/sizes)
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Bilder nutzen `srcset` und `sizes` fuer verschiedene Viewports/Pixeldichten.
- **Warum:** Ein 2000px Bild auf einem 375px Handy laed 5x mehr Daten als noetig.
- **Test:** Netzwerk-Tab pruefen — werden auf Mobile kleinere Bilder geladen?

### MED-008 — Keine ueberdimensionierten Bilder
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Bilder sind nicht groesser als ihre Darstellungsgroesse (max. 2x fuer Retina).
- **Warum:** Ein 4000x3000 Bild in einem 400px Container verschwendet 99% der Bandbreite.
- **Test:** Lighthouse "Properly size images" Audit.

### MED-009 — Bildkomprimierung angemessen
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** JPEG-Qualitaet 60-80%, WebP 70-85%. Keine unkomprimierten Bilder.
- **Warum:** Uebermaessige Qualitaet ist visuell nicht erkennbar, kostet aber deutlich mehr Dateigroesse.
- **Test:** Dateigroesse im Verhaeltnis zur Darstellungsgroesse pruefen. Hero-Image sollte < 200KB sein.

### MED-010 — SVG fuer Icons und Logos
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Icons und Logos verwenden SVG statt PNG/JPEG. SVGs sind inline oder per `<img>` eingebunden.
- **Warum:** SVGs sind verlustfrei skalierbar, oft kleiner als PNGs und schaerfer auf Retina-Displays.
- **Test:** Icons und Logos auf SVG-Format pruefen.

### MED-011 — SVG-Accessibility
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Informative SVGs haben `role="img"` und `aria-label` oder `<title>` Element. Dekorative SVGs: `aria-hidden="true"`.
- **Warum:** Ohne ARIA-Attribute sind SVGs fuer Screen Reader unsichtbar oder verwirrend.
- **Test:** SVG-Elemente auf ARIA-Attribute pruefen.

### MED-012 — Video mit Untertiteln
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Videos haben Untertitel (Captions) — entweder eingebrannt oder per `<track>` Element.
- **Warum:** WCAG 1.2.2 (Level A). Gehoerlose Nutzer und Menschen in lauten Umgebungen brauchen Untertitel.
- **Test:** Videos auf `<track kind="captions">` oder eingebrannte Untertitel pruefen.

### MED-013 — Video Autoplay deaktiviert
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Videos starten nicht automatisch. Falls doch: stumm und < 5 Sekunden.
- **Warum:** Automatisch abspielende Videos mit Ton stoeren Screen Reader und ueberraschen Nutzer. WCAG 1.4.2.
- **Test:** Videos auf `autoplay` Attribut pruefen. Falls vorhanden: `muted` muss ebenfalls gesetzt sein.

### MED-014 — Favicon in mehreren Groessen
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Favicon ist in mehreren Groessen vorhanden: `favicon.ico` (16x16, 32x32), `apple-touch-icon.png` (180x180), `favicon.svg` (skalierbar).
- **Warum:** Verschiedene Geraete und Kontexte (Browser-Tab, Lesezeichen, Home-Screen) brauchen verschiedene Groessen.
- **Test:** Favicon-Links im `<head>` auf verschiedene Groessen pruefen.

---

## COULD-Checks (Exzellenz)

### MED-015 — Art Direction per <picture>
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Bilder nutzen `<picture>` mit verschiedenen Quellen fuer verschiedene Viewports (z.B. Querformat auf Desktop, Hochformat auf Mobile).
- **Warum:** Unterschiedliche Bildausschnitte fuer verschiedene Geraete verbessern die visuelle Qualitaet.
- **Test:** Hero-Images auf `<picture>` mit Media-Queries pruefen.

### MED-016 — Bild-CDN / Image Optimization Service
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Bilder werden ueber einen Image CDN (Cloudinary, imgix, Vercel OG) ausgeliefert mit automatischer Optimierung.
- **Warum:** CDNs optimieren Bilder automatisch (Format, Groesse, Qualitaet) pro Request.
- **Test:** Bild-URLs auf CDN-Domain pruefen.

### MED-017 — LQIP (Low Quality Image Placeholder)
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Bilder zeigen einen unscharfen Platzhalter (Blur-Up) oder Farbflaeche, bis das volle Bild geladen ist.
- **Warum:** Verbessert die wahrgenommene Ladegeschwindigkeit — besser als ein leerer Platz.
- **Test:** Langsame Verbindung simulieren und Lade-Verhalten beobachten.

### MED-018 — Video Transkription
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Videos haben eine vollstaendige Texttranskription verfuegbar.
- **Warum:** WCAG 1.2.3 (Level A). Transkriptionen sind durchsuchbar, uebersetzbar und zugaenglich fuer alle.
- **Test:** Videos auf begleitende Transkription pruefen.

### MED-019 — Preload fuer LCP-Bild
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Das LCP-Bild (Hero) wird per `<link rel="preload" as="image">` im `<head>` vorab geladen.
- **Warum:** Preload startet den Download fruehzeitig und verbessert LCP um 100-500ms.
- **Test:** `<head>` auf Preload-Link fuer Hero-Image pruefen.

### MED-020 — Einheitlicher Bild-Stil
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Bilder auf der Website haben einen einheitlichen visuellen Stil (Farbtemperatur, Filter, Seitenverhaeltnis).
- **Warum:** Konsistenter Bildstil wirkt professionell und staerkt die Markenidentitaet.
- **Test:** Visuelle Pruefung der Bildkonsistenz auf der gesamten Website.
