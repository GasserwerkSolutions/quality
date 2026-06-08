# Modul 12: Content-Qualitaet & UX-Writing

> Lesbarkeit, Textstruktur, Microcopy, Call-to-Action, Tonalitaet.
> 20 Checkpoints | Kategorie: Content

---

## MUST-Checks (Release-Blocker)

### CONT-001 — Keine Blindtexte oder Platzhalter
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Kein Lorem Ipsum, "Text hier einfuegen", leere Inhaltsbereiche oder Platzhalter-Bilder auf der Live-Website.
- **Warum:** Blindtexte auf einer oeffentlichen Website wirken extrem unprofessionell und signalisieren, dass die Seite nicht fertig ist. Google kann Seiten mit Blindtext als "Thin Content" abwerten.
- **Test:** Textsuche nach "Lorem", "ipsum", "Platzhalter", "hier einfuegen", "TODO", "TBD" im gesamten HTML.

### CONT-002 — Jede Seite hat einen klaren Zweck
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Jede Seite hat ein klar erkennbares Thema, einen verstaendlichen Titel (H1) und mindestens einen Absatz sinnvollen Inhalt.
- **Warum:** Seiten ohne klaren Zweck verwirren Nutzer und werden von Google als "Thin Content" gewertet. Jede Seite sollte eine Frage beantworten oder ein Beduerfnis erfuellen.
- **Test:** Fuer jede Seite beantworten: "Was soll der Nutzer hier erfahren/tun?" Wenn die Antwort unklar ist → Content ueberarbeiten.

### CONT-003 — Kontaktinformationen sichtbar
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Mindestens eine Kontaktmoeglichkeit (Telefon, E-Mail oder Kontaktformular) ist prominent sichtbar — idealerweise im Header, Footer oder auf einer eigenen Kontaktseite.
- **Warum:** Fehlende Kontaktmoeglichkeiten sind ein Vertrauensbrecher. Fuer lokale Unternehmen (Handwerker, Aerzte) ist die Telefonnummer der wichtigste Conversion-Faktor. Google bewertet Kontaktdaten fuer Local SEO.
- **Test:** Kontaktdaten von der Startseite aus sichtbar? Telefonnummer klickbar (`tel:`-Link)? E-Mail-Adresse als `mailto:`-Link?

### CONT-004 — Mindestens 3 Content-Bloecke pro Seite
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Jede Inhaltsseite hat mindestens 3 inhaltliche Bloecke (z.B. Hero + Leistungen + CTA, oder Einleitung + Details + Kontakt).
- **Warum:** Einzelne Absaetze ohne Struktur bieten keinen Mehrwert. Google bewertet "umfassende" Inhalte besser. Nutzer scannen Seiten blockweise.
- **Test:** Content-Bloecke pro Seite zaehlen.

### CONT-005 — Keine Rechtschreib-/Grammatikfehler
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Texte sind frei von offensichtlichen Rechtschreib- und Grammatikfehlern.
- **Warum:** Fehler wirken unprofessionell und untergraben das Vertrauen. Bei Aerzte- oder Anwalts-Websites ist Fehlerfreiheit besonders wichtig fuer die wahrgenommene Kompetenz.
- **Test:** Texte durch Rechtschreibpruefung laufen lassen (Duden Mentor, LanguageTool). Manuelle Pruefung fuer Branchenbegriffe.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### CONT-006 — Texte scanbar strukturiert
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Texte nutzen Zwischenueberschriften (H2/H3), kurze Absaetze (max. 3-4 Saetze), Aufzaehlungslisten und Hervorhebungen (fett) fuer Kernaussagen.
- **Warum:** 79% der Web-Nutzer scannen, statt zu lesen (NNGroup-Studie). Ohne Strukturelemente wirken Textwaende abschreckend. Scanbare Texte erhoehen die Verweildauer um 30-50%.
- **Test:** Seiten visuell pruefen: Gibt es Textwaende ohne Unterbrechung? Maximal 300-400 Woerter ohne Zwischenueberschrift.

### CONT-007 — Lesbarkeit angemessen (Flesch-Index)
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Fliesstext hat einen Flesch Reading Ease Score von 40-70 (fuer Deutsch: verstaendlich fuer durchschnittliche Leser). Satzlaenge durchschnittlich 12-18 Woerter.
- **Warum:** Zu komplexe Texte schrecken ab. Fachbegriffe ohne Erklaerung schliessen Nutzer aus. Einfache Sprache ist auch fuer Experten angenehmer zu lesen.
- **Test:** Texte durch Lesbarkeits-Tool pruefen (Flesch-Index, Wiener Sachtextformel). Saetze > 25 Woerter markieren.

### CONT-008 — Call-to-Action klar und sichtbar
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Jede Seite hat mindestens einen klar erkennbaren Call-to-Action (CTA). CTAs verwenden handlungsorientierte Verben ("Jetzt anfragen", "Termin vereinbaren", "Kostenlos testen").
- **Warum:** Ohne CTA wissen Nutzer nicht, was sie als naechstes tun sollen. Seiten ohne CTA haben 50-70% geringere Conversion.
- **Test:** Auf jeder Seite pruefen: Gibt es einen sichtbaren CTA-Button? Ist der Button-Text eine Handlungsaufforderung (nicht "Absenden" oder "Weiter")?

### CONT-009 — Konsistente Tonalitaet (Tone of Voice)
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Die Ansprache ist auf allen Seiten konsistent: entweder durchgehend "Du" oder durchgehend "Sie". Der Tonfall passt zur Zielgruppe (professionell fuer B2B, nahbar fuer lokale Dienstleister).
- **Warum:** Inkonsistente Ansprache (mal "Du", mal "Sie") wirkt unprofessionell und verwirrend.
- **Test:** Alle Seiten auf konsistente Anrede und Tonalitaet pruefen.

