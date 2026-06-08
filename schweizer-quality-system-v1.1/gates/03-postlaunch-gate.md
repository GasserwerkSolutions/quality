# Gate 3 — POST-LAUNCH (Stabilisierung)

**Ziel:** Nach Go-Live wird die Seite **betriebsfähig**: Indexierung, Monitoring, Fehlerbehebung und eine kurze Stabilisationsrunde.

**Referenz-Playbook:** `playbooks/observability-qa-playbook.md`

## Evidence (MUST)

- [ ] `templates/release-notes.md` ausgefüllt
- [ ] Google Search Console: Property angelegt + Sitemap eingereicht (Screenshot)
- [ ] Uptime Monitoring aktiv (Screenshot/Link)

Optional (stark empfohlen):
- [ ] Error Tracking aktiv (Screenshot/Link)
- [ ] Core Web Vitals Monitoring (RUM oder PSI/CrUX Trend-Link)

---

## MUST

### 1) Indexierung & Discovery
- [ ] Google Search Console eingerichtet
- [ ] Sitemap eingereicht und ohne Fehler
- [ ] `robots.txt` final (index, follow)
- [ ] Rich Results Test (kritische Templates) ohne Fehler

### 2) Monitoring & Betrieb
- [ ] Uptime Monitoring (HTTP + SSL/DNS) aktiv
- [ ] 404/500 Handling: saubere 404-Seite + Zugriff auf Logs/Reporting
- [ ] Kontakt-/Lead-Flow geprüft (Formular/Email/CRM Integration)

### 3) Stabilisations-Check (48–72h nach Go-Live)
- [ ] Auffällige JS Errors / 404-Spikes geprüft und behoben
- [ ] Performance-Regressionen geprüft (Lighthouse + PSI)
- [ ] Content-Fehler (Typos, falsche Daten) korrigiert

---

## SHOULD

- [ ] Error Tracking mit Release-Tags (damit Fehler einem Deployment zugeordnet werden)
- [ ] RUM (Core Web Vitals) aktiv **oder** mindestens monatlicher PSI/CrUX Review geplant
- [ ] Security Header Review: CSP von Report-Only → Enforce (nach stabiler Beobachtung)
- [ ] Backlog mit „Quality Improvements“ aus Evidence erstellt (inkl. Severity)

## COULD

- [ ] Lighthouse CI dauerhaft im CI
- [ ] A11y Regression Checks (axe/pa11y) im CI
- [ ] Automatisches Broken-Link Monitoring
