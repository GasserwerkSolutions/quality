# Smooth Experience Checkliste
## Validierte Web Development Best Practices

---

## 1. WAHRGENOMMENE GESCHWINDIGKEIT

### Largest Contentful Paint (LCP) — Ziel: < 2.5s
- [ ] Hero-Bild/Hauptinhalt im initialen HTML (kein JS-Rendering)
- [ ] `<link rel="preload">` für kritische Assets (Fonts, Hero-Image)
- [ ] Bilder: WebP/AVIF mit `srcset` und `sizes`
- [ ] Font-Display: `font-display: swap` oder `optional`
- [ ] Server Response Time < 200ms (TTFB)

### First Contentful Paint (FCP) — Ziel: < 1.8s
- [ ] Critical CSS inline im `<head>` (< 14KB)
- [ ] Render-blocking Resources eliminieren
- [ ] HTML-Dokument < 100KB (unkomprimiert)

**Wissenschaftliche Basis:** Nielsen Norman Group bestätigt, dass Nutzer nach 1s Wartezeit den Fokus verlieren, nach 10s die Seite verlassen.

---

## 2. INTERAKTIONS-RESPONSIVITÄT

### Interaction to Next Paint (INP) — Ziel: < 200ms
- [ ] Event-Handler < 50ms Ausführungszeit
- [ ] Lange Tasks aufbrechen mit `requestIdleCallback()` oder `scheduler.yield()`
- [ ] Debounce/Throttle für Scroll-, Resize-, Input-Events
- [ ] Web Workers für rechenintensive Operationen

### Input-Latenz
- [ ] Touch-Targets mindestens 48x48px (Google), besser 44x44px (Apple)
- [ ] Kein `touchstart`-Blocking (passive: true)
- [ ] Visuelles Feedback < 100ms (Hover, Active-States)

**Forschung:** Doherty Threshold — Produktivität steigt exponentiell wenn Systemantwort < 400ms.

---

## 3. VISUELLE STABILITÄT

### Cumulative Layout Shift (CLS) — Ziel: < 0.1
- [ ] Explizite `width` und `height` auf allen `<img>` und `<video>`
- [ ] `aspect-ratio` CSS für responsive Container
- [ ] Fonts: `size-adjust` oder Font-Metric-Overrides
- [ ] Reservierter Platz für dynamische Inhalte (Ads, Embeds)
- [ ] Keine DOM-Injektion above-the-fold nach Load

### Animation Performance
- [ ] Nur `transform` und `opacity` animieren (GPU-beschleunigt)
- [ ] `will-change` sparsam einsetzen
- [ ] `prefers-reduced-motion` respektieren
- [ ] 60fps = 16.67ms pro Frame Budget

**Basis:** Layout Shifts in den ersten 500ms werden 3x stärker gewichtet (Google).

---

## 4. KOGNITIVE FLÜSSIGKEIT

