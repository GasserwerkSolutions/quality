# SCHWIZER Web Development Checklist v1.3 (Playbook)

> Vollständige Referenz-Checkliste für Schweizer KMU-Websites.
>
> **Update v1.3 (01.01.2026):** FID → **INP**, ergänzte Bereiche **Observability/QA-Automation**, **Security & Privacy Praxis-Details**, **Motion-System DoD**, **Brand-Asset Delivery**.

---

## 🔴 Fehlerprotokoll (Lernhistorie)

| # | Fehler | Kategorie | Vermeidung |
|---|--------|-----------|------------|
| 1 | JSON-LD vergessen beim Merge | SEO | Vor Merge: Schema-Check + Rich Results |
| 2 | Open Graph unvollständig | SEO | OG/Twitter Liste mechanisch prüfen |
| 3 | Touch Targets nur auf Buttons | A11y | **Alle** Links & Icons prüfen |
| 4 | Section ohne ID | Semantik | Anchor-Navigation testen |
| 5 | Kombinierte Klassen (z. B. `.small.muted`) nicht geprüft | A11y | Kombis explizit testen |
| 6 | Favicon/Apple Touch Icon vergessen | Basics | Brand-Asset Delivery als Gate |
| 7 | Canonical vergessen | SEO | SEO-Basics pro Template |
| 8 | `aria-current` fehlt | A11y | Nav-State Test im A11y-Smoke |
| 9 | `lang="de"` statt `de-CH` | i18n | Zielmarkt-Default definieren |
| 10 | Hover nur Farbe | WCAG | Underline/Style-Change erzwingen |
| 11 | Jahr hardcoded | Wartung | Dynamische Jahreszahl |

**Meta-Lerneffekt:** Auch „offensichtliche“ Basics werden vergessen. Diese Liste ist dafür da, dass man sie **mechanisch** abarbeitet.

---

## 1) FOUNDATION (Muss vor allem anderen stehen)

### 1.1 HTML-Grundstruktur
- [ ] `<!DOCTYPE html>` vorhanden
- [ ] `<html lang="de-CH">` (oder passend: `de-DE`, `de-AT`, `fr-CH`, `it-CH`)
- [ ] `<meta charset="utf-8">` als erstes im `<head>`
- [ ] `<meta name="viewport" content="width=device-width, initial-scale=1">`
- [ ] Pro Seite: `<title>` aussagekräftig (50–60 Zeichen)
- [ ] Pro Seite: `<meta name="description">` (150–160 Zeichen)
- [ ] Pro Seite: `<link rel="canonical" href="...">`

### 1.2 Semantische Struktur
- [ ] Genau ein `<main>` Element
- [ ] `<header role="banner">`, `<nav aria-label="Hauptnavigation">`, `<footer role="contentinfo">`
- [ ] `<section>` mit `id` für Anchor-Navigation (wenn Anchor-Links existieren)
- [ ] Heading-Hierarchie: h1 → h2 → h3 (keine Sprünge)
- [ ] `<article>` für eigenständige Inhaltsblöcke (Blog/News/Case Studies)

### 1.3 Design Tokens & Layout-System
- [ ] Farb-, Typo-, Spacing-, Radius-Token definiert (CSS Custom Properties)
- [ ] 4px Grid konsequent (Spacing-Werte sind Vielfache von 4px)
- [ ] Fokus-Style als Token: mind. 3px Outline + ausreichender Kontrast
- [ ] Komponenten nutzen Tokens statt Inline-Werte

---

## 2) ACCESSIBILITY (Nicht verhandelbar)

### 2.1 Keyboard & Focus
- [ ] Skip-Link vorhanden und sichtbar bei Focus
- [ ] `:focus-visible` Styles definiert (mind. 3px Outline)
- [ ] Tab-Reihenfolge logisch (kein `tabindex` > 0)
- [ ] ESC schliesst Modals/Dropdowns
- [ ] Modal: Focus Trap + Focus Restore

