# Modul 07: Typografie & Lesbarkeit

> Schriftgroessen, Zeilenhoehe, Lesebreite, Font-Pairing, Hierarchie.
> 18 Checkpoints | Kategorie: Design

---

## MUST-Checks (Release-Blocker)

### TYP-001 — Body-Schriftgroesse mindestens 16px
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Fliesstext hat eine Schriftgroesse von mindestens 16px (1rem bei 16px root).
- **Warum:** Text unter 16px ist auf Mobilgeraeten schwer lesbar. Google bewertet zu kleine Schrift negativ fuer Mobile Usability. Browser-Default ist 16px aus gutem Grund.
- **Test:** Body-Text font-size in DevTools pruefen.

### TYP-002 — Zeilenhoehe 1.5 bis 1.8 fuer Fliesstext
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Body-Text hat `line-height` zwischen 1.5 und 1.8 (einheitenlos).
- **Warum:** Zu enger Zeilenabstand (< 1.3) erschwert das Lesen, besonders fuer Menschen mit Legasthenie. WCAG 1.4.12 (Level AA) empfiehlt mindestens 1.5.
- **Test:** Body line-height in DevTools pruefen.
- **Fehler vermeiden:** Einheitenlose Werte verwenden (`line-height: 1.5`, nicht `line-height: 24px`) — sie skalieren mit der Schriftgroesse.

### TYP-003 — Maximale Lesebreite 75 Zeichen
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Textbloecke haben eine maximale Breite von ca. 75 Zeichen (`max-width: 75ch` oder aequivalent).
- **Warum:** Ueber 80 Zeichen pro Zeile verlangsamt das Lesen, weil die Augen den Zeilenanfang verlieren. Optimal: 45-75 Zeichen.
- **Test:** Zeilenlaenge im laengsten Absatz zaehlen oder `max-width` pruefen.

### TYP-004 — Visuelle Heading-Hierarchie erkennbar
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** H1 ist visuell groesser als H2, H2 groesser als H3 etc. Die visuelle Hierarchie spiegelt die semantische wider.
- **Warum:** Nutzer scannen Seiten nach Ueberschriften. Wenn H3 groesser aussieht als H2, ist die Seitenstruktur verwirrend.
- **Test:** Heading-Groessen vergleichen: H1 > H2 > H3 > H4.

### TYP-005 — Ausreichender Kontrast fuer Text
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Text hat mindestens 4.5:1 Kontrast zum Hintergrund (3:1 fuer grossen Text). Details in A11Y-003.
- **Warum:** WCAG 1.4.3 (Level AA). Unzureichender Kontrast ist der haeufigste Barrierefreiheits-Fehler.
- **Test:** Alle Text/Hintergrund-Kombinationen mit Kontrast-Checker pruefen.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### TYP-006 — Absatzabstand mindestens 1.5em
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Absaetze (`<p>`) haben `margin-bottom` von mindestens 1.5em (oder aequivalent).
- **Warum:** Abstaende zwischen Absaetzen verbessern die Lesbarkeit und Struktur-Erkennung. WCAG 1.4.12 empfiehlt 2x Zeilenhoehe.
- **Test:** Absatzabstaende in DevTools pruefen.

### TYP-007 — Maximal 2-3 Schriftfamilien
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Seite verwendet maximal 2-3 verschiedene Schriftfamilien.
- **Warum:** Zu viele Schriften wirken unprofessionell und erhoehen die Ladezeit (jeder Font = HTTP-Request).
- **Test:** Alle verwendeten font-family-Werte zaehlen.

### TYP-008 — Font-Gewicht fuer Betonung
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Mindestens 2 Font-Gewichte im Einsatz (z.B. Regular 400 + Bold 700) fuer klare Textbetonung.
- **Warum:** Ohne Gewichtsvarianten fehlt die typografische Hierarchie. Kursiv allein reicht nicht fuer Barrierefreiheit.
- **Test:** Font-weight-Werte pruefen.

