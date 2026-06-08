# Master-Checkliste — Website Quality System v1.0

> 380 Checkpoints ueber 18 Module. Gewichtetes Scoring. Zertifizierung ab 90% + alle MUST bestanden.

---

## Statistik

| Kategorie | MUST | SHOULD | COULD | Gesamt |
|-----------|------|--------|-------|--------|
| 01 Struktur & Semantik | 11 | 11 | 3 | 25 |
| 02 Accessibility | 13 | 14 | 8 | 35 |
| 03 Performance | 11 | 11 | 8 | 30 |
| 04 SEO | 12 | 9 | 4 | 25 |
| 05 Security | 13 | 8 | 9 | 30 |
| 06 Responsive Design | 7 | 7 | 6 | 20 |
| 07 Typografie | 5 | 7 | 6 | 18 |
| 08 Formulare | 7 | 8 | 7 | 22 |
| 09 Medien & Bilder | 5 | 9 | 6 | 20 |
| 10 Navigation | 7 | 6 | 5 | 18 |
| 11 Recht & Compliance | 10 | 8 | 10 | 28 |
| 12 Content-Qualitaet | 5 | 8 | 7 | 20 |
| 13 Internationalisierung | 4 | 6 | 5 | 15 |
| 14 Vertrauen & Branding | 6 | 7 | 5 | 18 |
| 15 Fehlerbehandlung | 4 | 6 | 5 | 15 |
| 16 Druck & Export | 3 | 5 | 4 | 12 |
| 17 Animation & Bewegung | 4 | 6 | 4 | 14 |
| 18 Third-Party | 5 | 6 | 5 | 16 |
| **GESAMT** | **131** | **142** | **107** | **380** |

> Alle Checkpoints sind in den jeweiligen Modul-Dateien detailliert beschrieben.

### Hinweis zu Modul-Ueberlappungen

Einige Checkpoints erscheinen thematisch in mehreren Modulen (z.B. `prefers-reduced-motion` in Accessibility UND Animation). Dies ist **bewusst** — jedes Modul soll eigenstaendig nutzbar sein, ohne Querverweis-Pflicht. Bei der Scoring-Berechnung zaehlt jeder Checkpoint einzeln; eine Doppelpruefung desselben Aspekts kann in verschiedenen Modulen unabhaengig bestanden oder nicht bestanden werden.

**Bekannte Ueberlappungen:**
- Viewport-Meta: STR-004 ↔ RES-001
- Touch-Targets: A11Y-011 ↔ RES-004
- Farbkontrast: A11Y-003 ↔ TYP-005
- Formular-Labels: A11Y-008 ↔ FORM-001
- reduced-motion: A11Y-010 ↔ ANIM-001
- Auto-Play: A11Y-017 ↔ ANIM-002
- Pausierbare Inhalte: A11Y-033 ↔ ANIM-004
- rel=noopener: SEC-006 ↔ 3RD-005
- Google Fonts: RECHT-015 ↔ 3RD-002
- AVVs: RECHT-028 ↔ 3RD-015

---

## 01 — Struktur & Semantik

### MUST
- [ ] STR-001: DOCTYPE `<!DOCTYPE html>` vorhanden
- [ ] STR-002: `<html lang="de">` gesetzt
- [ ] STR-003: `<meta charset="UTF-8">` in ersten 1024 Bytes
- [ ] STR-004: Viewport-Meta-Tag korrekt (kein maximum-scale)
- [ ] STR-005: `<title>` nicht leer, 30-60 Zeichen
- [ ] STR-006: Genau ein H1-Element
- [ ] STR-007: Heading-Hierarchie ohne Spruenge
- [ ] STR-008: Genau ein `<main>` Element
- [ ] STR-009: Semantische Struktur (header/main/footer)
- [ ] STR-010: Keine versteckten Landmark-Elemente
- [ ] STR-011: Valides HTML (W3C Validator)

