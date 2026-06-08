# Modul 02: Accessibility (Barrierefreiheit)

> WCAG 2.2 AA komplett, Tastaturnavigation, Screen Reader, ARIA, Farbkontraste.
> 35 Checkpoints | Kategorie: Accessibility

---

## MUST-Checks (Release-Blocker)

### A11Y-001 — Skip-Link vorhanden
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Ein "Zum Inhalt springen"-Link ist als erstes fokussierbares Element vorhanden und springt zu `<main>` oder `#main-content`.
- **Warum:** Tastaturnutzer muessen die Navigation nicht bei jedem Seitenaufruf komplett durchtabben. WCAG 2.4.1 (Level A).
- **Test:** Tab-Taste druecken — erster Fokus muss auf Skip-Link liegen. Link muss zum Hauptinhalt springen.
- **Fehler vermeiden:** Skip-Link darf visuell versteckt sein (`.sr-only`), muss aber bei Fokus sichtbar werden (`:focus`).

### A11Y-002 — Alle Bilder haben alt-Attribut
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Jedes `<img>` Element hat ein `alt`-Attribut. Dekorative Bilder: `alt=""`. Informative Bilder: beschreibender Text.
- **Warum:** Screen Reader lesen den Dateinamen vor, wenn kein alt-Text vorhanden ist. WCAG 1.1.1 (Level A).
- **Test:** Alle `<img>` Tags auf `alt`-Attribut pruefen. `alt` darf fehlen, wenn `role="presentation"` gesetzt ist.
- **Fehler vermeiden:** Nicht `alt="Bild"` oder `alt="image.jpg"` verwenden. Alt-Text soll den INHALT beschreiben.

