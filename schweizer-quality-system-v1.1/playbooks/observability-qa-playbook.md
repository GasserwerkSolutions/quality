# Observability & QA Automation (Playbook)

**Ziel:** Qualität bleibt stabil nach Launch – ohne dass man sich auf „wir merken es schon“ verlassen muss.

---

## 1) Minimum Set (MUST)

### 1.1 Uptime & SSL
- [ ] HTTP Uptime Check (Homepage + wichtigste Conversion-URL)
- [ ] SSL/Zertifikat Monitoring (Ablaufwarnung)
- [ ] DNS/Redirects (www/non-www, http→https) überprüft

### 1.2 Fehlergrundlage
- [ ] Zugriff auf Server/CDN Logs (mind. 404/500)
- [ ] Saubere 404-Seite (mit Link zurück, ggf. Suche)
- [ ] Form/Lead Flow „End-to-End“ getestet (Submit → E-Mail/CRM)

### 1.3 Performance-Review Rhythmus
- [ ] Monatlicher PSI/CrUX Review (oder RUM, siehe SHOULD)
- [ ] Performance Regression Check nach grösseren Releases

---

## 2) Strongly Recommended (SHOULD)

### 2.1 Error Tracking (Frontend)
- [ ] JavaScript Errors + Unhandled Rejections
- [ ] Network Failures (z. B. API/Asset Errors)
- [ ] Release Tags (damit man Fehler einem Deployment zuordnen kann)

### 2.2 Real User Monitoring (RUM)
- [ ] Core Web Vitals (LCP/INP/CLS) als p75 pro Template
- [ ] Segmente: Mobile vs Desktop; Country/Region (falls sinnvoll)
- [ ] Alerts bei deutlichen Regressionen

### 2.3 CI Quality Gates (Regression-Schutz)
- [ ] Lighthouse CI mit Budgets (Performance, CLS, LCP, INP)
- [ ] A11y Regression Check (axe/pa11y) gegen kritische Templates
- [ ] Broken-Link Check (intern + extern) vor Release

---

## 3) Team-Prozess (System, nicht Tool)

- [ ] **Owner** (Delivery) prüft Evidence vor Release
- [ ] **Reviewer** (Quality) prüft Evidence nach Cooldown (z. B. 24h)
- [ ] Findings werden als Tickets/Backlog erfasst (inkl. Severity)

Severity Vorschlag:
- **P0:** Blocker (Security/Legal, Conversion kaputt, massiver A11y Fail)
- **P1:** Release-Fix (Performance Regression, SEO Indexing Risiko)
- **P2:** Iteration (UX/Copy, Nice-to-have Optimierung)