### SHOULD
- [ ] STR-012: `<nav>` fuer Navigation
- [ ] STR-013: `<article>` fuer eigenstaendige Inhalte
- [ ] STR-014: `<section>` mit Heading oder aria-label
- [ ] STR-015: `<aside>` fuer Nebeninhalte
- [ ] STR-016: `<figure>`/`<figcaption>` fuer Abbildungen
- [ ] STR-017: `<time datetime>` fuer Datumswerte
- [ ] STR-018: `<address>` fuer Kontaktdaten
- [ ] STR-019: Keine div/span als Interaktionselemente
- [ ] STR-020: Listen fuer Aufzaehlungen
- [ ] STR-021: Keine leeren Elemente
- [ ] STR-022: Eindeutige IDs

### COULD
- [ ] STR-023: Schema.org JSON-LD oder Microdata
- [ ] STR-024: Details/Summary fuer Akkordeons
- [ ] STR-025: Korrekte Verwendung von role-Attributen

---

## 02 — Accessibility

### MUST
- [ ] A11Y-001: Skip-Link vorhanden
- [ ] A11Y-002: Alle Bilder haben alt-Attribut
- [ ] A11Y-003: Farbkontrast Text 4.5:1 / Grosser Text 3:1
- [ ] A11Y-004: Farbkontrast UI-Komponenten 3:1
- [ ] A11Y-005: Tastaturnavigation moeglich
- [ ] A11Y-006: Fokus-Indikator sichtbar
- [ ] A11Y-007: Keine Tastaturfalle
- [ ] A11Y-008: Formular-Labels vorhanden
- [ ] A11Y-009: Links visuell unterscheidbar (nicht nur Farbe)
- [ ] A11Y-010: prefers-reduced-motion respektiert
- [ ] A11Y-011: Touch-Targets 44x44px
- [ ] A11Y-012: Farbe nicht als einziges Merkmal
- [ ] A11Y-013: aria-current fuer aktive Navigation

### SHOULD
- [ ] A11Y-014: lang-Attribut fuer anderssprachige Passagen
- [ ] A11Y-015: Fokus-Reihenfolge logisch
- [ ] A11Y-016: Landmarks korrekt benannt
- [ ] A11Y-017: Kein Auto-Play Audio/Video
- [ ] A11Y-018: Beschreibende Formular-Fehlermeldungen
- [ ] A11Y-019: Konsistente Navigation
- [ ] A11Y-020: Link-Text aussagekraeftig
- [ ] A11Y-021: target="_blank" mit Hinweis
- [ ] A11Y-022: Tabellen mit th und scope
- [ ] A11Y-023: Zeilenabstand mindestens 1.5
- [ ] A11Y-024: Textskalierung bis 200%
- [ ] A11Y-025: ARIA Live Regions fuer Status
- [ ] A11Y-026: Modale Dialoge korrekt
- [ ] A11Y-027: CAPTCHA mit zugaenglicher Alternative

### COULD
- [ ] A11Y-028: Kontrast AAA (7:1)
- [ ] A11Y-029: prefers-color-scheme Dark Mode
- [ ] A11Y-030: prefers-contrast Support
- [ ] A11Y-031: Landmarks fuer alle Bereiche
- [ ] A11Y-032: Tastenkuerzel
- [ ] A11Y-033: Animierter Inhalt pausierbar
- [ ] A11Y-034: Focus-Management bei SPAs
- [ ] A11Y-035: Cognitive Accessibility

---

## 03 — Performance & Core Web Vitals

### MUST
- [ ] PERF-001: LCP < 2.5s
- [ ] PERF-002: INP < 200ms
- [ ] PERF-003: CLS < 0.1
- [ ] PERF-004: HTML < 100 KB
- [ ] PERF-005: CSS < 50 KB
- [ ] PERF-006: Bilder Lazy Loading (below fold)
- [ ] PERF-007: font-display: swap
- [ ] PERF-008: Font-Preconnect
- [ ] PERF-009: Kein render-blockierendes JS
- [ ] PERF-010: Max. 2 Font-Requests
- [ ] PERF-011: Critical CSS inline

