# Gate 2 — PRE-LAUNCH (Release-Blocker)

**Ziel:** Vor Go-Live werden Accessibility, Performance, SEO/Discovery, Security/Privacy, Motion, Brand-Assets und Funktionsqualität **messbar** abgesichert.

**Referenz-Playbook:** `playbooks/schwizer-web-development-checklist-v1.3.md`

## Evidence (MUST)

- [ ] Lighthouse **Mobile** Report (HTML/PDF oder CI Artefakt)
- [ ] PageSpeed Insights Ergebnis (Link oder Export; Field Data falls vorhanden)
- [ ] A11y Smoke Test (`templates/a11y-smoke-test.md`)
- [ ] Security-Headers Check (`templates/security-headers-check.md` → Output in `security-headers.txt`)
- [ ] Schema/Rich Results Validation (Screenshot/Link)
- [ ] Social Preview Check (OG/Twitter) (Screenshot)

Optional (empfohlen):
- [ ] Axe/pa11y Report (JSON/HTML)
- [ ] WebPageTest Filmstrip/Waterfall (Screenshot)

---

## MUST

### 1) Accessibility (nicht verhandelbar)
- [ ] Keyboard-Only: komplette Site/Flow nutzbar (Nav, Forms, Modals)
- [ ] Skip-Link funktioniert (springt auf `#main`)
- [ ] Fokus-Indikator überall sichtbar (`:focus-visible`, mind. 3px)
- [ ] Touch Targets: **alle** Links/Buttons/Icon-Buttons >= 44px; Primary CTAs ideal 48px
- [ ] Kontrast: Body 4.5:1; UI-Komponenten 3:1; komb. `.small.muted` geprüft
- [ ] Links nicht nur durch Farbe unterscheidbar (Underline/Style-Change)
- [ ] Forms: echte `<label>`, `autocomplete` wo sinnvoll, Errors mit `aria-describedby`, Pflichtfelder sauber markiert
- [ ] Modals/Dropdowns: ESC schliesst, Focus Trap, Focus Restore
- [ ] `prefers-reduced-motion` respektiert (keine Zwangsbewegung)

### 2) Performance (Core Web Vitals)
**Zielwerte (Profil gilt):** LCP < 2.5s, **INP < 200ms**, CLS < 0.1, TTFB < 200–300ms.

- [ ] LCP-Element (meist Hero) ist priorisiert (fetchpriority/preload), kein JS-only Render
- [ ] Render-blocking Ressourcen eliminiert oder minimiert (Critical CSS, defer, preload)
- [ ] Bilder: AVIF/WebP + `srcset`/`sizes`; below-the-fold lazy
- [ ] Fonts: `font-display: swap/optional`, Subsetting, max. 2 Font Requests (Profil)
- [ ] Keine Layout Shifts: `width/height`/`aspect-ratio`, Platz für dynamische Inhalte
- [ ] INP: Event-Handler kurz; keine Long Tasks > 50ms (wo möglich < 16ms)
- [ ] Third-Party: nur was nötig, möglichst nach Interaktion/Consent laden

### 3) SEO & Discovery
- [ ] Canonical auf jeder Seite korrekt
- [ ] `robots.txt` korrekt (Produktion: index, follow)
- [ ] `sitemap.xml` vorhanden und referenziert
- [ ] LocalBusiness (oder passendes) Schema via Rich Results Test validiert
- [ ] OG Tags vollständig inkl. `og:image` (1200×630) + Twitter Cards
- [ ] `lang` korrekt (z. B. `de-CH`) und Locale (`og:locale`) passend

### 4) Security & Privacy
- [ ] `rel="noopener"` bei `target="_blank"`
- [ ] HTTPS aktiv; HSTS geplant/aktiv (je nach Stabilität)
- [ ] CSP mindestens Report-Only (und keine Inline-Events als Default)
- [ ] `X-Content-Type-Options: nosniff` gesetzt
- [ ] Clickjacking Schutz: `frame-ancestors` via CSP **oder** `X-Frame-Options`
- [ ] `Referrer-Policy` gesetzt (z. B. `strict-origin-when-cross-origin`)
- [ ] Analytics/Tracking nur datenschutzkonform (Consent/Opt-out je nach Setup)
- [ ] Forms: serverseitige Validierung, Spam-Schutz (Honeypot/Rate Limit)

### 5) Brand Assets & Social (verhindert „Favicon vergessen“)
- [ ] Favicon (SVG bevorzugt) + PNG Fallback vorhanden
- [ ] Apple Touch Icon vorhanden
- [ ] OG Image(s) (1200×630) vorhanden (mind. Home)
- [ ] Social Meta (OG/Twitter) pro kritischem Template geprüft (Preview Screenshot)

### 6) Validation & Smoke Tests
- [ ] HTML Validator: keine kritischen Fehler (kritische Templates)
- [ ] CSS Validator: keine kritischen Fehler
- [ ] Mobile Browser Tests: Safari iOS + Chrome Android (mind. letzte 2 Versionen)
- [ ] Zoom 200%: Layout bleibt nutzbar
- [ ] Slow 3G Simulation: Above-the-fold bleibt sinnvoll bedienbar
- [ ] Print Preview mind. lesbar

---

## SHOULD

### Motion System (Definition of Done)
- [ ] Animationen nutzen primär `transform`/`opacity` (keine Layout-Animationen)
- [ ] Durations: Enter 200–300ms, Exit 150–200ms, Hover 150–200ms
- [ ] Keine Animation > 500ms (ausser bewusst)
- [ ] Stagger: 50ms Steps; max. 10 Items

### Content/Trust
- [ ] Kontaktdaten gut sichtbar (nicht nur Footer)
- [ ] Trust Signals: Referenzen/Testimonials, echte Fotos, Zertifikate (falls vorhanden)
- [ ] Microcopy reduziert Unsicherheiten (z. B. „Keine Kreditkarte nötig“)

---

## COULD

- [ ] Lighthouse CI / A11y CI als Gate (Regression-Absicherung)
- [ ] RUM Setup vorbereitet (wenn Post-Launch Gate aktiv)
- [ ] View Transitions / Scroll Animations (nur wenn sinnvoll, inkl. Reduced Motion Fallback)
