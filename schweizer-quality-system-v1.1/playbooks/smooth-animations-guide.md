# Smooth Animations Guide
## Wissenschaftlich fundierte Animation Best Practices

---

## 1. DIE PHYSIK-GRUNDREGEL

**Nichts in der Natur bewegt sich linear.**

Lineare Animationen fühlen sich robotisch an, weil sie gegen unsere Wahrnehmung von physikalischer Bewegung verstossen.

```css
/* ❌ Robotisch */
transition: all 0.3s linear;

/* ✅ Natürlich */
transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
```

---

## 2. EASING-FUNKTIONEN — WANN WELCHE

### Standard Easings (Material Design validated)

| Easing | Bezier | Anwendung |
|--------|--------|-----------|
| **Ease-Out** | `(0, 0, 0.2, 1)` | Einblenden, Erscheinen — Element "landet" |
| **Ease-In** | `(0.4, 0, 1, 1)` | Ausblenden, Verschwinden — Element "startet" |
| **Ease-In-Out** | `(0.4, 0, 0.2, 1)` | On-Screen Bewegung — Element bleibt sichtbar |
| **Sharp** | `(0.4, 0, 0.6, 1)` | Schnelle Zustandswechsel |

### Die Faustregel

```
EINGANG  → Ease-Out  (schneller Start, sanftes Ende)
AUSGANG  → Ease-In   (sanfter Start, schnelles Ende)  
BEWEGUNG → Ease-In-Out (sanft-schnell-sanft)
```

**Warum:** Nutzer fokussieren auf das Ziel einer Animation, nicht den Start. Ease-Out gibt dem Ziel mehr visuelle Zeit.

---

## 3. TIMING — DIE PSYCHOLOGIE

### Validated Durations

| Aktion | Dauer | Begründung |
|--------|-------|------------|
| Micro-Interactions | 100-150ms | Unter Wahrnehmungsschwelle für "Verzögerung" |
| Hover/Focus States | 150-200ms | Schnell genug für Responsivität |
| Einblendungen | 200-300ms | Komplex genug um wahrgenommen zu werden |
| Ausblendungen | 150-200ms | Kürzer, da weniger wichtig |
| Komplexe Übergänge | 300-500ms | Page Transitions, Modals |
| Emphasis/Attention | 500-800ms | Bewusst langsam für Fokus |

### Die 100ms-Grenze

Unter 100ms: Wird als "instant" wahrgenommen
100-300ms: Wird als "schnell" wahrgenommen  
300-1000ms: Wird bewusst wahrgenommen
Über 1000ms: Fühlt sich langsam an

**Forschung:** Card et al. (1991) — "The Psychology of Human-Computer Interaction"

---

## 4. GPU-BESCHLEUNIGTE PROPERTIES

### Composite-Only (Smooth ✅)

Diese Properties triggern KEINEN Layout/Paint:

```css
/* ✅ Immer smooth — läuft auf GPU */
transform: translate(), scale(), rotate(), skew()
opacity: 0-1
filter: blur(), brightness() /* Vorsicht: kann teuer sein */
```

### Layout-Trigger (Janky ⚠️)

Diese Properties verursachen Reflow:

```css
/* ❌ Vermeiden für Animationen */
width, height
margin, padding
top, left, right, bottom
font-size
border-width
```

### Die Umschreib-Technik

```css
/* ❌ Janky — triggert Layout */
.element {
  left: 0;
  transition: left 0.3s;
}
.element.moved {
  left: 100px;
}

/* ✅ Smooth — GPU only */
.element {
  transform: translateX(0);
  transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
.element.moved {
  transform: translateX(100px);
}
```

---

## 5. WILL-CHANGE — RICHTIG EINSETZEN

### Das Problem

`will-change` erstellt einen neuen Compositor Layer → kostet Memory.

```css
/* ❌ Ressourcen-Verschwendung */
* {
  will-change: transform;
}

/* ❌ Permanent aktiv */
.button {
  will-change: transform;
}

/* ✅ Nur bei Bedarf */
.button:hover {
  will-change: transform;
}

/* ✅ Oder via JS vor Animation */
element.style.willChange = 'transform';
// Nach Animation:
element.style.willChange = 'auto';
```

### Wann sinnvoll

- Komplexe Animationen die ruckeln
- Elemente die definitiv animiert werden
- Nach Performance-Profiling als gezielte Optimierung

---

## 6. SCROLL-ANIMATIONS

### Scroll-Linked (Modern CSS)