### SHOULD
- [ ] PERF-012: WebP/AVIF Formate
- [ ] PERF-013: Responsive Images (srcset/sizes)
- [ ] PERF-014: Bilder mit width/height
- [ ] PERF-015: Brotli/Gzip Komprimierung
- [ ] PERF-016: HTTP-Caching korrekt
- [ ] PERF-017: Keine ueberdimensionierten Bilder
- [ ] PERF-018: DNS-Prefetch fuer externe Domains
- [ ] PERF-019: JavaScript < 200 KB
- [ ] PERF-020: Weniger als 20% Unused CSS
- [ ] PERF-021: Preload fuer LCP-Element
- [ ] PERF-022: TTFB < 200ms

### COULD
- [ ] PERF-023: Service Worker Offline-Caching
- [ ] PERF-024: HTTP/2 oder HTTP/3
- [ ] PERF-025: Prefetch fuer naechste Seiten
- [ ] PERF-026: Lighthouse Score >= 90
- [ ] PERF-027: Lazy Loading fuer Iframes
- [ ] PERF-028: Variable Fonts
- [ ] PERF-029: Third-Party Script Audit
- [ ] PERF-030: Performance Budget definiert

---

## 04 — SEO & Auffindbarkeit

### MUST
- [ ] SEO-001: Title einzigartig und beschreibend (30-60 Z.)
- [ ] SEO-002: Meta-Description (120-160 Z.)
- [ ] SEO-003: Canonical URL
- [ ] SEO-004: Robots Meta Tag
- [ ] SEO-005: og:title
- [ ] SEO-006: og:description
- [ ] SEO-007: og:type
- [ ] SEO-008: og:image (1200x630px)
- [ ] SEO-009: og:locale (de_DE)
- [ ] SEO-010: Genau 1 H1 mit Keyword
- [ ] SEO-011: twitter:card
- [ ] SEO-012: JSON-LD Structured Data

### SHOULD
- [ ] SEO-013: sitemap.xml
- [ ] SEO-014: robots.txt mit Sitemap-Verweis
- [ ] SEO-015: Beschreibende interne Ankertexte
- [ ] SEO-016: Sprechende, kurze URLs
- [ ] SEO-017: Breadcrumbs mit Structured Data
- [ ] SEO-018: Mobile-First kompatibel
- [ ] SEO-019: Kein Duplicate Content
- [ ] SEO-020: SEO-optimierte Alt-Texte
- [ ] SEO-021: Keine defekten Links (404)

### COULD
- [ ] SEO-022: FAQ Schema Markup
- [ ] SEO-023: Hreflang Tags
- [ ] SEO-024: PageSpeed Score >= 90
- [ ] SEO-025: Local SEO (LocalBusiness Schema)

---

## 05 — Security

### MUST
- [ ] SEC-001: HTTPS aktiv, HTTP → HTTPS Redirect
- [ ] SEC-002: HSTS Header (max-age >= 1 Jahr)
- [ ] SEC-003: X-Content-Type-Options: nosniff
- [ ] SEC-004: X-Frame-Options / frame-ancestors
- [ ] SEC-005: Referrer-Policy
- [ ] SEC-006: rel="noopener" bei target="_blank"
- [ ] SEC-007: Keine Inline-Event-Handler
- [ ] SEC-008: Keine javascript:-URLs
- [ ] SEC-009: HTML-Escaping fuer User-Input
- [ ] SEC-010: Sichere Cookie-Attribute
- [ ] SEC-011: CSRF-Schutz
- [ ] SEC-012: Rate Limiting
- [ ] SEC-013: Server-seitige Input-Validierung

### SHOULD
- [ ] SEC-014: Content-Security-Policy
- [ ] SEC-015: Permissions-Policy
- [ ] SEC-016: Subresource Integrity (SRI)
- [ ] SEC-017: Bcrypt/Argon2 Passwortspeicherung
- [ ] SEC-018: TLS 1.2+ (kein TLS 1.0/1.1)
- [ ] SEC-019: Keine Stack Traces in Fehlerseiten
- [ ] SEC-020: Keine sensiblen Daten in URLs
- [ ] SEC-021: Sicheres File-Upload

