# Modul 17: Animation & Bewegung

> prefers-reduced-motion, GPU-Animationen, Sinnhaftigkeit, Dauer, Performance.
> 14 Checkpoints | Kategorie: Design

---

## MUST-Checks (Release-Blocker)

### ANIM-001 — prefers-reduced-motion respektiert
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** `@media (prefers-reduced-motion: reduce)` ist implementiert und deaktiviert oder reduziert ALLE Animationen, Transitions und Auto-Play-Medien.
- **Warum:** Menschen mit vestibulaearen Stoerungen (Gleichgewichtsorgans-Probleme, Migraine) koennen durch Animationen Schwindel, Uebelkeit und Anfaelle erleben. WCAG 2.3.3 (Level AAA, aber faktisch Standard). Ca. 35% der Erwachsenen ueber 40 haben vestibulaere Probleme. macOS/iOS/Windows/Android bieten alle diese Einstellung.
- **Test:** Betriebssystem-Einstellung "Bewegung reduzieren" / "Animationen reduzieren" aktivieren. ALLE Animationen muessen stoppen oder drastisch reduziert sein.
- **Fehler vermeiden:** Nicht nur `transition: none` — auch `animation: none`, `scroll-behavior: auto` und Auto-Play-Videos beachten.

### ANIM-002 — Kein automatisches Abspielen mit Ton
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Kein Audio oder Video startet automatisch mit Ton. Auto-Play ist nur erlaubt, wenn stumm (`muted`) UND kuerzer als 5 Sekunden.
- **Warum:** WCAG 1.4.2 (Level A). Automatischer Ton stoert Screen Reader, erschreckt Nutzer und fuehrt in der Oeffentlichkeit zu Peinlichkeiten. Browser blockieren Auto-Play mit Ton zunehmend.
- **Test:** Seite laden — startet Audio/Video automatisch? `autoplay`-Attribut ohne `muted` pruefen.

### ANIM-003 — Keine blinkenden Inhalte (> 3 Blitze/Sek)
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Kein Element blinkt oder blitzt mehr als 3 Mal pro Sekunde.
- **Warum:** WCAG 2.3.1 (Level A) — Blinkende Inhalte koennen epileptische Anfaelle ausloesen. Dies ist eine der wenigen WCAG-Anforderungen, die direkt die Gesundheit betrifft.
- **Test:** Alle Animationen auf Blink-Frequenz pruefen. Kein `animation` mit schnellem Farbwechsel.

### ANIM-004 — Bewegte Inhalte pausierbar
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Karussells, Auto-Slider, Ticker und Marquee-Elemente haben einen sichtbaren Pause-/Stop-Button.
- **Warum:** WCAG 2.2.2 (Level A). Sich automatisch bewegende Inhalte, die laenger als 5 Sekunden laufen, MUESSEN pausierbar sein. Nutzer koennen sich nicht konzentrieren, wenn sich staendig etwas bewegt.
- **Test:** Automatisch wechselnde Inhalte auf Pause-Mechanismus pruefen.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### ANIM-005 — Animationen haben einen Zweck
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Jede Animation erfuellt einen erkennbaren Zweck: Aufmerksamkeit lenken, Zustandswechsel verdeutlichen, raeumliche Orientierung geben oder Wartezeit ueberbruecken.
- **Warum:** Dekorative Animationen ohne Funktion lenken ab und erhoehen die kognitive Last. "Animation um der Animation willen" wirkt amateurhaft.
- **Test:** Fuer jede Animation fragen: "Was waere anders ohne diese Animation?" Wenn die Antwort "nichts" ist → Animation entfernen.

### ANIM-006 — Animationsdauer angemessen (200-500ms)
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Micro-Interactions (Button-Hover, Toggle, Dropdown) dauern 200-300ms. Seitentransitionen 300-500ms. Nichts ueber 1000ms.
- **Warum:** Animationen unter 100ms werden nicht wahrgenommen (nutzlos). Ueber 500ms fuehlen sich traege an. Nielsen Norman Group: 200-300ms ist der Sweet Spot fuer UI-Animationen.
- **Test:** Animation-Dauer in DevTools > Performance oder CSS pruefen.