### Progressive Disclosure
- [ ] Wichtigste Information zuerst (Inverted Pyramid)
- [ ] Sekundäre Aktionen visuell zurücknehmen
- [ ] Max. 7±2 Elemente pro Gruppe (Miller's Law)
- [ ] Klare visuelle Hierarchie (F-Pattern/Z-Pattern)

### Cognitive Load Reduction
- [ ] Konsistente UI-Patterns (Recognition > Recall)
- [ ] Inline-Validation statt Submit-Validation
- [ ] Microcopy für Unsicherheiten ("Keine Kreditkarte nötig")
- [ ] Skeleton Screens statt Spinner

**Forschung:** Hick's Law — Entscheidungszeit steigt logarithmisch mit Anzahl Optionen.

---

## 5. TECHNISCHE GRUNDLAGEN

### Asset-Optimierung
- [ ] Bilder: Kompression 80-85% Qualität, lazy loading
- [ ] JS: Code-Splitting, Tree-Shaking, < 200KB initial
- [ ] CSS: PurgeCSS, < 50KB initial
- [ ] Fonts: Subset auf genutzte Zeichen, WOFF2

### Caching & Delivery
- [ ] `Cache-Control: max-age=31536000` für statische Assets
- [ ] Content hashing im Dateinamen (main.a1b2c3.js)
- [ ] Gzip/Brotli Kompression aktiviert
- [ ] CDN für statische Assets

### HTTP/2+ Vorteile nutzen
- [ ] Multiplexing (keine Sprite-Sheets nötig)
- [ ] Server Push für kritische Assets (vorsichtig)
- [ ] HTTP/3 wenn verfügbar (QUIC)

---

## 6. ACCESSIBILITY = SMOOTH FÜR ALLE

### Essentials
- [ ] Keyboard-Navigation vollständig funktional
- [ ] Focus-Indicator sichtbar und konsistent
- [ ] Farbkontrast WCAG AA (4.5:1 Text, 3:1 UI)
- [ ] Alt-Texte für informative Bilder
- [ ] Semantisches HTML (`<nav>`, `<main>`, `<article>`)

### Screen Reader
- [ ] Logische Heading-Hierarchie (h1 → h2 → h3)
- [ ] ARIA nur wenn nötig (natives HTML bevorzugen)
- [ ] Live Regions für dynamische Updates

**Fakt:** 15-20% der Bevölkerung haben eine Form von Beeinträchtigung.

---

## 7. MOBILE-FIRST REALITÄT

### Performance Budget
- [ ] Total Page Weight < 1.5MB (ideal < 500KB)
- [ ] Time to Interactive < 5s auf 3G
- [ ] Keine horizontale Scrollbar
- [ ] Touch-Gesten unterstützen (Swipe für Carousels)

### Viewport & Scaling
- [ ] `<meta name="viewport" content="width=device-width, initial-scale=1">`
- [ ] Kein `user-scalable=no` (Accessibility!)
- [ ] Safe Areas für Notch/Dynamic Island

---

## 8. PERCEIVED PERFORMANCE TRICKS

### Optimistic UI
- [ ] Aktionen sofort visuell bestätigen, Server im Hintergrund
- [ ] Placeholder-Content während Laden
- [ ] Blur-up für Bilder (LQIP)

### Skeleton Screens
- [ ] Form der Inhalte antizipieren
- [ ] Subtle Animation (Shimmer)
- [ ] Kein "Loading..." Text

### Transition Choreography
- [ ] Eingangs-Animationen: 200-300ms
- [ ] Ausgangs-Animationen: 150-200ms
- [ ] Staggered Animations für Listen (50ms Delay)

---

## QUICK VALIDATION

### Tools
- **Lighthouse:** Performance, Accessibility, Best Practices
- **PageSpeed Insights:** Real User Data (CrUX)
- **WebPageTest:** Waterfall-Analyse, Filmstrip
- **Chrome DevTools:** Performance Tab, Coverage

### Zielwerte Zusammenfassung
| Metrik | Gut | Verbesserungswürdig | Schlecht |
|--------|-----|---------------------|----------|
| LCP | < 2.5s | 2.5s - 4s | > 4s |
| INP | < 200ms | 200ms - 500ms | > 500ms |
| CLS | < 0.1 | 0.1 - 0.25 | > 0.25 |
| FCP | < 1.8s | 1.8s - 3s | > 3s |
| TTFB | < 200ms | 200ms - 500ms | > 500ms |

---

## QUELLEN

1. **Google Web Vitals:** web.dev/vitals
2. **Nielsen Norman Group:** nngroup.com (Response Time Limits)
3. **Doherty Threshold:** IBM Systems Journal, 1982
4. **Miller's Law:** "The Magical Number Seven" (1956)
5. **Hick's Law:** British Journal of Psychology (1952)
6. **WCAG 2.1:** w3.org/WAI/WCAG21/quickref

---

*Version 1.0 — Basierend auf Core Web Vitals 2024, UX-Forschung und Praxiserfahrung*