### COULD
- [ ] SEC-022: CORP/COEP/COOP Headers
- [ ] SEC-023: Trusted Types
- [ ] SEC-024: security.txt
- [ ] SEC-025: Dependency Audit (npm audit)
- [ ] SEC-026: DNSSEC aktiv
- [ ] SEC-027: Certificate Transparency Monitoring
- [ ] SEC-028: CSP Report-Only
- [ ] SEC-029: Automatische Dependency-Updates
- [ ] SEC-030: CAA DNS Records

---

## 06 — Responsive Design & Mobile

### MUST
- [ ] RES-001: Viewport Meta korrekt
- [ ] RES-002: Kein horizontaler Scroll auf Mobile
- [ ] RES-003: Text lesbar ohne Zoom (>= 16px)
- [ ] RES-004: Touch-Targets 44x44px
- [ ] RES-005: Bilder skalieren responsive
- [ ] RES-006: Navigation auf Mobile nutzbar
- [ ] RES-007: Formulare auf Mobile nutzbar

### SHOULD
- [ ] RES-008: Mobile-First CSS
- [ ] RES-009: Breakpoints fuer gaengige Geraete
- [ ] RES-010: Kein Content-Verlust auf Mobile
- [ ] RES-011: Landscape-Orientierung unterstuetzt
- [ ] RES-012: Tabellen responsive dargestellt
- [ ] RES-013: Flexible Layouts (Flexbox/Grid)
- [ ] RES-014: Fluid Typography (clamp)

### COULD
- [ ] RES-015: Container Queries
- [ ] RES-016: Adaptive Images per picture
- [ ] RES-017: Print-Layout
- [ ] RES-018: Hover-Alternativen fuer Touch
- [ ] RES-019: Dark Mode Support
- [ ] RES-020: Gestenunterstuetzung

---

## 07 — Typografie & Lesbarkeit

### MUST
- [ ] TYP-001: Body >= 16px
- [ ] TYP-002: line-height 1.5-1.8
- [ ] TYP-003: Lesebreite max. 75ch
- [ ] TYP-004: Visuelle Heading-Hierarchie
- [ ] TYP-005: Kontrast >= 4.5:1

### SHOULD
- [ ] TYP-006: Absatzabstand >= 1.5em
- [ ] TYP-007: Max. 2-3 Schriftfamilien
- [ ] TYP-008: Font-Gewicht fuer Betonung
- [ ] TYP-009: Kein Grossbuchstaben-Fliesstext
- [ ] TYP-010: Linksbuendig fuer Fliesstext
- [ ] TYP-011: letter/word-spacing normal
- [ ] TYP-012: System-Fonts als Fallback

### COULD
- [ ] TYP-013: Responsive Schriftgroessen (clamp)
- [ ] TYP-014: Typografische Feinheiten
- [ ] TYP-015: Optimale Heading-Groessen
- [ ] TYP-016: abbr fuer Abkuerzungen
- [ ] TYP-017: Font-Feature-Settings
- [ ] TYP-018: Text-Rendering

---

## 08 — Formulare & Interaktion

### MUST
- [ ] FORM-001: Jedes Feld hat Label
- [ ] FORM-002: Pflichtfelder gekennzeichnet
- [ ] FORM-003: Beschreibende Fehlermeldungen
- [ ] FORM-004: Fehler nicht nur farblich
- [ ] FORM-005: Korrekte Input-Types
- [ ] FORM-006: Absende-Bestaetigung
- [ ] FORM-007: Server-seitige Validierung

### SHOULD
- [ ] FORM-008: Inline-Validierung
- [ ] FORM-009: Autocomplete-Attribute
- [ ] FORM-010: Fehler-Zusammenfassung
- [ ] FORM-011: Fieldset/Legend fuer Gruppen
- [ ] FORM-012: Max. 5-7 Felder
- [ ] FORM-013: Formatvorgaben kommuniziert
- [ ] FORM-014: Kein Datenverlust bei Fehlern
- [ ] FORM-015: Honeypot statt CAPTCHA

### COULD
- [ ] FORM-016: Progress-Indikator
- [ ] FORM-017: Speichern-und-Spaeter
- [ ] FORM-018: Undo fuer Aktionen
- [ ] FORM-019: Smart Defaults
- [ ] FORM-020: Passwort-Sichtbarkeit-Toggle
- [ ] FORM-021: Touch-freundliche Datumseingabe
- [ ] FORM-022: Formular-Analyse

