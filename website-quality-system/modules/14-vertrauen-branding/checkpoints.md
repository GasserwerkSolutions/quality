# Modul 14: Vertrauen & Branding

> Favicon, Kontaktdaten, Konsistenz, Social Proof, SSL-Indikator, professionelle Darstellung.
> 18 Checkpoints | Kategorie: Brand

---

## MUST-Checks (Release-Blocker)

### TRUST-001 — Favicon vorhanden
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Ein Favicon ist als `<link rel="icon">` im `<head>` eingebunden. Mindestens als `.ico` (16x16, 32x32) oder `.svg`.
- **Warum:** Ohne Favicon zeigt der Browser ein generisches Icon im Tab — das wirkt unprofessionell und erschwert die Tab-Identifikation. Lesezeichen ohne Favicon sind schwer wiederzufinden.
- **Test:** Browser-Tab auf Favicon pruefen. `<link rel="icon">` im `<head>` vorhanden?

### TRUST-002 — Apple Touch Icon
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** `<link rel="apple-touch-icon" sizes="180x180" href="...">` ist vorhanden.
- **Warum:** Wenn ein iOS-Nutzer die Website als Lesezeichen auf dem Home-Screen speichert, wird das Apple Touch Icon angezeigt. Ohne Icon: generischer Screenshot — sieht unprofessionell aus.
- **Test:** Apple-Touch-Icon-Link im `<head>` pruefen.

### TRUST-003 — Firmenname im Seitentitel
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Der Firmenname erscheint im `<title>` jeder Seite (typischerweise am Ende: "Seitentitel | Firmenname").
- **Warum:** Der Firmenname im Titel staerkt die Markenwiedererkennung in Suchergebnissen und Browser-Tabs. Nutzer erkennen die Marke auch in einer langen Tab-Leiste.
- **Test:** Title-Tags aller Seiten auf Firmennamen pruefen.

### TRUST-004 — Professionelle E-Mail-Adresse
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Kontakt-E-Mail-Adresse nutzt die eigene Domain (z.B. info@firmenname.de), nicht @gmail.com, @gmx.de oder @yahoo.de.
- **Warum:** Eine E-Mail-Adresse bei einem Freemailer wirkt unserioes fuer ein Unternehmen. Es signalisiert: "Wir haben kein richtiges Setup." Ausnahme: Freiberufler/Einzelpersonen am Anfang.
- **Test:** Alle sichtbaren E-Mail-Adressen auf eigene Domain pruefen.

### TRUST-005 — Kein defekter visueller Eindruck
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Keine sichtbar kaputten Elemente: fehlende Bilder (Broken Image Icons), ueberlappende Texte, abgeschnittene Inhalte, falsche Schriften, horizontaler Scroll.
- **Warum:** Visuelle Defekte sind der schnellste Weg, Vertrauen zu verlieren. Nutzer schliessen von der Website auf die Qualitaet des Unternehmens.
- **Test:** Alle Seiten auf Desktop (1920px) und Mobile (375px) visuell pruefen. Keine "Broken Image" Icons? Keine Ueberlappungen?

### TRUST-006 — Aktuelles Copyright-Jahr
- **Prioritaet:** MUST | **Schwere:** Mittel
- **Pruefung:** Copyright-Hinweis im Footer zeigt das aktuelle Jahr (oder "2020-2026" als Zeitraum). Nicht "© 2019".
- **Warum:** Ein veraltetes Copyright-Jahr suggeriert, dass die Website seit Jahren nicht gepflegt wird. Nutzer fragen sich: "Existiert das Unternehmen noch?"
- **Test:** Footer auf Copyright-Jahr pruefen. Muss aktuelles Jahr enthalten.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### TRUST-007 — Physische Adresse sichtbar
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Die physische Geschaeftsadresse ist sichtbar (Footer, Kontaktseite oder Header). Idealerweise mit Google-Maps-Einbindung oder Link zu Maps.
- **Warum:** Eine physische Adresse signalisiert Existenz und Erreichbarkeit. Fuer lokale Unternehmen ist sie der wichtigste Vertrauensfaktor. Google My Business und Local SEO basieren auf der Adresse.
- **Test:** Adresse auf der Website sichtbar? Maps-Integration vorhanden?

### TRUST-008 — SSL/HTTPS visuell erkennbar
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Die Website laeuft auf HTTPS und der Browser zeigt das Schloss-Symbol. Keine Mixed-Content-Warnungen (HTTP-Ressourcen auf HTTPS-Seite).
- **Warum:** Browser markieren HTTP-Seiten als "Nicht sicher". Das Schloss-Symbol ist fuer 82% der Nutzer ein Vertrauenssignal (GlobalSign-Studie).
- **Test:** HTTPS pruefen. DevTools > Console auf "Mixed Content" Warnungen pruefen.