### 2.2 Touch Targets (Mobile-First)
- [ ] **Alle** Buttons: min. 44px (Primary CTAs ideal 48px)
- [ ] **Alle** Navigation-Links: min. 44px
- [ ] **Alle** Icon-Buttons: min. 44px + `aria-label`
- [ ] **Alle** Form-Inputs: min. 44px
- [ ] Abstände zwischen Targets: min. 8px

### 2.3 Farbkontrast (WCAG 2.1)
- [ ] Body Text: 4.5:1 (AA) erfüllt
- [ ] Large Text: 3:1 (AA) erfüllt
- [ ] UI Components (Buttons/Inputs/Icons): 3:1 erfüllt
- [ ] **Kombinierte Klassen** geprüft (z. B. `.small.muted`)
- [ ] Links nicht nur durch Farbe unterscheidbar (Underline/Style-Change)

### 2.4 ARIA (nur wenn nötig)
- [ ] `aria-label` für Icon-Buttons
- [ ] `aria-expanded` + `aria-controls` für Toggles
- [ ] `aria-current="page"` auf aktivem Nav-Link
- [ ] Dekoratives: `aria-hidden="true"` / leeres `alt=""`

### 2.5 Reduced Motion
- [ ] `prefers-reduced-motion` implementiert (Bewegung reduziert, Opacity ok)

---

## 3) PERFORMANCE (Core Web Vitals + Budgets)

### 3.1 LCP < 2.5s (Profil)
- [ ] Hero/Hauptinhalt ist im initialen HTML (kein JS-only Rendering)
- [ ] Kritische Assets priorisiert (preload/preconnect; `fetchpriority` für Hero)
- [ ] Kein render-blocking JS im `<head>` (defer/async sinnvoll)
- [ ] Critical CSS: inline oder minimiert; render-blocking CSS reduziert

### 3.2 INP < 200ms (Profil)  ✅ (ersetzt FID)
- [ ] Event-Handler < 50ms (idealerweise < 16ms)
- [ ] Long Tasks aufbrechen (z. B. `requestIdleCallback`, Scheduling, Chunking)
- [ ] Debounce/Throttle für Scroll/Resize/Input Events
- [ ] Rechenintensives in Web Worker (falls relevant)
- [ ] Third-Party erst nach Interaktion/Consent laden

### 3.3 CLS < 0.1 (Profil)
- [ ] Bilder/Videos haben `width`/`height` oder `aspect-ratio`
- [ ] Fonts: `font-display: swap/optional` + Fallback-Metriken (sofern möglich)
- [ ] Platz reserviert für dynamische Inhalte (Embeds/Maps/Banners)

### 3.4 Delivery Budgets (mobile)
- [ ] HTML < 100KB (unkomprimiert) als Richtwert
- [ ] CSS initial < 50KB, JS initial < 200KB (Profil)
- [ ] Fonts: max. 2 Requests; Subsetting/WOFF2
- [ ] Page Weight ideal < 1.5MB (besser < 500KB bei Landing)

---

## 4) SEO & DISCOVERY

### 4.1 Technical SEO
- [ ] Canonical auf jeder Seite korrekt
- [ ] `robots.txt` vorhanden (Produktion: index, follow)
- [ ] `sitemap.xml` vorhanden und referenziert
- [ ] www vs. non-www + HTTPS Redirect konsistent

### 4.2 Structured Data (JSON-LD)
- [ ] Passendes Schema (meist LocalBusiness/Organization/Service) integriert
- [ ] Schema via Rich Results Test validiert
- [ ] `@id` stabil und eindeutig

### 4.3 Social Sharing
**Open Graph:**
- [ ] `og:type`, `og:locale` (z. B. `de_CH`), `og:site_name`
- [ ] `og:title`, `og:description`, `og:url`
- [ ] `og:image` (1200×630)