---

## 09 — Medien & Bilder

### MUST
- [ ] MED-001: Alle img haben alt
- [ ] MED-002: Alt-Text beschreibt Inhalt
- [ ] MED-003: Bilder brechen nicht aus Container
- [ ] MED-004: Lazy Loading below fold
- [ ] MED-005: width/height Attribute

### SHOULD
- [ ] MED-006: WebP/AVIF Formate
- [ ] MED-007: srcset/sizes
- [ ] MED-008: Keine ueberdimensionierten Bilder
- [ ] MED-009: Angemessene Komprimierung
- [ ] MED-010: SVG fuer Icons/Logos
- [ ] MED-011: SVG-Accessibility
- [ ] MED-012: Video mit Untertiteln
- [ ] MED-013: Video Autoplay deaktiviert
- [ ] MED-014: Favicon in mehreren Groessen

### COULD
- [ ] MED-015: Art Direction per picture
- [ ] MED-016: Image CDN
- [ ] MED-017: LQIP Platzhalter
- [ ] MED-018: Video Transkription
- [ ] MED-019: Preload fuer LCP-Bild
- [ ] MED-020: Einheitlicher Bild-Stil

---

## 10 — Navigation

### MUST
- [ ] NAV-001: Konsistente Hauptnavigation
- [ ] NAV-002: nav-Element mit aria-label
- [ ] NAV-003: Tastatur-vollstaendig bedienbar
- [ ] NAV-004: Max. 5-8 Hauptmenue-Punkte
- [ ] NAV-005: Mobile Navigation zugaenglich
- [ ] NAV-006: Aktiver Punkt markiert + aria-current
- [ ] NAV-007: Footer mit Impressum + Datenschutz

### SHOULD
- [ ] NAV-008: Breadcrumb-Navigation
- [ ] NAV-009: Breadcrumbs als Structured Data
- [ ] NAV-010: Beschreibende Link-Texte
- [ ] NAV-011: Keine verwaisten Seiten
- [ ] NAV-012: Skip-Link zur Navigation
- [ ] NAV-013: Suchfunktion bei > 20 Seiten

### COULD
- [ ] NAV-014: Mega-Menue bei > 30 Seiten
- [ ] NAV-015: Klicktiefe max. 3 Ebenen
- [ ] NAV-016: Zurueck-nach-oben-Button
- [ ] NAV-017: Sticky Navigation
- [ ] NAV-018: HTML-Sitemap-Seite

---

## 11 — Recht & Compliance (DE/EU)

### MUST
- [ ] RECHT-001: Impressum vorhanden (§5 DDG)
- [ ] RECHT-002: Impressum: Alle Pflichtangaben
- [ ] RECHT-003: Datenschutzerklaerung vorhanden
- [ ] RECHT-004: Datenschutz: Alle Pflichtinhalte (Art. 13)
- [ ] RECHT-005: Cookie-Consent vor Tracking (TDDDG §25)
- [ ] RECHT-006: Ablehnen-Button gleichwertig
- [ ] RECHT-007: Granulare Cookie-Auswahl
- [ ] RECHT-008: Impressum + Datenschutz auf eigenen Seiten
- [ ] RECHT-009: HTTPS fuer Formulare
- [ ] RECHT-010: Double Opt-In fuer Newsletter

### SHOULD
- [ ] RECHT-011: Barrierefreiheitserklaerung (BFSG)
- [ ] RECHT-012: WCAG 2.1 AA Konformitaet
- [ ] RECHT-013: Cookie-Widerruf jederzeit moeglich
- [ ] RECHT-014: Bildnachweise / Urheberrecht
- [ ] RECHT-015: Google Fonts lokal oder mit Consent
- [ ] RECHT-016: Datenschutzhinweis bei Formularen
- [ ] RECHT-017: Copyright-Hinweis im Footer
- [ ] RECHT-018: AGB bei E-Commerce

