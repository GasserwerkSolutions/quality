# Modul 03: Performance & Core Web Vitals

> LCP, INP, CLS, Ladezeiten, Ressourcenoptimierung, Caching, Netzwerk.
> 30 Checkpoints | Kategorie: Performance

---

## MUST-Checks (Release-Blocker)

### PERF-001 — LCP unter 2.5 Sekunden
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Largest Contentful Paint (LCP) ist unter 2.5 Sekunden (75. Perzentil).
- **Warum:** LCP ist der wichtigste Core Web Vital fuer wahrgenommene Ladegeschwindigkeit. Google nutzt es als Ranking-Faktor. Werte ueber 4s gelten als "schlecht".
- **Test:** Lighthouse, PageSpeed Insights, Chrome DevTools Performance Tab, Web Vitals Extension.
- **Fehler vermeiden:** Grosse Hero-Images ohne Optimierung sind der haeufigste LCP-Killer. Auch Webfonts koennen LCP blockieren.

### PERF-002 — INP unter 200 Millisekunden
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Interaction to Next Paint (INP) ist unter 200ms (hat FID als Core Web Vital ersetzt seit Maerz 2024).
- **Warum:** INP misst die Reaktionsfaehigkeit auf ALLE Nutzer-Interaktionen (nicht nur die erste wie FID). Werte ueber 500ms gelten als "schlecht".
- **Test:** Chrome DevTools Performance Tab, Web Vitals Extension, Real User Monitoring (RUM).
- **Fehler vermeiden:** Lange JavaScript-Tasks (> 50ms) blockieren den Main Thread. `requestIdleCallback` und Web Workers nutzen.

### PERF-003 — CLS unter 0.1
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Cumulative Layout Shift (CLS) ist unter 0.1 (75. Perzentil).
- **Warum:** Layout-Verschiebungen frustrieren Nutzer (Verklicken, Desorientierung). CLS > 0.25 gilt als "schlecht".
- **Test:** Lighthouse, PageSpeed Insights. In DevTools: Performance Tab → Layout Shift Regionen.
- **Fehler vermeiden:** Bilder ohne `width`/`height`, spaet ladende Ads/Embeds, Web Fonts ohne `font-display: swap` und Groessenangabe.

### PERF-004 — HTML-Groesse unter 100 KB
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Die HTML-Datei ist unkomprimiert unter 100 KB.
- **Warum:** Grosses HTML verzoegert First Paint und Time to Interactive. Bei Inline-CSS (wie in SiteBuildr) ist das Budget besonders wichtig.
- **Test:** Dateigroesse der generierten HTML-Datei messen.

### PERF-005 — CSS-Groesse unter 50 KB
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Gesamtes CSS (extern + inline) unter 50 KB.
- **Warum:** CSS ist render-blockierend — der Browser muss ALLES CSS parsen, bevor er zeichnet.
- **Test:** CSS-Groesse messen (bei Inline-CSS: aus HTML extrahieren).

### PERF-006 — Bilder Lazy Loading
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Bilder unterhalb des sichtbaren Bereichs (below the fold) haben `loading="lazy"`.
- **Warum:** Lazy Loading reduziert die initiale Ladezeit drastisch. Statt 20 Bilder beim Start werden nur die sichtbaren geladen.
- **Test:** `<img>` Tags unterhalb des Viewports auf `loading="lazy"` pruefen.
- **Fehler vermeiden:** Das Hero-Image / LCP-Element NICHT lazy loaden — das verschlechtert LCP!

### PERF-007 — font-display: swap
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Web Fonts verwenden `font-display: swap` (oder `optional`).
- **Warum:** Ohne `swap` zeigt der Browser unsichtbaren Text, bis die Schrift geladen ist (FOIT = Flash of Invisible Text). Das verschlechtert LCP und Nutzererfahrung.
- **Test:** `@font-face` Deklarationen oder Google Fonts URL auf `display=swap` pruefen.

### PERF-008 — Font-Preconnect
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** `<link rel="preconnect" href="https://fonts.googleapis.com">` und `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` sind vorhanden.
- **Warum:** Preconnect spart 100-300ms bei der Font-Verbindung (DNS + TCP + TLS Handshake).
- **Test:** `<head>` auf preconnect-Links zu Font-Providern pruefen.