**Twitter Cards:**
- [ ] `twitter:card` (summary_large_image)
- [ ] `twitter:title`, `twitter:description`, `twitter:image`

---

## 5) TYPOGRAPHY & READABILITY

- [ ] Body Font Size ≥ 16px
- [ ] `line-height` 1.5–1.7
- [ ] Zeilenlänge 45–75 Zeichen (Measure ~ 60–75ch)
- [ ] Ausreichender Paragraph-Abstand (1em–1.5em)
- [ ] Font Loading: `font-display: swap/optional`, Preconnect, Subsetting

---

## 6) UX-PSYCHOLOGIE (Evidenzbasiert, mit Einschränkungen)

### 6.1 Fitt's Law
- [ ] Primäre CTA größer als sekundäre
- [ ] Primäre CTA nahe am Kontext (nicht „isoliert“)
- [ ] Mobile: Primäre Aktionen im Daumenbereich

### 6.2 Hick's Law (wo anwendbar)
- [ ] Navigation: max. 5–7 Items
- [ ] Pricing: max. 3–4 Optionen
- [ ] Bei vielen Optionen: Filter/Suche statt „künstlich reduzieren“

### 6.3 Von Restorff (Aufmerksamkeit ≠ Wahl)
- [ ] Max. **eine** Primär-Aktion pro Viewport
- [ ] Hervorhebung nicht nur per Farbe (A11y)

### 6.4 Scanning Patterns
- [ ] Wichtige Infos in Headlines/Bullets, nicht im Fließtext versteckt
- [ ] „Layer-Cake“ fördern (scanbare Struktur)

### 6.5 Trust Signals
- [ ] Kontaktdaten sichtbar (nicht nur Footer)
- [ ] Echte Fotos / Referenzen / Zertifikate wo vorhanden
- [ ] Impressum & Datenschutz leicht auffindbar

---

## 7) FORMS & INTERACTION

### 7.1 Form Accessibility
- [ ] Jedes Input hat ein `<label>` (nicht nur Placeholder)
- [ ] `autocomplete` Attribute gesetzt (wo sinnvoll)
- [ ] Fehlerzustände mit `aria-describedby` verknüpft
- [ ] Pflichtfelder klar markiert (visuell + semantisch)
- [ ] Submit ist `<button type="submit">`

### 7.2 Form UX
- [ ] Inline-Validation (wo sinnvoll) + klare Fehlertexte („was“ + „wie beheben“)
- [ ] Erfolgs-Feedback nach Submit
- [ ] Fehler führen nicht zu „Scroll-Jumps“ weg vom Kontext

---

## 8) SECURITY & PRIVACY (Praxis-Ready)

### 8.1 HTML/App-Level
- [ ] `rel="noopener"` bei `target="_blank"`
- [ ] Keine Inline-Event-Handler (`onclick=""`) als Standard
- [ ] Keine sensiblen Daten im Client (Keys, Tokens, PII)

### 8.2 Header Baseline (Server/CDN)
- [ ] HTTPS aktiv; HSTS (nach Stabilisierung)
- [ ] CSP: Start als **Report-Only**, später Enforce (nach Monitoring)
- [ ] `X-Content-Type-Options: nosniff`
- [ ] Clickjacking Schutz: `frame-ancestors` (CSP) oder `X-Frame-Options`
- [ ] `Referrer-Policy` gesetzt (z. B. `strict-origin-when-cross-origin`)
- [ ] Optional: `Permissions-Policy` (nur benötigte Features erlauben)

### 8.3 Forms & Abuse
- [ ] Serverseitige Validierung (immer)
- [ ] Spam-Schutz: Honeypot + Rate Limit; Captcha nur wenn nötig
- [ ] Klarer Datenfluss (E-Mail/CRM) dokumentiert