### COULD
- [ ] RECHT-019: Cookie-Consent technisch einwandfrei
- [ ] RECHT-020: Consent-Dokumentation
- [ ] RECHT-021: Preisangabenverordnung
- [ ] RECHT-022: Button-Loesung E-Commerce
- [ ] RECHT-023: Social-Media-Plugins 2-Klick
- [ ] RECHT-024: Jugendschutz (JMStV)
- [ ] RECHT-025: OS-Plattform-Link
- [ ] RECHT-026: Impressum in Social Media
- [ ] RECHT-027: Datenschutzerklaerung aktuell
- [ ] RECHT-028: AVVs vorhanden

---

## 12 — Content-Qualitaet

### MUST
- [ ] CONT-001: Keine Blindtexte/Platzhalter
- [ ] CONT-002: Jede Seite hat klaren Zweck
- [ ] CONT-003: Kontaktinformationen sichtbar
- [ ] CONT-004: Mindestens 3 Content-Bloecke
- [ ] CONT-005: Keine Rechtschreibfehler

### SHOULD
- [ ] CONT-006: Texte scanbar strukturiert
- [ ] CONT-007: Lesbarkeit angemessen (Flesch)
- [ ] CONT-008: Klarer Call-to-Action
- [ ] CONT-009: Konsistente Tonalitaet
- [ ] CONT-010: Microcopy bei Interaktionen
- [ ] CONT-011: Seitenspezifische Meta-Description
- [ ] CONT-012: Aussagekraeftige Alt-Texte
- [ ] CONT-013: Keine "Under Construction"-Seiten

### COULD
- [ ] CONT-014: Storytelling-Elemente
- [ ] CONT-015: Social Proof / Testimonials
- [ ] CONT-016: FAQ-Bereich
- [ ] CONT-017: Content-Aktualitaet
- [ ] CONT-018: Lokaler Content
- [ ] CONT-019: Empty States gestaltet
- [ ] CONT-020: Inhaltliche Tiefe

---

## 13 — Internationalisierung

### MUST
- [ ] I18N-001: html lang="de"
- [ ] I18N-002: UTF-8 Charset
- [ ] I18N-003: og:locale de_DE
- [ ] I18N-004: Sonderzeichen korrekt

### SHOULD
- [ ] I18N-005: Deutsches Datumsformat
- [ ] I18N-006: Deutsche Zahlenformate
- [ ] I18N-007: Hreflang bei Mehrsprachigkeit
- [ ] I18N-008: lang-Attribut fuer Fremdpassagen
- [ ] I18N-009: Telefonnummern E.164 + tel:-Link
- [ ] I18N-010: Waehrungsangaben

### COULD
- [ ] I18N-011: Sprachumschalter (Text, keine Flaggen)
- [ ] I18N-012: RTL-Grundunterstuetzung
- [ ] I18N-013: Adressformat laenderspezifisch
- [ ] I18N-014: Zeitzone beruecksichtigt
- [ ] I18N-015: Schema.org lokalisiert

---

## 14 — Vertrauen & Branding

### MUST
- [ ] TRUST-001: Favicon vorhanden
- [ ] TRUST-002: Apple Touch Icon
- [ ] TRUST-003: Firmenname im Title
- [ ] TRUST-004: Professionelle E-Mail (@eigene-domain)
- [ ] TRUST-005: Kein defekter visueller Eindruck
- [ ] TRUST-006: Aktuelles Copyright-Jahr

### SHOULD
- [ ] TRUST-007: Physische Adresse sichtbar
- [ ] TRUST-008: HTTPS / Schloss-Symbol
- [ ] TRUST-009: Konsistentes Farbschema
- [ ] TRUST-010: Logo → Startseite verlinkt
- [ ] TRUST-011: Oeffnungszeiten sichtbar
- [ ] TRUST-012: Team-/Inhabervorstellung
- [ ] TRUST-013: Einheitliche Bildsprache

### COULD
- [ ] TRUST-014: Zertifikate/Guetesiegel
- [ ] TRUST-015: Google My Business verlinkt
- [ ] TRUST-016: Social-Media-Profile verlinkt
- [ ] TRUST-017: manifest.json / PWA-Basics
- [ ] TRUST-018: Konsistente Markenstimme

---

## 15 — Fehlerbehandlung

