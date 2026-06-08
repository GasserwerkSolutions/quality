# Modul 08: Formulare & Interaktion

> Labels, Validierung, Fehlermeldungen, Autofill, Barrierefreiheit.
> 22 Checkpoints | Kategorie: Interaction

---

## MUST-Checks (Release-Blocker)

### FORM-001 — Jedes Feld hat ein Label
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Jedes `<input>`, `<select>`, `<textarea>` hat ein zugeordnetes `<label for="id">` oder `aria-label`/`aria-labelledby`.
- **Warum:** Screen Reader lesen Labels vor — ohne Label wissen blinde Nutzer nicht, was einzugeben ist. WCAG 1.3.1, 3.3.2 (Level A).
- **Test:** Alle Formularfelder auf zugeordnetes Label pruefen. Klick auf Label muss Feld fokussieren.
- **Fehler vermeiden:** `placeholder` ist KEIN Ersatz fuer Labels — er verschwindet bei Eingabe.

### FORM-002 — Pflichtfelder gekennzeichnet
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Pflichtfelder sind visuell UND programmatisch gekennzeichnet (`required`-Attribut + visueller Indikator wie *).
- **Warum:** Nutzer muessen VOR dem Ausfuellen wissen, welche Felder Pflicht sind. WCAG 3.3.2 (Level A).
- **Test:** Formulare auf `required`-Attribut und visuellen Pflicht-Indikator pruefen.

### FORM-003 — Fehlermeldungen beschreibend
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Fehlermeldungen identifizieren das Feld, beschreiben den Fehler und schlagen eine Loesung vor (z.B. "Bitte geben Sie eine gueltige E-Mail-Adresse ein").
- **Warum:** "Fehler im Formular" ist nicht hilfreich. Nutzer brauchen spezifische Anweisungen. WCAG 3.3.1, 3.3.3 (Level A/AA).
- **Test:** Formular mit Fehlern absenden und Fehlermeldungen auf Spezifitaet pruefen.

### FORM-004 — Fehler visuell und nicht nur farblich
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Fehler werden nicht nur durch Farbe (rot) angezeigt, sondern auch durch Text, Icon oder Rahmen-Aenderung.
- **Warum:** Farbenblinde Nutzer koennen "roten Rahmen" nicht von normalem Rahmen unterscheiden. WCAG 1.4.1.
- **Test:** Fehlerzustand in Graustufen betrachten — Fehler muss noch erkennbar sein.

### FORM-005 — Korrekte Input-Types
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** `type="email"` fuer E-Mail, `type="tel"` fuer Telefon, `type="url"` fuer URLs, `type="number"` fuer Zahlen.
- **Warum:** Korrekte Input-Types zeigen die passende Bildschirmtastatur auf Mobilgeraeten und ermoeglichen Browser-Validierung.
- **Test:** Formularfelder auf semantisch korrekte Input-Types pruefen.

### FORM-006 — Formular-Absende-Bestaetigung
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Nach erfolgreichem Absenden erhaelt der Nutzer eine sichtbare Bestaetigung (Erfolgsmeldung, Weiterleitung).
- **Warum:** Ohne Feedback wissen Nutzer nicht, ob ihr Formular gesendet wurde, und senden es erneut.
- **Test:** Formular absenden und auf Bestaetigung pruefen. Bestaetigung muss von Screen Readern erkannt werden.

### FORM-007 — Server-seitige Validierung
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Alle Formulardaten werden serverseitig validiert. Client-Validierung ist nur UX-Ergaenzung.
- **Warum:** Client-Validierung kann per DevTools umgangen werden. Der Server ist die letzte Verteidigungslinie.
- **Test:** Formular mit deaktiviertem JavaScript absenden — Server muss Fehler abfangen.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### FORM-008 — Inline-Validierung
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Felder werden inline validiert (bei Verlassen des Feldes oder waehrend der Eingabe), nicht erst beim Absenden.
- **Warum:** Sofortiges Feedback reduziert Fehler und Frust. Nutzer muessen nicht das ganze Formular nochmal durchgehen.
- **Test:** Feld ausfuellen und verlassen — Fehler sollte sofort angezeigt werden.

### FORM-009 — Autofill/Autocomplete unterstuetzt
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Formularfelder nutzen korrekte `autocomplete`-Attribute (z.B. `autocomplete="name"`, `autocomplete="email"`, `autocomplete="tel"`).
- **Warum:** Browser koennen gespeicherte Daten automatisch einfuellen — spart 30-50% Ausfuellzeit. WCAG 1.3.5 (Level AA).
- **Test:** Formular mit gespeicherten Browserdaten testen. Felder auf `autocomplete`-Attribut pruefen.

### FORM-010 — Fehler-Zusammenfassung am Formularbeginn
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Bei Absende-Fehlern erscheint eine Zusammenfassung aller Fehler am Formularbeginn mit Sprunglinks zu den Feldern.
- **Warum:** Besonders bei langen Formularen hilft eine Uebersicht, alle Fehler zu finden. Screen Reader profitieren von der zentralen Stelle.
- **Test:** Formular mit mehreren Fehlern absenden und Fehler-Zusammenfassung pruefen.