### 8.4 Tracking/Consent (projektabhängig)
- [ ] Third-Party Inventar vollständig (wer lädt was, wann, warum)
- [ ] Consent/Opt-out Konzept umgesetzt (falls Tracking)
- [ ] Datenschutzerklärung passt zum Setup (Owner: Kunde)

---

## 9) CODE QUALITY & VALIDATION

### 9.1 CSS
- [ ] Tokens via CSS Custom Properties
- [ ] Kein unnötiges `!important` (ausser bewusst/Utility)
- [ ] Mobile-First Media Queries
- [ ] Kein Layout-Animationen (siehe Motion System)

### 9.2 JavaScript
- [ ] Keine globalen Variablen
- [ ] Event Delegation wo sinnvoll
- [ ] Graceful Degradation (Baseline ohne JS nutzbar, wo realistisch)

### 9.3 Validation & Scores
- [ ] HTML Validator ohne kritische Fehler
- [ ] CSS Validator ohne kritische Fehler
- [ ] Lighthouse mobile: Performance/SEO/A11y/Best Practices gemäss Profil

---

## 10) BROWSER & DEVICE TESTING

- [ ] Chrome, Firefox, Safari, Edge (je letzte 2 Versionen)
- [ ] Safari iOS + Chrome Android (je letzte 2 Versionen)
- [ ] Slow 3G Simulation (Bedienbarkeit above-the-fold)
- [ ] Keyboard-Only Navigation
- [ ] Zoom 200% nutzbar
- [ ] Print Preview lesbar

---

## 11) LAUNCH CHECKLIST

### 11.1 Vor Go-Live
- [ ] Alle Placeholder ersetzt
- [ ] Alle Links funktionieren; 404-Seite vorhanden
- [ ] Kontaktdaten korrekt
- [ ] Favicon + Apple Touch Icon + OG Images vorhanden
- [ ] Impressum & Datenschutz verlinkt
- [ ] `robots.txt` final (index, follow)
- [ ] Copyright-Jahr dynamisch

### 11.2 Nach Go-Live
- [ ] Search Console Property angelegt
- [ ] Sitemap eingereicht
- [ ] Rich Results Test bestanden (kritische Templates)
- [ ] Uptime Monitoring aktiv

---

## 12) OBSERVABILITY & QA-AUTOMATION (Systembetrieb)

### 12.1 Minimum Monitoring (MUST für produktiv)
- [ ] Uptime Monitoring (HTTP + SSL/DNS)
- [ ] Logging für 404/500 (mind. Zugriff auf Logs)
- [ ] Regelmässiger CWV-Check (PSI/CrUX oder RUM)

### 12.2 Empfohlen (SHOULD)
- [ ] Error Tracking (JS Errors + Network Failures)
- [ ] Lighthouse CI (Regression Budgets) im CI
- [ ] A11y Regression (axe/pa11y) im CI
- [ ] Broken Link Check automatisiert (CI oder Monitoring)

---

## 13) MOTION SYSTEM (DoD)

- [ ] Standard: nur `transform` und `opacity` animieren
- [ ] Durations (Default): Hover 150–200ms; Enter 200–300ms; Exit 150–200ms
- [ ] Easing: Standard `cubic-bezier(0.4, 0, 0.2, 1)` (oder definierte Tokens)
- [ ] Keine Animation > 500ms (ausser bewusst)
- [ ] `prefers-reduced-motion`: keine Translation/Parallax; Opacity ist ok
- [ ] `will-change` nur gezielt und temporär

---

## 14) BRAND-ASSET DELIVERY (DoD)

- [ ] Favicon: SVG + PNG-Fallback (wenn nötig)
- [ ] Apple Touch Icon vorhanden
- [ ] OG Image(s) 1200×630 (mind. Home + ggf. Services Template)
- [ ] Logo-Varianten (Light/Dark) getestet (Header/Footer)
- [ ] Icons (falls genutzt) konsistent (Stroke/Fill Regeln)