### MUST
- [ ] ERR-001: Custom 404-Seite
- [ ] ERR-002: Keine leeren Links/Buttons
- [ ] ERR-003: Korrekte HTTP-Statuscodes
- [ ] ERR-004: Keine sichtbaren Stack Traces

### SHOULD
- [ ] ERR-005: Freundliche Fehlermeldungen
- [ ] ERR-006: 301-Redirects fuer alte URLs
- [ ] ERR-007: Gestaltete Formular-Fehlerzustaende
- [ ] ERR-008: Graceful Degradation ohne JS
- [ ] ERR-009: Ladeindikator bei > 300ms
- [ ] ERR-010: Keine Mixed-Content-Warnungen

### COULD
- [ ] ERR-011: Offline-Fallback-Seite
- [ ] ERR-012: Error-Tracking (Sentry etc.)
- [ ] ERR-013: Retry bei Netzwerkfehlern
- [ ] ERR-014: 404-Seite SEO-optimiert
- [ ] ERR-015: Uptime-Monitoring

---

## 16 — Druck & Export

### MUST
- [ ] PRINT-001: Print-Stylesheet vorhanden
- [ ] PRINT-002: Hauptinhalt druckbar
- [ ] PRINT-003: Lesbare Schrift im Druck (12pt, schwarz)

### SHOULD
- [ ] PRINT-004: URLs nach Links anzeigen
- [ ] PRINT-005: Sinnvolle Seitenumbrueche
- [ ] PRINT-006: Hintergrundfarben entfernt
- [ ] PRINT-007: Bilder in angemessener Groesse
- [ ] PRINT-008: Interaktive Elemente ausgeblendet

### COULD
- [ ] PRINT-009: Kopf-/Fusszeile im Druck
- [ ] PRINT-010: QR-Code fuer URL
- [ ] PRINT-011: A4-optimiertes Layout
- [ ] PRINT-012: PDF-Export-Funktion

---

## 17 — Animation & Bewegung

### MUST
- [ ] ANIM-001: prefers-reduced-motion respektiert
- [ ] ANIM-002: Kein Auto-Play mit Ton
- [ ] ANIM-003: Keine Blink-Frequenz > 3/Sek
- [ ] ANIM-004: Bewegte Inhalte pausierbar

### SHOULD
- [ ] ANIM-005: Animationen haben Zweck
- [ ] ANIM-006: Dauer 200-500ms
- [ ] ANIM-007: GPU-optimiert (transform/opacity)
- [ ] ANIM-008: Parallax mit Reduced-Motion-Fallback
- [ ] ANIM-009: Smooth Scrolling respektiert System
- [ ] ANIM-010: Loading-Animationen minimalistisch

### COULD
- [ ] ANIM-011: Scroll-Animationen maessig
- [ ] ANIM-012: Konsistentes Easing
- [ ] ANIM-013: Stagger-Animationen
- [ ] ANIM-014: Accessibility-Test fuer Animationen

---

## 18 — Third-Party & Integration

### MUST
- [ ] 3RD-001: Consent vor Third-Party-Tracking
- [ ] 3RD-002: Google Fonts lokal oder mit Consent
- [ ] 3RD-003: Externe Scripts async/defer
- [ ] 3RD-004: Alle Dienste in Datenschutzerklaerung
- [ ] 3RD-005: rel="noopener" bei externen Links

### SHOULD
- [ ] 3RD-006: SRI fuer CDN-Scripts
- [ ] 3RD-007: Third-Party Performance-Budget
- [ ] 3RD-008: Google Maps mit Consent/Platzhalter
- [ ] 3RD-009: YouTube datenschutzkonform
- [ ] 3RD-010: Social-Media 2-Klick-Loesung
- [ ] 3RD-011: Ausfallsicherheit bei Third-Party-Ausfall

### COULD
- [ ] 3RD-012: Third-Party Inventar dokumentiert
- [ ] 3RD-013: Tag Manager korrekt konfiguriert
- [ ] 3RD-014: Facades fuer Heavy Embeds
- [ ] 3RD-015: AVVs vorhanden
- [ ] 3RD-016: Quartalsweiser Third-Party Audit
