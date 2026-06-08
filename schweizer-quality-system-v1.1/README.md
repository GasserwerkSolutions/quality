# Schwizer Quality System (v1.1)

Dieses Paket macht aus der Checkliste ein **betriebsfähiges System**: klarer Ablauf, klare Gates, klare Nachweise (Evidence) und eine pragmatische Grundlage für Automatisierung.

## Quick Start (für das nächste Projekt)

1. Ordner ins Repo legen und idealerweise **`quality/`** nennen
2. **Profil wählen** → `profiles/marketing-site.yml` (Default) oder `profiles/e-commerce.yml` / `profiles/web-app.yml`
3. **Gate 0** (Setup) → `gates/00-project-intake.md`
4. **Gate 1** (Foundation) → `gates/01-foundation-gate.md`
5. **Gate 2** (Pre-Launch) → `gates/02-prelaunch-gate.md`
6. **Gate 3** (Post-Launch) → `gates/03-postlaunch-gate.md`
7. Pull Requests nutzen das Template → `templates/pull_request_template.md`

## Leitprinzipien

- **Outcomes statt Checkboxen:** Jeder MUST-Punkt hat einen **Nachweis**.
- **MUST / SHOULD / COULD:** MUST sind „Release-Blocker“, SHOULD sind „Release-Score“, COULD sind Nice-to-have.
- **Profile statt One-Size-Fits-All:** Budgets und Trade-offs werden pro Projekttyp gesetzt.
- **Automatisieren, was automatisierbar ist:** Link-Checks, Lighthouse, A11y-Checks, Regression-Budgets.

## Evidence-Standard

Empfohlene Ablage pro Release:

```
quality/evidence/2026-01-01/
  lighthouse-mobile.html
  pagespeed-insights.pdf (oder link)
  a11y-smoke-test.md
  security-headers.txt
  schema-rich-results.png
  social-preview.png
  release-notes.md
```

**Minimum Evidence (MUST):**
- Lighthouse Mobile Report (oder Lighthouse CI Artefakt)
- PageSpeed Insights (Field Data falls vorhanden)
- A11y Smoke Test Notizen (Keyboard + optional SR)
- Security-Header-Check Ergebnis
- Rich Results / Schema Validation
- Social Preview Screenshot

## Playbooks (Details)

- **Vollständige Referenz:** `playbooks/schwizer-web-development-checklist-v1.3.md`
- **Performance & CWV:** `playbooks/smooth-experience-checkliste.md`
- **Motion System:** `playbooks/smooth-animations-guide.md`
- **Observability/QA:** `playbooks/observability-qa-playbook.md`
- **Brand Assets:** `playbooks/brand-asset-delivery-matrix.md`

## Review-Cadence

- **Pro Projekt:** Gate 0 → Gate 1 → Gate 2 → Gate 3
- **Quartalsweise:** 30-Minuten Update-Review (Metriken, Tools, Standards aktualisieren)

## Change Log

- **v1.1 (01.01.2026):** Playbooks ergänzt, Gates erweitert (Brand Assets, Validator, Referrer-Policy), Referenz-Checkliste auf v1.3 aktualisiert (INP statt FID).
