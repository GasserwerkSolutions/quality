# Modul 06: Responsive Design & Mobile

> Mobile-First, Breakpoints, Touch-Targets, Viewport, Container Queries.
> 20 Checkpoints | Kategorie: Design

---

## MUST-Checks (Release-Blocker)

### RES-001 — Viewport Meta-Tag korrekt
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** `<meta name="viewport" content="width=device-width, initial-scale=1">` vorhanden. Kein `maximum-scale` oder `user-scalable=no`.
- **Warum:** Ohne Viewport rendert mobile Browser die Desktop-Ansicht verkleinert. Zoom-Einschraenkung verletzt WCAG 1.4.4.
- **Test:** Meta-Tag pruefen, auf Mobile-Geraet testen.

### RES-002 — Kein horizontaler Scroll auf Mobile
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Bei 375px Viewport-Breite tritt kein horizontaler Scroll auf.
- **Warum:** Horizontaler Scroll auf Mobile ist das haeufigste UX-Problem und Zeichen fehlender Responsiveness.
- **Test:** Chrome DevTools > Device Mode > 375px > horizontalen Scroll pruefen. Auch mit echtem Geraet testen.
- **Fehler vermeiden:** Haeufige Ursachen: Feste Breiten (`width: 800px`), `vw`-Einheiten ohne Scrollbar-Beruecksichtigung, Tabellen ohne Overflow.

### RES-003 — Text lesbar ohne Zoom auf Mobile
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Fliesstext ist auf 375px Viewport ohne Zoom lesbar (mindestens 16px Schriftgroesse).
- **Warum:** Text unter 12px erfordert Pinch-to-Zoom und frustriert Nutzer. Google bewertet Text-Lesbarkeit fuer Mobile Rankings.
- **Test:** DevTools > Device Mode > Schriftgroesse visuell und per Inspektor pruefen.

### RES-004 — Touch-Targets mindestens 44x44px
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Alle klickbaren Elemente (Links, Buttons, Menue-Items) sind mindestens 44x44 CSS-Pixel gross.
- **Warum:** Zu kleine Touch-Targets fuehren zu Fehlklicks. WCAG 2.5.8 (Level AA). Apple/Google empfehlen 44pt/48dp.
- **Test:** Interaktive Elemente per DevTools auf Groesse pruefen. Mindestens 8px Abstand zwischen Targets.

### RES-005 — Bilder skalieren responsive
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Bilder haben `max-width: 100%` und `height: auto` (oder CSS `object-fit`).
- **Warum:** Bilder ohne responsive Styling brechen aus ihrem Container aus und verursachen horizontalen Scroll.
- **Test:** Viewport verkleinern — Bilder muessen sich anpassen, nie ueber den Container ragen.

### RES-006 — Navigation auf Mobile nutzbar
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Navigation ist auf kleinen Bildschirmen zugaenglich (Hamburger-Menue, Drawer, Tab-Bar oder aehnlich).
- **Warum:** Desktop-Navigation mit 8+ horizontal nebeneinander liegenden Links ist auf Mobile nicht bedienbar.
- **Test:** Auf 375px testen — Navigation muss vollstaendig zugaenglich und bedienbar sein.

### RES-007 — Formulare auf Mobile nutzbar
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Formularfelder sind auf Mobile gross genug, Input-Types korrekt (email, tel, url fuer passende Tastatur).
- **Warum:** Falsche Input-Types zeigen die falsche Bildschirmtastatur. Zu kleine Felder frustrieren Nutzer.
- **Test:** Formulare auf echtem Mobilgeraet testen — Tastaturtyp und Feldgroesse pruefen.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### RES-008 — Mobile-First CSS
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Basis-CSS ist fuer Mobile geschrieben, Erweiterungen per `@media (min-width: ...)` fuer groessere Screens.
- **Warum:** Mobile-First stellt sicher, dass die Mobile-Version priorisiert wird und nicht als Nachgedanke entsteht. Google indexiert Mobile-First.
- **Test:** CSS auf Media-Query-Richtung pruefen: `min-width` (Mobile-First) vs. `max-width` (Desktop-First).

### RES-009 — Breakpoints fuer gaengige Geraete
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Mindestens 3 Breakpoints: Mobile (< 768px), Tablet (768-1024px), Desktop (> 1024px).
- **Warum:** Ohne Breakpoints gibt es nur zwei Zustaende (Mobile/Desktop). Tablets erhalten ein suboptimales Layout.
- **Test:** Layout bei 375px, 768px, 1024px und 1440px pruefen.

