# A11y Smoke Test (5–10 Minuten)

**Datum:** YYYY-MM-DD  
**Build/URL:**  
**Tester:**  

## 1) Keyboard-Only
- [ ] Skip-Link erscheint bei Focus und springt korrekt zu `#main`
- [ ] Fokus-Reihenfolge ist logisch (Header → Nav → Content → Footer)
- [ ] Fokus ist immer sichtbar (mind. 3px Outline)
- [ ] Kein Fokus-Fang / keine „Dead Ends“

### Navigation & Menüs
- [ ] Nav-Items sind per Tab erreichbar
- [ ] Aktiver Nav-State ist erkennbar (z. B. `aria-current="page"`)

### Interaktive Komponenten
- [ ] Dropdown/Modal: ESC schliesst
- [ ] Modal: Focus Trap funktioniert
- [ ] Modal: Fokus wird nach Close sauber zurückgegeben

## 2) Forms
- [ ] Jedes Feld hat ein sichtbares Label (nicht nur Placeholder)
- [ ] `autocomplete` gesetzt (wo sinnvoll)
- [ ] Fehler: klare Meldung + per Screenreader erreichbar (`aria-describedby`)
- [ ] Pflichtfelder sauber markiert

## 3) Kontrast & Nicht-nur-Farbe
- [ ] Body Text mindestens 4.5:1
- [ ] UI Komponenten (Buttons/Inputs) mindestens 3:1
- [ ] Links nicht nur durch Farbe unterscheidbar

## 4) Reduced Motion
- [ ] `prefers-reduced-motion` aktiv: keine zwingenden Bewegungen
- [ ] Alternative: Opacity-Transitions ok, keine Translation/Parallax

## 5) Screenreader Mini-Check (optional, 3 Minuten)
**VoiceOver (Mac/iOS) oder NVDA (Windows):**
- [ ] Seiten-Titel wird sinnvoll angekündigt
- [ ] Landmark-Navigation: Header/Nav/Main/Footer vorhanden
- [ ] Form-Felder werden mit Label + Error (falls vorhanden) angekündigt

## Ergebnis
- Status: PASS / PASS mit Findings / FAIL
- Findings (kurz):
  - 