### ANIM-007 — GPU-optimierte Animationen
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Animationen verwenden `transform` und `opacity` statt `width`, `height`, `top`, `left`, `margin` oder `padding`.
- **Warum:** `transform` und `opacity` werden vom GPU gerendert (Compositing Layer) — keine Layout-Neuberechnung noetig. Animationen auf `width`/`height`/`top`/`left` loesen Layout Reflows aus und ruckeln auf Mobile-Geraeten.
- **Test:** CSS-Animationen auf animierte Properties pruefen. `will-change: transform` bei komplexen Animationen.

### ANIM-008 — Keine Parallax-Effekte ohne Reduced-Motion-Fallback
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Parallax-Scroll-Effekte respektieren `prefers-reduced-motion` und sind bei aktivierter Einstellung vollstaendig deaktiviert.
- **Warum:** Parallax ist einer der haeufigsten Ausloeser fuer Motion Sickness. Viele Menschen mit vestibulaearen Stoerungen meiden Websites mit Parallax.
- **Test:** Parallax-Effekte bei `prefers-reduced-motion: reduce` pruefen — muss komplett deaktiviert sein.

### ANIM-009 — Smooth Scrolling respektiert System-Einstellung
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** `scroll-behavior: smooth` wird nur gesetzt, wenn `prefers-reduced-motion: no-preference`. Bei `reduce`: `scroll-behavior: auto`.
- **Warum:** Smooth Scrolling kann bei Menschen mit vestibulaearen Stoerungen Unwohlsein ausloesen.
- **Test:** System auf "Bewegung reduzieren" stellen. Anker-Links muessen instant springen, nicht smooth scrollen.

### ANIM-010 — Loading-Animationen minimalisch
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Lade-Animationen (Spinner, Skeleton Screens) sind dezent und verursachen keine grosse Bewegung. Bei `prefers-reduced-motion`: Statischer Text "Wird geladen..." statt Animation.
- **Warum:** Spinner koennen bei langen Ladezeiten visuellen Stress verursachen. Skeleton Screens sind oft die bessere Alternative.
- **Test:** Lade-Zustaende bei `prefers-reduced-motion: reduce` pruefen.

---

## COULD-Checks (Exzellenz)

### ANIM-011 — Scroll-getriggerte Animationen maessig eingesetzt
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Scroll-Animationen (Fade-In, Slide-In) werden sparsam eingesetzt: maximal 1 Animation pro Viewport-Hoehe. Nicht jedes Element muss "einlaufen".
- **Warum:** Zu viele Scroll-Animationen fuehlen sich wie eine PowerPoint-Praesentation an. Sie verlangsamen das Scannen und lenken vom Inhalt ab.
- **Test:** Seite durchscrollen — ist die Menge an Animationen angemessen oder ueberladen?

### ANIM-012 — Konsistentes Easing
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Alle Animationen verwenden konsistente Easing-Funktionen (z.B. einheitlich `cubic-bezier(0.4, 0, 0.2, 1)` fuer Standard-Transitions).
- **Warum:** Inkonsistentes Easing (mal linear, mal ease-in, mal bounce) wirkt unruhig und unpoliert.
- **Test:** CSS-Animationen auf einheitliche Easing-Funktionen pruefen.

### ANIM-013 — Stagger-Animationen fuer Listen
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Listenelemente animieren zeitlich versetzt (Stagger) statt alle gleichzeitig.
- **Warum:** Stagger-Effekte leiten den Blick und vermitteln Reihenfolge. Gleichzeitiges Einblenden von 10 Karten wirkt abrupt.
- **Test:** Listenansichten auf Stagger-Animation pruefen.

### ANIM-014 — Accessibility-Test fuer Animationen
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Animationen wurden mit echten Nutzern oder automatisierten Tools auf Zugaenglichkeit getestet. Kein Screen Reader wird durch Animationen verwirrt.
- **Warum:** Automatisierte Tests fangen nicht alles — manuelles Testen mit Screen Reader und `prefers-reduced-motion` deckt Probleme auf.
- **Test:** Seite mit NVDA/VoiceOver testen. Animationen mit `prefers-reduced-motion` testen.