### RES-010 — Kein Content-Verlust auf Mobile
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Alle Desktop-Inhalte sind auch auf Mobile verfuegbar (nicht per `display:none` versteckt).
- **Warum:** Google indexiert die Mobile-Version. Versteckte Inhalte werden nicht indexiert und Nutzer verlieren Zugang.
- **Test:** Content-Vergleich zwischen Mobile und Desktop.

### RES-011 — Landscape-Orientierung unterstuetzt
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Seite ist auch im Querformat nutzbar (kein erzwungenes Portrait per `orientation: portrait`).
- **Warum:** WCAG 1.3.4 (Level AA) — Orientierung darf nicht eingeschraenkt werden.
- **Test:** Geraet ins Querformat drehen — Layout muss sich anpassen.

### RES-012 — Tabellen responsive dargestellt
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Datentabellen sind auf Mobile nutzbar (horizontaler Scroll-Container, Kartenansicht oder collapsed Darstellung).
- **Warum:** Breite Tabellen sind der haeufigste Verursacher von horizontalem Scroll auf Mobile.
- **Test:** Tabellen auf 375px Viewport pruefen — `overflow-x: auto` auf Container oder responsive Darstellung.

### RES-013 — Flexible Layouts (Flexbox/Grid)
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Layout nutzt CSS Flexbox und/oder Grid statt fester Pixel-Breiten.
- **Warum:** Flexbox/Grid passen sich automatisch an verschiedene Bildschirmgroessen an.
- **Test:** Layout-Container auf `display: flex/grid` pruefen. Keine festen `width`-Werte auf Layout-Containern.

### RES-014 — Fluid Typography
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Schriftgroessen nutzen `clamp()` oder `calc()` fuer stufenlose Skalierung zwischen Breakpoints.
- **Warum:** Feste Font-Sizes springen an Breakpoints — Fluid Typography skaliert fliessend.
- **Test:** CSS auf `clamp()` oder `calc()` in font-size-Deklarationen pruefen.

---

## COULD-Checks (Exzellenz)

### RES-015 — Container Queries
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Komponenten nutzen Container Queries (`@container`) statt Viewport-basierter Media Queries, wo sinnvoll.
- **Warum:** Container Queries machen Komponenten wiederverwendbar und unabhaengig vom Viewport.
- **Test:** CSS auf `@container` Queries pruefen.

### RES-016 — Adaptive Images per <picture>
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Wichtige Bilder verwenden `<picture>` mit verschiedenen Quellen fuer verschiedene Viewports.
- **Warum:** Art Direction — verschiedene Bildausschnitte fuer verschiedene Screens (z.B. Hochformat-Crop auf Mobile).
- **Test:** Hero-Images und wichtige Bilder auf `<picture>` Element pruefen.

### RES-017 — Print-Layout beruecksichtigt
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Print-Media-Query vorhanden fuer druckfreundliche Ausgabe.
- **Warum:** Nutzer drucken Rezepte, Anleitungen, Kontaktdaten — Print-Layout ist ein Zeichen von Qualitaet.
- **Test:** `@media print` Styles pruefen (siehe Modul 16: Druck).

### RES-018 — Hover-Alternativen fuer Touch
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Informationen, die nur per Hover angezeigt werden, sind auf Touch-Geraeten anderweitig zugaenglich.
- **Warum:** Touch-Geraete haben kein Hover. Tooltips und Dropdown-Menues bei Hover brauchen Touch-Alternativen.
- **Test:** `@media (hover: none)` Styles pruefen. Tooltips auf Touch-Geraet testen.

### RES-019 — Dark Mode Support
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Website respektiert `prefers-color-scheme: dark` mit angepasstem Farbschema.
- **Warum:** Ueber 80% der Smartphone-Nutzer verwenden Dark Mode. Es spart Akku bei OLED-Displays.
- **Test:** Browser auf Dark Mode umstellen und Darstellung pruefen.

### RES-020 — Gestenunterstuetzung
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Wichtige Gesten (Swipe, Pinch-to-Zoom) funktionieren korrekt und werden nicht blockiert.
- **Warum:** Native Gesten verbessern die Mobile-Erfahrung erheblich.
- **Test:** Swipe-Navigation, Zoom-Geste und Scroll-Verhalten auf echtem Geraet testen.
