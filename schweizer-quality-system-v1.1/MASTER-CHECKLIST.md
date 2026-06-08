# Master Checklist (System-Übersicht)

Diese Datei ist die **kompakte Definition of Done**. Die operative Arbeit passiert in den Gates:
- `gates/00-project-intake.md`
- `gates/01-foundation-gate.md`
- `gates/02-prelaunch-gate.md`
- `gates/03-postlaunch-gate.md`

Für Detailfragen (How-to/Rezepte) nutze die Playbooks unter `playbooks/`.

---

## MUST (Release-Blocker)

### Evidence (minimal)
- [ ] Lighthouse Mobile Report
- [ ] PageSpeed Insights (Field Data wenn vorhanden)
- [ ] A11y Smoke Test Notes
- [ ] Security Headers Output
- [ ] Schema Validation (Rich Results)
- [ ] Social Preview Screenshot

### Accessibility
- [ ] Keyboard-Navigation vollständig (inkl. Nav, Forms, Modals)
- [ ] Skip-Link + sichtbarer Focus (`:focus-visible`, mind. 3px)
- [ ] Touch Targets >= 44px (Primary ideal 48px)
- [ ] Kontrast: Text 4.5:1, UI 3:1; „nicht nur Farbe“
- [ ] Form Labels + Errors (semantisch, `aria-describedby`)
- [ ] Reduced Motion respektiert

### Performance
- [ ] LCP / INP / CLS gemäss Profil (p75 Zielwerte)
- [ ] Images: AVIF/WebP + `srcset/sizes`, lazy below-the-fold
- [ ] Fonts: `font-display` + Subset + max. 2 Requests (Profil)
- [ ] Keine Layout Shifts (Dimensionen/`aspect-ratio`, reservierter Platz)
- [ ] Third-Party nur mit Begründung und möglichst nach Consent/Interaktion

### SEO/Discovery
- [ ] Canonical, `robots.txt`, `sitemap.xml` korrekt
- [ ] JSON-LD Schema validiert
- [ ] OG + Twitter Cards vollständig inkl. `og:image` 1200×630
- [ ] `lang` & Locale korrekt (z. B. `de-CH`, `de_CH`)

### Security/Privacy
- [ ] HTTPS, HSTS geplant/aktiv (je nach Stabilität)
- [ ] CSP mind. Report-Only, keine Inline-Events als Default
- [ ] nosniff, Clickjacking-Schutz, Referrer-Policy
- [ ] Formulare: serverseitige Validierung + Spam-Schutz
- [ ] Tracking/Consent nur falls nötig und sauber dokumentiert

### Brand Assets
- [ ] Favicon (SVG bevorzugt) + PNG-Fallback
- [ ] Apple Touch Icon
- [ ] OG Images vorhanden und geprüft

---

## SHOULD (Release-Score)

- [ ] Error Tracking aktiv (Frontend)
- [ ] Uptime Monitoring + SSL/DNS Alerts
- [ ] Lighthouse/Link/A11y Checks im CI (mind. als Plan)
- [ ] Trust Signals sichtbar (Kontakt, Referenzen, echte Fotos)
- [ ] Motion System konsistent (transform/opacity, Durations/Easing Tokens)

---

## COULD (Nice-to-have)

- [ ] RUM für CWV (Templates, p75) + Alerts
- [ ] View Transitions/Scroll Animations (nur wenn sinnvoll, inkl. Reduced Motion)
- [ ] Dark Mode (wenn Brand/Projekt es braucht)

---

## Häufige Stolpersteine (aus Projekten)

- [ ] JSON-LD/Schema beim Merge vergessen
- [ ] Open Graph / Twitter unvollständig
- [ ] Touch Targets nur für Buttons geprüft (Links/Icon-Buttons vergessen)
- [ ] Anchor Sections ohne `id`
- [ ] Kombinierte Text-Styles (`.small.muted`) nicht kontrast-geprüft
- [ ] Favicon/Apple Touch Icon vergessen
- [ ] Canonical vergessen
- [ ] `aria-current` fehlt
- [ ] `lang` nicht landesspezifisch (z. B. `de-CH`)
- [ ] Hover nur Farbe
- [ ] Jahr hardcoded

---

## Referenzen (Details)

- Vollständige Referenz: `playbooks/schwizer-web-development-checklist-v1.3.md`
- Performance: `playbooks/smooth-experience-checkliste.md`
- Motion: `playbooks/smooth-animations-guide.md`
- Observability/QA: `playbooks/observability-qa-playbook.md`
- Brand Assets: `playbooks/brand-asset-delivery-matrix.md`