### PERF-009 — Kein render-blockierendes JavaScript
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** JavaScript-Dateien im `<head>` verwenden `defer` oder `async`. Kein synchrones `<script src="...">` ohne Attribut.
- **Warum:** Synchrones JavaScript blockiert HTML-Parsing und verzoegert den Seitenaufbau erheblich.
- **Test:** Alle `<script>` Tags im `<head>` auf `defer`/`async` pruefen.
- **Fehler vermeiden:** `async` aendert die Ausfuehrungsreihenfolge — bei Abhaengigkeiten `defer` verwenden.

### PERF-010 — Maximal 2 Font-Requests
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Maximal 2 HTTP-Requests fuer Web Fonts (z.B. 1 Google Fonts URL fuer Regular + Bold).
- **Warum:** Jeder zusaetzliche Font-Request verzoegert den Seitenaufbau. Variable Fonts koennen mehrere Schnitte in 1 Request liefern.
- **Test:** Netzwerk-Tab filtern nach font-Requests.

### PERF-011 — Critical CSS inline
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** CSS fuer den sichtbaren Bereich (above the fold) ist inline im `<style>` Tag im `<head>`.
- **Warum:** Inline-CSS vermeidet einen zusaetzlichen HTTP-Request und beschleunigt First Paint.
- **Test:** Pruefen, ob Styles im `<head>` vorhanden sind und den above-the-fold Bereich abdecken.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### PERF-012 — Bilder in modernem Format (WebP/AVIF)
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Bilder werden in WebP oder AVIF ausgeliefert (statt JPEG/PNG). Idealerweise per `<picture>` mit Fallback.
- **Warum:** WebP ist 25-35% kleiner als JPEG bei gleicher Qualitaet. AVIF sogar 50%.
- **Test:** Bild-URLs auf Endung/MIME-Type pruefen. Alternativ: `<picture>` mit `<source type="image/webp">`.

### PERF-013 — Responsive Images (srcset/sizes)
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Bilder verwenden `srcset` und `sizes` Attribute fuer verschiedene Viewports.
- **Warum:** Ein 2000px Hero-Image auf einem 375px-Handy laed 5x mehr Daten als noetig.
- **Test:** `<img>` Tags auf `srcset` und `sizes` Attribute pruefen.

### PERF-014 — Bilder mit width/height Attributen
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Alle `<img>` Elemente haben `width` und `height` Attribute (oder CSS aspect-ratio).
- **Warum:** Der Browser reserviert Platz vor dem Laden — verhindert Layout Shifts (CLS). Zusammen mit CSS `aspect-ratio` oder `height: auto` responsive-fähig.
- **Test:** `<img>` Tags auf width/height oder CSS aspect-ratio pruefen.

### PERF-015 — Komprimierung aktiv (Brotli/Gzip)
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Server liefert HTML/CSS/JS mit Brotli (bevorzugt) oder Gzip Komprimierung.
- **Warum:** Brotli spart 15-25% gegenueber Gzip. Unkomprimierte Uebertragung verschwendet Bandbreite.
- **Test:** Response-Headers auf `Content-Encoding: br` oder `gzip` pruefen.

### PERF-016 — HTTP-Caching korrekt konfiguriert
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Statische Assets haben `Cache-Control` Headers mit langer Laufzeit (z.B. `max-age=31536000` fuer versionierte Assets).
- **Warum:** Korrektes Caching spart bei wiederkehrenden Besuchern 80-90% der Ladezeit.
- **Test:** Response-Headers fuer CSS/JS/Bilder auf Cache-Control pruefen.

### PERF-017 — Keine ueberdimensionierten Bilder
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Bilder werden nicht groeser als noetig ausgeliefert (max. 2x Display-Groesse fuer Retina).
- **Warum:** Ein 4000x3000 Bild in einem 400px Container verschwendet 99% der Daten.
- **Test:** Lighthouse "Properly size images" Audit. DevTools > Network > Bilder vergleichen mit Display-Groesse.

### PERF-018 — DNS-Prefetch fuer externe Domains
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** `<link rel="dns-prefetch" href="//external-domain.com">` fuer externe Ressourcen.
- **Warum:** DNS-Aufloesung spart 20-120ms pro externer Domain.
- **Test:** Externe Domains in `<head>` auf dns-prefetch pruefen.