### CONT-010 — Microcopy bei Interaktionselementen
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Formulare, Buttons und interaktive Elemente haben hilfreiche Microcopy (z.B. "Wir antworten innerhalb von 24 Stunden" unter dem Kontaktformular, "Keine Kreditkarte erforderlich" beim Signup).
- **Warum:** Microcopy reduziert Unsicherheit und erhoet Conversion. Nutzer wollen wissen, was nach dem Klick passiert.
- **Test:** Formular-Umgebungen und CTA-Bereiche auf unterstuetzende Texte pruefen.

### CONT-011 — Meta-Description seitenspezifisch
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Jede Seite hat eine einzigartige, beschreibende Meta-Description (120-160 Zeichen), die den Seiteninhalt zusammenfasst und zum Klick motiviert.
- **Warum:** Google nutzt die Meta-Description als Snippet in Suchergebnissen. Doppelte oder generische Descriptions verschwenden die Chance auf Klicks.
- **Test:** Meta-Descriptions aller Seiten auf Einzigartigkeit und Qualitaet pruefen.

### CONT-012 — Alt-Texte aussagekraeftig (nicht nur technisch)
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Alt-Texte beschreiben den Inhalt UND Kontext des Bildes. Nicht "Mann am Schreibtisch" sondern "Meister Mueller bei der Dachinspektion — Qualitaetspruefung vor Ort".
- **Warum:** Alt-Texte sind Content! Sie helfen bei Barrierefreiheit UND Google Bildersuche. Gute Alt-Texte bringen zusaetzlichen Traffic.
- **Test:** Alt-Texte auf kontextuelle Beschreibung pruefen.

### CONT-013 — Keine "Seite in Bearbeitung" auf Live-Site
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Keine Seite zeigt "Under Construction", "Coming Soon" oder "In Kuerze verfuegbar" als Hauptinhalt.
- **Warum:** Unfertige Seiten verschwenden Klicks und enttaeuschen Nutzer. Besser: Die Seite erst veroeffentlichen, wenn Inhalt vorhanden ist.
- **Test:** Alle Seiten auf "Under Construction"-Muster pruefen.

---

## COULD-Checks (Exzellenz)

### CONT-014 — Storytelling-Elemente
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Die Ueber-uns-Seite oder Startseite nutzt Storytelling (Gruendungsgeschichte, Mission, Werte, Team-Vorstellung) statt reiner Faktenaufzaehlung.
- **Warum:** Storytelling erzeugt emotionale Verbindung und erhoet die Verweildauer um 22% (Stanford-Studie).
- **Test:** Ueber-uns-Seite auf narrative Elemente pruefen.

### CONT-015 — Social Proof / Testimonials
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Die Website zeigt Kundenbewertungen, Referenzen, Fallstudien oder Vertrauenssignale (Zertifikate, Partnerschaften).
- **Warum:** 93% der Kaufentscheidungen werden durch Bewertungen beeinflusst. Social Proof ist der staerkste Conversion-Hebel.
- **Test:** Website auf Testimonials, Bewertungen oder Referenz-Logos pruefen.

### CONT-016 — FAQ-Bereich
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Eine FAQ-Sektion beantwortet die haeufigsten Fragen der Zielgruppe.
- **Warum:** FAQs reduzieren Support-Anfragen, verbessern SEO (FAQ-Schema = Rich Snippets) und zeigen Kompetenz.
- **Test:** FAQ-Bereich vorhanden? Fragen relevant fuer die Zielgruppe?

### CONT-017 — Content-Aktualitaet
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Inhalte sind aktuell — keine veralteten Jahreszahlen, abgelaufene Angebote oder inaktive Links.
- **Warum:** Veralteter Content senkt das Google-Ranking ("Freshness Signal") und wirkt unserioes.
- **Test:** Jahreszahlen, Angebote und Events-Verweise auf Aktualitaet pruefen.

### CONT-018 — Lokaler Content fuer lokale Unternehmen
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Lokale Unternehmen erwaehnen ihren Standort, Einzugsgebiet und lokale Bezuege im Content (z.B. "Ihr Dachdecker in Muenchen-Schwabing").
- **Warum:** Lokale Keywords verbessern das Ranking in Google Maps und im Local Pack erheblich.
- **Test:** Content auf lokale Bezuege (Stadtteil, Bezirk, Region) pruefen.

### CONT-019 — Leere Zustandes (Empty States) gestaltet
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Bereiche ohne Inhalt (leere Suchergebnisse, leerer Warenkorb, keine Blog-Posts) zeigen hilfreiche Texte statt leerer Flaechen.
- **Warum:** Gute Empty States leiten den Nutzer weiter statt ihn im Stich zu lassen.
- **Test:** Leere Zustaende provozieren (leere Suche, Filter ohne Ergebnis) und Darstellung pruefen.

### CONT-020 — Inhaltliche Tiefe und Mehrwert
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Die Website bietet mehr als nur Basisinformationen: Ratgeber, Anleitungen, Checklisten, Branchenwissen oder andere Mehrwert-Inhalte.
- **Warum:** Content-Marketing erhoet die Domain Authority und bringt langfristig organischen Traffic. Google bewertet "hilfreiche Inhalte" hoeher (Helpful Content Update).
- **Test:** Hat die Website Content, der ueber die reine Selbstdarstellung hinausgeht?