### A11Y-003 — Ausreichender Farbkontrast (Text)
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Normaler Text hat ein Kontrastverhaeltnis von mindestens **4.5:1** zum Hintergrund. Grosser Text (>= 18pt oder >= 14pt fett) mindestens **3:1**.
- **Warum:** Unzureichender Kontrast macht Text fuer Menschen mit Sehbeeintraechtigungen und bei Sonnenlicht unlesbar. WCAG 1.4.3 (Level AA).
- **Test:** Alle Text-Farbe/Hintergrund-Kombinationen mit Kontrast-Rechner pruefen. Tools: axe, Lighthouse, Colour Contrast Analyser.
- **Fehler vermeiden:** Grau auf Weiss (#999 auf #fff = 2.85:1) ist ein haeufiger Fehler. Placeholder-Text muss ebenfalls Kontrast einhalten.

### A11Y-004 — Farbkontrast UI-Komponenten
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** UI-Komponenten (Buttons, Formularfelder, Icons) und grafische Objekte haben mindestens **3:1** Kontrast zum Hintergrund.
- **Warum:** WCAG 1.4.11 (Level AA). Buttons und Eingabefelder muessen visuell erkennbar sein.
- **Test:** Button-Rahmen, Formularfeld-Raender, Icon-Farben gegen Hintergrund pruefen.

### A11Y-005 — Tastaturnavigation moeglich
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Alle interaktiven Elemente sind per Tab-Taste erreichbar und per Enter/Space bedienbar.
- **Warum:** Nutzer mit motorischen Einschraenkungen verwenden ausschliesslich die Tastatur. WCAG 2.1.1 (Level A).
- **Test:** Seite komplett per Tastatur bedienen: Tab durch alle Elemente, Enter fuer Links, Space fuer Buttons, Escape zum Schliessen.
- **Fehler vermeiden:** Nie `tabindex` > 0 verwenden — das zerstoert die natuerliche Tab-Reihenfolge.

### A11Y-006 — Fokus-Indikator sichtbar
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Fokussierte Elemente haben einen gut sichtbaren Fokus-Indikator (Outline, Box-Shadow oder aehnlich).
- **Warum:** Ohne sichtbaren Fokus wissen Tastaturnutzer nicht, wo sie sich befinden. WCAG 2.4.7 (Level AA), verschaerft in WCAG 2.4.11/12 (2.2).
- **Test:** Tab durch alle Elemente und pruefen, ob der Fokus jederzeit sichtbar ist. `:focus-visible` bevorzugen.
- **Fehler vermeiden:** Nie `outline: none` ohne Ersatz setzen. Der Browser-Default-Fokus ist besser als gar keiner.

### A11Y-007 — Keine Tastaturfalle
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Nutzer koennen per Tastatur jedes Element erreichen UND wieder verlassen (keine Endlosschleifen).
- **Warum:** WCAG 2.1.2 (Level A). Modale Dialoge muessen per Escape schliessbar sein. Kein Element darf den Fokus "einfangen".
- **Test:** Tab durch die gesamte Seite — am Ende muss der Fokus zurueck zum Anfang gelangen.

### A11Y-008 — Formular-Labels vorhanden
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Jedes Formularelement (`<input>`, `<select>`, `<textarea>`) hat ein zugeordnetes `<label>` (per `for/id`) oder ein `aria-label`/`aria-labelledby`.
- **Warum:** Ohne Label wissen Screen Reader nicht, was in ein Feld eingegeben werden soll. WCAG 1.3.1 (Level A).
- **Test:** Alle Formularelemente auf zugeordnetes Label pruefen. Klick auf Label muss das Feld fokussieren.
- **Fehler vermeiden:** `placeholder` ist KEIN Label-Ersatz — er verschwindet bei Eingabe.

### A11Y-009 — Links sind unterscheidbar
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Links im Fliesstext sind visuell von normalem Text unterscheidbar — nicht nur durch Farbe (z.B. Unterstreichung).
- **Warum:** Farbenblinde Nutzer koennen Farbe allein nicht als Unterscheidungsmerkmal erkennen. WCAG 1.4.1 (Level A).
- **Test:** Links im Fliesstext pruefen: Haben sie Unterstreichung ODER einen nicht-farbbasierten Indikator?
- **Fehler vermeiden:** In Navigation/Footer/Buttons ist Unterstreichung nicht noetig — dort ist die Funktion durch Position/Kontext klar.

### A11Y-010 — prefers-reduced-motion respektieren
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** `@media (prefers-reduced-motion: reduce)` ist implementiert und deaktiviert/reduziert Animationen.
- **Warum:** Menschen mit vestibulaearen Stoerungen koennen durch Animationen Schwindel und Uebelkeit erleben. WCAG 2.3.3 (Level AAA, aber Best Practice fuer AA).
- **Test:** Browser-Einstellung "Bewegung reduzieren" aktivieren und pruefen, ob Animationen gestoppt/reduziert werden.

### A11Y-011 — Touch-Targets mindestens 44x44px
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Alle klickbaren/tippbaren Elemente haben eine Mindestgroesse von 44x44 CSS-Pixel.
- **Warum:** Zu kleine Touch-Targets fuehren zu Fehlklicks auf Mobilgeraeten. WCAG 2.5.8 (Level AA in WCAG 2.2). Apple empfiehlt 44pt, Google 48dp.
- **Test:** Interaktive Elemente auf Groesse pruefen. Chrome DevTools > Elements > Computed > Box Model.
- **Fehler vermeiden:** Auch der Abstand zwischen Touch-Targets zaehlt — mindestens 8px Abstand.

### A11Y-012 — Farbe nicht als einziges Unterscheidungsmerkmal
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Informationen werden nicht ausschliesslich durch Farbe vermittelt (z.B. "rote Felder sind Pflicht").
- **Warum:** 8% der Maenner sind farbenblind. WCAG 1.4.1 (Level A).
- **Test:** Seite in Graustufen betrachten — sind alle Informationen noch verstaendlich?

### A11Y-013 — Aria-current fuer aktive Navigation
- **Prioritaet:** MUST | **Schwere:** Mittel
- **Pruefung:** Der aktive Navigationspunkt hat `aria-current="page"`.
- **Warum:** Screen Reader koennen so den aktuellen Seitenstandort ansagen. WCAG 2.4.8 ergaenzend.
- **Test:** Aktiven Menue-Eintrag auf `aria-current` Attribut pruefen.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### A11Y-014 — Sprache fuer anderssprachige Passagen
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Textabschnitte in einer anderen Sprache haben ein `lang`-Attribut (z.B. `<span lang="en">Contact us</span>`).
- **Warum:** Screen Reader wechseln die Aussprache bei korrekt markierter Sprache. WCAG 3.1.2 (Level AA).
- **Test:** Fremdsprachige Textpassagen auf `lang`-Attribut pruefen.

### A11Y-015 — Fokus-Reihenfolge logisch
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Die Tab-Reihenfolge folgt der visuellen Leserichtung (oben links → unten rechts).
- **Warum:** Wenn der Fokus visuell "springt", verlieren Tastaturnutzer die Orientierung. WCAG 2.4.3 (Level A).
- **Test:** Tab durch die Seite und pruefen, ob der Fokus der visuellen Reihenfolge folgt.

### A11Y-016 — Landmarks korrekt benannt
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Bei mehreren gleichartigen Landmarks (z.B. mehrere `<nav>`) ist jedes per `aria-label` benannt.
- **Warum:** Screen Reader listen Landmarks auf — ohne Namen sind sie nicht unterscheidbar.
- **Test:** Alle `<nav>`, `<aside>`, `<section>` Elemente auf Labels pruefen, wenn mehrfach vorhanden.

### A11Y-017 — Kein Auto-Play von Audio/Video
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Audio- und Video-Elemente starten nicht automatisch. Falls doch, Dauer < 3 Sekunden oder Stopp-Mechanismus vorhanden.
- **Warum:** Automatisch abspielende Medien stoeren Screen Reader und koennen Nutzer erschrecken. WCAG 1.4.2 (Level A).
- **Test:** Seite laden und auf automatische Medienwiedergabe pruefen.

### A11Y-018 — Erroridentification bei Formularen
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Fehlermeldungen bei Formularen identifizieren das fehlerhafte Feld und beschreiben den Fehler in Text (nicht nur Farbe).
- **Warum:** WCAG 3.3.1 (Level A). "Bitte fuellen Sie das Feld korrekt aus" ist nicht hilfreich.
- **Test:** Formular mit Fehlern absenden und Fehlermeldungen pruefen.

### A11Y-019 — Konsistente Navigation
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Die Navigation ist auf allen Seiten an derselben Stelle und in derselben Reihenfolge.
- **Warum:** WCAG 3.2.3 (Level AA). Wechselnde Navigationspositionen verwirren alle Nutzer.
- **Test:** Mehrere Seiten vergleichen — Navigation muss identisch positioniert sein.

### A11Y-020 — Link-Text aussagekraeftig
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Linktexte beschreiben das Linkziel. Kein "hier klicken", "mehr", "weiterlesen" ohne Kontext.
- **Warum:** Screen Reader listen alle Links auf einer Seite auf. "Hier klicken" ist dann kontextlos. WCAG 2.4.4 (Level A).
- **Test:** Alle Links isoliert lesen — ergibt der Linktext allein Sinn?
- **Fehler vermeiden:** Wenn "Weiterlesen" noetig, dann mit `aria-label="Weiterlesen: [Artikeltitel]"` ergaenzen.

### A11Y-021 — target="_blank" mit Hinweis
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Links, die in neuem Tab oeffnen, haben einen visuellen und/oder textuellen Hinweis (Icon + aria-label oder Zusatztext).
- **Warum:** Unerwartete neue Tabs verwirren besonders Screen-Reader-Nutzer und aeltere Menschen. WCAG 3.2.5.
- **Test:** Links mit `target="_blank"` auf Hinweis pruefen.

### A11Y-022 — Tabellen mit Headern
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Datentabellen verwenden `<th>` fuer Header-Zellen mit `scope="col"` oder `scope="row"`.
- **Warum:** Screen Reader navigieren Tabellen zellweise und lesen den zugehoerigen Header vor. WCAG 1.3.1.
- **Test:** Tabellen auf korrekte `<th>` und `scope`-Attribute pruefen.

### A11Y-023 — Ausreichender Zeilenabstand
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Fliesstext hat mindestens `line-height: 1.5` (150% der Schriftgroesse).
- **Warum:** Enger Zeilenabstand erschwert das Lesen fuer Menschen mit Legasthenie. WCAG 1.4.12 (Level AA).
- **Test:** Body-Text `line-height` in DevTools pruefen.

### A11Y-024 — Textskalierung bis 200%
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Bei 200% Browser-Zoom ist aller Inhalt noch lesbar und nutzbar (kein Abschneiden, kein Ueberlappen).
- **Warum:** Sehbehinderte Nutzer vergroessern haeufig Text. WCAG 1.4.4 (Level AA).
- **Test:** Browser-Zoom auf 200% setzen und gesamte Seite pruefen.

### A11Y-025 — Status-Aenderungen per ARIA Live Region
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Dynamische Inhaltsaenderungen (Erfolgs-/Fehlermeldungen, Ladebalken) nutzen `aria-live="polite"` oder `role="alert"`.
- **Warum:** Screen Reader bemerken DOM-Aenderungen nicht automatisch. WCAG 4.1.3 (Level AA).
- **Test:** Aktionen ausloesen, die Status-Meldungen erzeugen, und mit Screen Reader pruefen.

### A11Y-026 — Modale Dialoge korrekt implementiert
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Modale nutzen `<dialog>` oder `role="dialog"` mit `aria-modal="true"`. Fokus wird in den Dialog gesetzt und per Escape geschlossen.
- **Warum:** Ohne Fokus-Trapping koennen Tastaturnutzer hinter dem Modal navigieren. WCAG 2.4.3.
- **Test:** Modal oeffnen, Tab-Verhalten und Escape-Taste pruefen.

### A11Y-027 — Keine CAPTCHA ohne Alternative
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Wenn CAPTCHA eingesetzt wird, gibt es eine zugaengliche Alternative (Audio-CAPTCHA, Logik-Frage).
- **Warum:** Visuelle CAPTCHAs sind fuer blinde Nutzer nicht loesbar. WCAG 1.1.1.
- **Test:** CAPTCHA-Elemente auf zugaengliche Alternativen pruefen.

---

## COULD-Checks (Exzellenz)

### A11Y-028 — Erhoehter Kontrast AAA (7:1)
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Normaler Text erreicht ein Kontrastverhaeltnis von **7:1** (WCAG 1.4.6 Level AAA).
- **Warum:** Maximale Lesbarkeit fuer alle Nutzer, besonders bei suboptimalen Bildschirmen oder Lichtverhältnissen.
- **Test:** Kontrast-Checker mit AAA-Schwellenwert verwenden.

### A11Y-029 — prefers-color-scheme Support
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Website respektiert `prefers-color-scheme: dark` und bietet einen Dark Mode.
- **Warum:** Viele Nutzer bevorzugen Dark Mode aus Komfort- oder gesundheitlichen Gruenden.
- **Test:** Browser Dark-Mode aktivieren und pruefen.

### A11Y-030 — prefers-contrast Support
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Website respektiert `prefers-contrast: more` mit erhoehten Kontrasten.
- **Warum:** Windows-Nutzer mit hohem Kontrast erhalten eine optimierte Darstellung.
- **Test:** Betriebssystem-Einstellung fuer hohen Kontrast aktivieren.

### A11Y-031 — Landmarks fuer alle Seitenbereiche
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Jeder sichtbare Seitenbereich ist einem Landmark zugeordnet (keine "heimatlosen" Inhalte).
- **Warum:** Komplette Landmark-Abdeckung erleichtert die Screen-Reader-Navigation erheblich.
- **Test:** Accessibility Tree pruefen — alle Inhalte sollten einem Landmark zugeordnet sein.

### A11Y-032 — Tastenkuerzel fuer haeufige Aktionen
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Haeufig genutzte Funktionen (Suche, Navigation, Kontakt) sind per Tastenkuerzel erreichbar.
- **Warum:** Power-User und Menschen mit eingeschraenkter Mobilität profitieren von schnelleren Wegen.
- **Test:** Accesskey-Attribute oder custom Keyboard Shortcuts pruefen.

### A11Y-033 — Animierter Inhalt pausierbar
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Karussells, Slider und Auto-Scroll-Elemente haben Pause/Stop-Buttons.
- **Warum:** WCAG 2.2.2 (Level A). Sich bewegender Inhalt kann ablenken und fuer manche Nutzer unzugaenglich sein.
- **Test:** Automatisch wechselnde Inhalte auf Stop-Mechanismus pruefen.

### A11Y-034 — Gebuendelter Focus-Management bei SPAs
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Bei Seitenwechseln in Single-Page-Apps wird der Fokus auf den neuen Inhalt gesetzt (z.B. H1 der neuen "Seite").
- **Warum:** Screen Reader bemerken clientseitige Seitenwechsel nicht automatisch.
- **Test:** Navigation in SPA ausfuehren und Fokus-Position nach Seitenwechsel pruefen.

### A11Y-035 — Cognitive Accessibility
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Konsistente Benennung, vorhersehbares Verhalten, klare Sprache, keine uebermässige kognitive Last.
- **Warum:** WCAG 2.2 fuehrt neue Kriterien fuer kognitive Zugaenglichkeit ein (3.3.7, 3.3.8). Einfache, konsistente Interfaces helfen ALLEN Nutzern.
- **Test:** Seite von einer nicht-technischen Person testen lassen. Versteht sie alle Aktionen auf Anhieb?