```css
@keyframes fade-in {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

.reveal {
  animation: fade-in linear;
  animation-timeline: view();
  animation-range: entry 0% entry 100%;
}
```

### Intersection Observer (Breitere Unterstützung)

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target); // Einmalig
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
```

```css
.reveal {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}

.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}
```

---

## 7. STAGGER-PATTERN

### Für Listen und Grids

```css
.list-item {
  opacity: 0;
  transform: translateY(10px);
  transition: opacity 0.3s ease-out, transform 0.3s ease-out;
}

.list-item.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Stagger via custom property */
.list-item:nth-child(1) { transition-delay: calc(0 * 50ms); }
.list-item:nth-child(2) { transition-delay: calc(1 * 50ms); }
.list-item:nth-child(3) { transition-delay: calc(2 * 50ms); }
/* ... */
```

### Dynamisch via JS

```javascript
items.forEach((item, index) => {
  item.style.transitionDelay = `${index * 50}ms`;
});
```

### Die Timing-Regel

- **50ms Delay:** Schnell, subtil
- **100ms Delay:** Deutlich wahrnehmbar
- **Max 10 Items:** Danach wird's zu lang

---

## 8. REDUCED MOTION

### Pflicht für Accessibility

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

### Besserer Ansatz — Subtile Alternative

```css
.element {
  transition: transform 0.3s ease-out, opacity 0.3s ease-out;
}

@media (prefers-reduced-motion: reduce) {
  .element {
    /* Keine Bewegung, aber Opacity bleibt */
    transition: opacity 0.2s ease-out;
    transform: none !important;
  }
}
```

**Fakt:** ~30% der Nutzer haben Motion Sensitivity aktiviert (iOS Analytics).

---

## 9. VIEW TRANSITIONS API (Modern)

### Für Page Transitions

```javascript
// Simpelste Form
document.startViewTransition(() => {
  // DOM-Änderungen hier
  updateContent();
});
```

```css
/* Customize die Transition */
::view-transition-old(root) {
  animation: fade-out 0.2s ease-in;
}

::view-transition-new(root) {
  animation: fade-in 0.3s ease-out;
}
```

### Für Element-Morphing

```css
.card {
  view-transition-name: card-1;
}
```

---

## 10. PERFORMANCE-CHECKLISTE

### Vor Launch prüfen

- [ ] Alle Animationen nutzen nur `transform`/`opacity`
- [ ] Keine Animation über 500ms (ausser bewusst)
- [ ] Stagger-Delays unter 500ms total
- [ ] `prefers-reduced-motion` implementiert
- [ ] Kein `will-change` auf mehr als 5 Elementen gleichzeitig
- [ ] 60fps in Chrome DevTools Performance Tab bestätigt

### Debug-Tools

```javascript
// Frame-Drops sichtbar machen
const fps = new class {
  constructor() {
    this.frames = 0;
    this.lastTime = performance.now();
    this.measure();
  }
  measure() {
    this.frames++;
    const now = performance.now();
    if (now - this.lastTime >= 1000) {
      console.log(`FPS: ${this.frames}`);
      this.frames = 0;
      this.lastTime = now;
    }
    requestAnimationFrame(() => this.measure());
  }
}
```

---

## QUICK REFERENCE

### Copy-Paste Easings

```css
:root {
  /* Material Design Standard */
  --ease-standard: cubic-bezier(0.4, 0, 0.2, 1);
  --ease-decelerate: cubic-bezier(0, 0, 0.2, 1);
  --ease-accelerate: cubic-bezier(0.4, 0, 1, 1);
  
  /* Bouncy / Playful */
  --ease-bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55);
  --ease-back: cubic-bezier(0.34, 1.56, 0.64, 1);
  
  /* Smooth / Elegant */
  --ease-smooth: cubic-bezier(0.45, 0, 0.55, 1);
}
```

### Standard Transition

```css
.interactive {
  transition: 
    transform 0.2s var(--ease-standard),
    opacity 0.2s var(--ease-standard),
    box-shadow 0.2s var(--ease-standard);
}
```

---

## QUELLEN

1. **Material Design Motion:** material.io/design/motion
2. **Apple HIG — Motion:** developer.apple.com/design/human-interface-guidelines/motion
3. **The Illusion of Life:** Disney's 12 Principles (adapted for UI)
4. **RAIL Model:** web.dev/rail
5. **CSS Triggers:** csstriggers.com (Layout/Paint/Composite Reference)

---

*Ergänzung zur Smooth Experience Checkliste v1.0*