### TYP-009 — Kein Textblock in Grossbuchstaben
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** `text-transform: uppercase` wird nur fuer kurze Elemente (Buttons, Labels, Nav-Items) verwendet, nie fuer Fliesstext.
- **Warum:** GROSSBUCHSTABEN-TEXT ist 20-30% langsamer zu lesen. Fuer Screen Reader klingen Grossbuchstaben wie Abkuerzungen.
- **Test:** Bloecke mit `text-transform: uppercase` auf Textlaenge pruefen.

### TYP-010 — Textausrichtung links (LTR-Sprachen)
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Fliesstext ist linksbuendig (`text-align: left`), nicht im Blocksatz oder zentriert.
- **Warum:** Blocksatz (`justify`) erzeugt ungleichmaessige Wortabstaende und ist schwerer lesbar. Zentrierter Fliesstext ist fuer lange Texte ungeeignet.
- **Test:** Body-Text text-align pruefen. Zentrierter Text nur fuer Ueberschriften/kurze Elemente.

### TYP-011 — Wortabstand und Buchstabenabstand normal
- **Prioritaet:** SHOULD | **Schwere:** Niedrig
- **Pruefung:** `letter-spacing` und `word-spacing` sind nicht negativ oder extrem. WCAG 1.4.12 fordert: Nutzer koennen letter-spacing auf 0.12em und word-spacing auf 0.16em erhoehen, ohne dass Inhalt verloren geht.
- **Warum:** Angepasste Abstaende helfen Menschen mit Legasthenie.
- **Test:** Bei erhoehtem letter-spacing (0.12em) und word-spacing (0.16em) Content pruefen.

### TYP-012 — Systemschriften als Fallback
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Font-Stacks enden mit System-Fallback: `..., system-ui, -apple-system, sans-serif`.
- **Warum:** Falls Web Fonts nicht laden, wird ein vernuenftiger Fallback angezeigt statt Times New Roman.
- **Test:** font-family-Deklarationen auf Fallback-Fonts pruefen.

---

## COULD-Checks (Exzellenz)

### TYP-013 — Responsive Schriftgroessen (clamp)
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Ueberschriften nutzen `font-size: clamp(min, preferred, max)` fuer fliessende Skalierung.
- **Warum:** Statt sprunghafte Groessenaenderungen an Breakpoints skaliert clamp() fliessend.
- **Test:** Heading font-size auf `clamp()` pruefen.

### TYP-014 — Typografische Feinheiten
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Echte Anfuehrungszeichen (nicht "..." sondern „..."), korrekte Gedankenstriche (–), geschuetzte Leerzeichen vor Einheiten.
- **Warum:** Typografische Korrektheit wirkt professionell und verbessert die Lesbarkeit.
- **Test:** Text auf typografische Zeichen pruefen.

### TYP-015 — Optimale Schriftgroesse fuer Ueberschriften
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** H1: 32-48px, H2: 24-36px, H3: 20-28px (oder proportionale Skalierung).
- **Warum:** Konsistente, proportionale Heading-Groessen ergeben eine professionelle Typografie.
- **Test:** Heading-Groessen auf Proportionalitaet und angemessene Groesse pruefen.

### TYP-016 — Textdekoration fuer Abkuerzungen
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Abkuerzungen verwenden `<abbr title="Ausgeschriebener Text">`.
- **Warum:** Screen Reader und Tooltips zeigen die volle Bedeutung der Abkuerzung.
- **Test:** Bekannte Abkuerzungen auf `<abbr>` Element pruefen.

### TYP-017 — Font-Feature-Settings
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** OpenType-Features wie Ligaturen, Old-Style-Ziffern oder Kerning sind aktiviert, wo sinnvoll.
- **Warum:** OpenType-Features verbessern die Textqualitaet auf einem professionellen Niveau.
- **Test:** CSS auf `font-feature-settings` oder `font-variant-*` pruefen.

### TYP-018 — Text-Rendering optimiert
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** `text-rendering: optimizeLegibility` oder `optimizeSpeed` ist bewusst gewaehlt.
- **Warum:** `optimizeLegibility` aktiviert Kerning und Ligaturen, kann aber bei grossen Textmengen Performance kosten.
- **Test:** CSS auf text-rendering Property pruefen.