### FORM-011 — Fieldset/Legend fuer Gruppen
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Zusammengehoerige Felder (z.B. Adresse, Radio-Buttons) sind mit `<fieldset>` und `<legend>` gruppiert.
- **Warum:** Screen Reader lesen die Legend als Kontext fuer die Gruppe vor. Ohne Fieldset fehlt die logische Gruppierung.
- **Test:** Formulargruppen auf `<fieldset>` und `<legend>` pruefen.

### FORM-012 — Maximale Formularlaenge beachten
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Formulare haben maximal 5-7 sichtbare Felder. Laengere Formulare nutzen mehrstufige Wizard-Ansaetze.
- **Warum:** Jedes zusaetzliche Feld reduziert die Conversion-Rate um ca. 10%.
- **Test:** Anzahl sichtbarer Felder zaehlen. Bei > 7 Feldern: Mehrstufiger Ansatz empfohlen.

### FORM-013 — Eingabe-Einschraenkungen kommuniziert
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Formatvorgaben (z.B. "Telefon: +49 123 456789") werden VOR der Eingabe angezeigt, nicht erst als Fehler.
- **Warum:** Proaktive Formathinweise verhindern Fehler. WCAG 3.3.2 (Level A).
- **Test:** Felder mit Einschraenkungen auf sichtbare Hinweise pruefen.

### FORM-014 — Kein Datenverlust bei Fehlern
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Bei Validierungsfehlern bleiben alle eingegebenen Daten erhalten (kein Formular-Reset).
- **Warum:** Nutzer, die ein langes Formular erneut ausfuellen muessen, brechen ab.
- **Test:** Formular mit Fehlern absenden — alle korrekten Eingaben muessen erhalten bleiben.

### FORM-015 — Honeypot statt CAPTCHA
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Spam-Schutz wird per Honeypot-Feld (unsichtbares Feld, das Bots ausfuellen) implementiert statt sichtbarem CAPTCHA.
- **Warum:** CAPTCHAs sind fuer alle Nutzer laestig und fuer blinde Nutzer ein Barriere-Problem. Honeypots sind unsichtbar fuer echte Nutzer.
- **Test:** Formulare auf versteckte Honeypot-Felder pruefen. CAPTCHA nur als Fallback.

---

## COULD-Checks (Exzellenz)

### FORM-016 — Progress-Indikator bei mehrstufigen Formularen
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Mehrstufige Formulare zeigen Fortschritt an (Schrittanzeige, Progress-Bar).
- **Warum:** Nutzer wollen wissen, wie viel noch kommt. Transparenz reduziert Abbruchraten.
- **Test:** Mehrstufige Formulare auf Fortschrittsanzeige pruefen.

### FORM-017 — Speichern-und-Spaeter-Fortsetzen
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Laengere Formulare bieten eine "Zwischenspeichern"-Funktion (LocalStorage oder Server-Draft).
- **Warum:** Nutzer, die unterbrochen werden, verlieren sonst alle Eingaben.
- **Test:** Formular teilweise ausfuellen, Seite neu laden — Daten sollten erhalten sein.

### FORM-018 — Undo fuer Aktionen
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Destruktive Aktionen (Loeschen, Absenden) haben eine Undo-Moeglichkeit oder Bestaetigung.
- **Warum:** WCAG 3.3.4 (Level AA) — Fehlerverhinderung bei rechtlichen/finanziellen Aktionen.
- **Test:** Destruktive Aktionen auf Bestaetigung/Undo pruefen.

### FORM-019 — Smart Defaults
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Formularfelder haben sinnvolle Standardwerte, wo moeglich (z.B. Land "Deutschland" fuer DE-Websites).
- **Warum:** Reduziert den Ausfuellaufwand und die Fehlerrate.
- **Test:** Formulare auf vorausgefuellte Standardwerte pruefen.

### FORM-020 — Passwort-Sichtbarkeit umschaltbar
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Passwortfelder haben einen "Anzeigen/Verbergen"-Toggle.
- **Warum:** Nutzer auf Mobilgeraeten vertippen sich haeufig bei verdeckter Eingabe.
- **Test:** Passwortfelder auf Toggle-Funktion pruefen.

### FORM-021 — Touch-freundliche Datumseingabe
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Datumsfelder verwenden `type="date"` oder einen Touch-freundlichen Datepicker.
- **Warum:** Der native Date-Picker ist auf Mobilgeraeten die beste Eingabemethode.
- **Test:** Datumsfelder auf korrekten Input-Type oder zugaenglichen Datepicker pruefen.

### FORM-022 — Formular-Analyse und Optimierung
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Formular-Ausfuellverhalten wird (DSGVO-konform) analysiert: Abbruchfelder, Ausfuelldauer, Fehlerrate.
- **Warum:** Datengetriebene Optimierung findet die Felder, an denen Nutzer abbrechen.
- **Test:** Analytics-Integration fuer Formular-Events pruefen.