### TRUST-009 — Konsistentes Farbschema
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Die Website verwendet ein konsistentes Farbschema mit 2-4 Hauptfarben, die sich durch alle Seiten ziehen. Primaerfarbe, Sekundaerfarbe, Akzentfarbe und Neutrale.
- **Warum:** Konsistente Farben staerken die Markenidentitaet und wirken professionell. Zufaellig wechselnde Farben verwirren und wirken amateurhaft.
- **Test:** Farbpalette ueber alle Seiten pruefen. Buttons, Links, Ueberschriften konsistent?

### TRUST-010 — Logo im Header, verlinkt zur Startseite
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Das Firmenlogo ist oben links (Standard-Position) im Header und verlinkt zur Startseite. Link hat `aria-label="Zur Startseite"` oder den Firmennamen als alt-Text.
- **Warum:** 89% der Nutzer erwarten, dass ein Klick auf das Logo zur Startseite fuehrt (UX-Konvention). Die Position oben links wird zuerst wahrgenommen (F-Pattern).
- **Test:** Logo auf Link zur Startseite pruefen. alt-Text oder aria-label vorhanden?

### TRUST-011 — Oeffnungszeiten sichtbar (lokale Unternehmen)
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Lokale Unternehmen zeigen ihre Oeffnungszeiten auf der Website (Kontaktseite, Footer oder Sidebar).
- **Warum:** Oeffnungszeiten sind die am haeufigsten gesuchte Information fuer lokale Unternehmen. Google uebernimmt sie in den Knowledge Panel.
- **Test:** Oeffnungszeiten sichtbar? Im JSON-LD Schema als `openingHoursSpecification` hinterlegt?

### TRUST-012 — Team-/Inhabervorstellung
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Die Website zeigt den Inhaber, das Team oder die Ansprechpartner mit echten Fotos und Namen.
- **Warum:** Echte Gesichter schaffen Vertrauen. "Hinter dieser Website steht ein echter Mensch." Besonders fuer Dienstleister (Aerzte, Anwaelte, Handwerker) ist das persoenliche Element entscheidend.
- **Test:** Ueber-uns/Team-Seite auf echte Fotos und Namen pruefen.

### TRUST-013 — Einheitliche Bildsprache
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Bilder auf der Website haben einen einheitlichen Stil: gleiche Farbtemperatur, aehnlicher Bildaufbau, konsistenter Filter/Look.
- **Warum:** Gemischte Bildstile (Stock-Foto neben Handy-Foto neben Clipart) wirken amateurhaft. Visuelle Konsistenz = Professionalitaet.
- **Test:** Alle Bilder visuell vergleichen — konsistenter Stil?

---

## COULD-Checks (Exzellenz)

### TRUST-014 — Zertifikate und Guetesiegel
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Relevante Zertifikate, Auszeichnungen oder Guetesiegel werden angezeigt (Meisterbrief, TUeV, ISO, Branchenverband, Google-Bewertung).
- **Warum:** Externe Validierung ist der staerkste Vertrauensaufbau. Ein TUeV-Siegel oder eine IHK-Mitgliedschaft signalisiert Qualitaet.
- **Test:** Zertifikate/Siegel auf Echtheit und Aktualitaet pruefen.

### TRUST-015 — Google My Business verlinkt
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Fuer lokale Unternehmen: Link zu Google My Business Profil oder Google-Bewertungen auf der Website.
- **Warum:** Google-Bewertungen sind die vertrauenswuerdigste Quelle fuer neue Kunden. Direkte Verlinkung foerdert neue Bewertungen.
- **Test:** Google My Business Link vorhanden? Bewertungen eingebettet?

### TRUST-016 — Social-Media-Profile verlinkt
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Aktive Social-Media-Profile sind im Footer oder Header verlinkt (Icons mit aria-label).
- **Warum:** Social-Media-Praesenz zeigt Aktivitaet und Erreichbarkeit. Aber: Nur aktive Profile verlinken! Ein toter Facebook-Account schadet mehr als er nuetzt.
- **Test:** Social-Media-Links auf funktionierende, aktive Profile pruefen.

### TRUST-017 — Manifest.json / PWA-Basics
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Eine `manifest.json` (Web App Manifest) ist vorhanden mit Name, Icons und Theme-Color.
- **Warum:** Das Manifest ermoeglicht "Zum Startbildschirm hinzufuegen" auf Mobile und definiert die Markenfarbe in der Browser-Toolbar (Chrome Android).
- **Test:** `<link rel="manifest" href="...">` im Head. manifest.json auf Pflichtfelder pruefen.

### TRUST-018 — Konsistente Markenstimme ueber alle Kanaele
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Die Markenstimme (Tone of Voice, visuelle Identitaet) ist konsistent ueber Website, Social Media, E-Mail-Signatur und Printmaterialien.
- **Warum:** Inkonsistente Markenauftritte verwirren Kunden und schwaecken die Wiedererkennung.
- **Test:** Website mit Social-Media-Profilen und ggf. Printmaterial vergleichen.
