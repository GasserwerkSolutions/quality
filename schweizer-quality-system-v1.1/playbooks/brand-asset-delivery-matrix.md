# Brand Asset Delivery Matrix (Playbook)

**Ziel:** Am Ende jedes Projekts gibt es ein vollständiges, konsistentes Asset-Set (Favicon → Social → App Icons), damit keine „Last-Minute“-Lücken entstehen.

> Hinweis: Diese Matrix ist absichtlich tool-agnostisch (Figma, Illustrator, Sketch). Wichtig ist das **Outcome**.

---

## 1) Logos (Source of Truth)

- [ ] Master-Logo als **SVG** (sauber, ohne unnötige Gruppen/Clipping)
- [ ] Wortmarke / Bildmarke (falls vorhanden) getrennt exportierbar
- [ ] Varianten:
  - [ ] Full Color (Default)
  - [ ] 1c Schwarz
  - [ ] 1c Weiß
  - [ ] Optional: Inverse (für dunkle Hintergründe)

**DoD:** Header + Footer funktionieren in Light/Dark Hintergründen ohne Kontrastprobleme.

---

## 2) Favicons & App Icons

| Asset | Format | Grösse | Zweck |
|---|---|---:|---|
| Favicon (modern) | SVG | — | Browser Tabs (modern) |
| Favicon PNG | PNG | 32×32 | Fallback |
| Favicon PNG | PNG | 16×16 | Fallback |
| Apple Touch Icon | PNG | 180×180 | iOS Home Screen |
| Android/Chrome Icon | PNG | 192×192 | PWA/Android |
| Android/Chrome Icon | PNG | 512×512 | PWA/Android |
| Safari Mask Icon (optional) | SVG | — | Safari Pinned Tab |

**Implementation-DoD:**
- [ ] `<link rel="icon" href="/favicon.svg">` (oder vergleichbar)
- [ ] PNG-Fallback vorhanden
- [ ] `<link rel="apple-touch-icon" href="/apple-touch-icon.png">`
- [ ] Optional: `site.webmanifest` (wenn PWA/Install gewünscht)

---

## 3) Social Sharing (OG/Twitter)

| Asset | Format | Grösse | Zweck |
|---|---|---:|---|
| Default OG Image | JPG/PNG | 1200×630 | Open Graph (LinkedIn, WhatsApp, FB) |
| Optional: Template OG (Service/Blog) | JPG/PNG | 1200×630 | dynamische Seiten |
| Twitter Large Card | JPG/PNG | 1200×630 | meistens identisch zu OG |

**Meta-DoD (pro Template wo relevant):**
- [ ] `og:title`, `og:description`, `og:url`, `og:image`, `og:site_name`, `og:locale`
- [ ] `twitter:card`, `twitter:title`, `twitter:description`, `twitter:image`

---

## 4) Bilderstil & Icons (Konsistenz)

- [ ] Bildsprache definiert (echt vs. Stock, Kontrast, Wärmegrad)
- [ ] Icon-System: Stroke/Fill Regeln fixiert (z. B. 2px Stroke, runde Caps)
- [ ] UI-Illustrationen folgen derselben Strichstärke/Radius-Logik

---

## 5) Ablage & Übergabe

Empfohlene Struktur:

```
assets/
  logo/
    logo-fullcolor.svg
    logo-black.svg
    logo-white.svg
  favicon/
    favicon.svg
    favicon-32.png
    favicon-16.png
    apple-touch-icon.png
  social/
    og-default.jpg
    og-template-service.jpg
```

**Delivery-DoD:**
- [ ] Alle Assets in finaler Qualität im Repo oder im Kunden-Delivery-Paket
- [ ] Lizenzstatus für Bilder/Fonts dokumentiert (falls relevant)
