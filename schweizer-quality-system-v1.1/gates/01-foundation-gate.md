# Gate 1 — FOUNDATION (Release-Blocker)

**Ziel:** Technisches Fundament, Semantik, Basiskomponenten und ein minimales Design-System so aufsetzen, dass spätere Arbeit nicht „gegen den Unterbau“ läuft.

## Evidence (MUST)

- [ ] `templates/foundation-review.md` ausgefüllt (kurze Notizen + offene Risiken)
- [ ] Screenshots: Header/Nav + Footer + 1 Content-Section (Desktop + Mobile)
- [ ] Validator Outputs/Links: HTML + CSS (oder CI Artefakte)

---

## MUST

### 1) HTML-Grundstruktur
- [ ] `<!DOCTYPE html>` vorhanden
- [ ] `<html lang="de-CH">` (oder passend zum Zielmarkt)
- [ ] `<meta charset="utf-8">` als erstes im `<head>`
- [ ] `<meta name="viewport" content="width=device-width, initial-scale=1">`
- [ ] Pro Template: eindeutiger `<title>` (50–60 Zeichen)
- [ ] Pro Template: `<meta name="description">` (150–160 Zeichen)
- [ ] Pro Template: `<link rel="canonical" href="...">`

### 2) Semantik & Struktur
- [ ] Genau ein `<main>`
- [ ] `<header role="banner">`, `<nav aria-label="Hauptnavigation">`, `<footer role="contentinfo">`
- [ ] Sections für Anchor-Navigation haben `id` (wenn Anchor-Links genutzt)
- [ ] Heading-Hierarchie ohne Sprünge (h1 → h2 → h3)

### 3) Typografie-Baseline (Readability)
- [ ] Body Font Size ≥ 16px
- [ ] `line-height` 1.5–1.7
- [ ] Text-Measure ~ 60–75ch (oder vergleichbare Begrenzung)

### 4) Design Tokens (Systemstart)
- [ ] Basis-Token definiert (Farben, Spacing, Radii, Typography)
- [ ] 4px Grid umgesetzt (Spacing-Werte konsistent)
- [ ] Fokus-Farbe/Outline (mind. 3px) als Token

### 5) Basiskomponenten (Minimum)
- [ ] Buttons (Primary/Secondary/Link) inkl. Hover/Active/Focus
- [ ] Links (Default + Hover nicht nur Farbe)
- [ ] Form Inputs (Text, Email, Textarea) inkl. Error State

### 6) Accessibility Baseline
- [ ] Skip-Link vorhanden und sichtbar bei Focus
- [ ] `:focus-visible` Styles vorhanden (mind. 3px)
- [ ] Tab-Reihenfolge logisch (kein `tabindex` > 0)
- [ ] Touch Targets: Links/Buttons mindestens 44px (Primary gern 48px)
- [ ] Reduced Motion Baseline implementiert

---

## SHOULD

### Brand/Assets (früh fixen, damit es nicht „vergessen“ geht)
- [ ] Favicon (SVG bevorzugt) + PNG Fallback vorgesehen
- [ ] Apple Touch Icon vorgesehen

### Navigation
- [ ] Navigations-Active State mit `aria-current="page"`

### Responsive
- [ ] Grundlayout responsive (320px–1200px) ohne horizontales Scrollen

---

## COULD

- [ ] Dark Mode (falls Brand/Projekt es braucht)
- [ ] Component Story/Preview (z. B. einfache „Components“-Seite)