### PERF-019 — JavaScript-Bundle unter 200 KB
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Gesamtes JavaScript unter 200 KB (unkomprimiert).
- **Warum:** JavaScript muss geparst, kompiliert und ausgefuehrt werden — das belastet besonders mobile Geraete. 200 KB JS ≈ 1-2 Sekunden Parse-Zeit auf Mittelklasse-Handys.
- **Test:** JavaScript-Groesse messen (Netzwerk-Tab, uncompressed).

### PERF-020 — Keine Unused CSS
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Weniger als 20% des ausgelieferten CSS ist ungenutzt.
- **Warum:** Ungenutztes CSS blockiert trotzdem das Rendering. Jedes KB zaehlt bei Inline-CSS.
- **Test:** Chrome DevTools > Coverage Tab > CSS-Nutzung pruefen.

### PERF-021 — Preload fuer LCP-Element
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Das LCP-Element (meist Hero-Image) wird per `<link rel="preload" as="image" href="...">` vorab geladen.
- **Warum:** Preload startet den Download fruehzeitig, noch bevor der Browser das HTML-Element erreicht.
- **Test:** LCP-Ressource in Preload-Links suchen.

### PERF-022 — Server-Response unter 200ms (TTFB)
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Time to First Byte (TTFB) unter 200ms fuer HTML-Dokument.
- **Warum:** TTFB ist der Startpunkt aller anderen Metriken. Alles ueber 600ms gilt als "schlecht".
- **Test:** DevTools > Network > Timing > Waiting (TTFB).

---

## COULD-Checks (Exzellenz)

### PERF-023 — Service Worker fuer Offline-Caching
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Ein Service Worker cached kritische Assets fuer Offline-Zugriff.
- **Warum:** Wiederkehrende Besucher erleben sofortige Ladezeiten. Ermoeglicht PWA-Installation.
- **Test:** DevTools > Application > Service Workers pruefen.

### PERF-024 — HTTP/2 oder HTTP/3
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Server nutzt HTTP/2 (Multiplexing) oder HTTP/3 (QUIC).
- **Warum:** HTTP/2 ermoeglicht paralleles Laden vieler Ressourcen ueber eine Verbindung. HTTP/3 ist noch schneller bei instabilen Verbindungen.
- **Test:** DevTools > Network > Protocol-Spalte pruefen (h2 oder h3).

### PERF-025 — Resource Hints (Prefetch)
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Wahrscheinlich besuchte naechste Seiten werden per `<link rel="prefetch">` vorgeladen.
- **Warum:** Seitenwechsel fuehlen sich instant an, wenn die naechste Seite schon im Cache ist.
- **Test:** Prefetch-Links in `<head>` pruefen.

### PERF-026 — Lighthouse Performance Score >= 90
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Google Lighthouse Performance Score ist >= 90 (auf Mobile).
- **Warum:** Lighthouse fasst alle Performance-Metriken zusammen. Score >= 90 = "Gut".
- **Test:** Lighthouse in Chrome DevTools oder PageSpeed Insights ausfuehren.

### PERF-027 — Lazy Loading fuer Iframes
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Eingebettete Iframes (YouTube, Maps) haben `loading="lazy"`.
- **Warum:** Iframes laden ihre gesamte Seite — YouTube-Embed allein sind 500KB+.
- **Test:** `<iframe>` Tags auf `loading="lazy"` pruefen.

### PERF-028 — Variable Fonts statt Multiple Weights
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Statt mehrerer Font-Dateien (Regular, Bold, Italic) wird eine Variable Font Datei verwendet.
- **Warum:** Eine Variable Font spart 50-80% Dateigroesse bei mehreren Schnitten.
- **Test:** Font-Requests auf Variable Font Format pruefen.

### PERF-029 — Third-Party Script Audit
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Alle Third-Party Scripts sind dokumentiert und auf Performance-Impact geprueft.
- **Warum:** Drittanbieter-Scripts (Analytics, Chat-Widgets, Ads) sind oft der groesste Performance-Blocker.
- **Test:** Netzwerk-Tab auf Third-Party-Requests filtern. Lighthouse > Third-Party Summary.

### PERF-030 — Performance Budget definiert
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Ein Performance Budget ist definiert und wird ueberwacht (z.B. Total Page Weight < 1.5MB, JS < 200KB, Bilder < 500KB).
- **Warum:** Ohne Budget schleichen sich Performance-Regressionen ein. Ein Budget ist ein Vertrag mit den Nutzern.
- **Test:** performance.json oder Build-Konfiguration auf Budget-Definitionen pruefen.
