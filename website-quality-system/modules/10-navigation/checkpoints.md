# Modul 10: Navigation & Informationsarchitektur

> Hauptnavigation, Breadcrumbs, Footer, Sitemap, Suchfunktion, Mobile-Navigation.
> 18 Checkpoints | Kategorie: Interaction
>
> Quellen: Google Search Central, W3C WAI Navigation Guidelines, NNGroup Research,
> WCAG 2.4 (Navigable), Baymard Institute UX Research

---

## MUST-Checks (Release-Blocker)

### NAV-001 — Hauptnavigation auf jeder Seite konsistent
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Die Hauptnavigation ist auf allen Seiten an derselben Position, in derselben Reihenfolge und mit denselben Labels vorhanden.
- **Warum:** WCAG 3.2.3 (Level AA) — Konsistente Navigation. Nutzer bilden ein mentales Modell der Website. Wechselnde Navigation zerstoert dieses Modell und fuehrt zu Desorientierung, besonders bei Screen-Reader-Nutzern. Eye-Tracking-Studien zeigen: Nutzer suchen Navigation im oberen Bereich und scannen in F-Form.
- **Test:** Mindestens 3 verschiedene Seiten vergleichen: Position, Reihenfolge und Labels der Navigation muessen identisch sein.
- **Fehler vermeiden:** Navigation darf sich auch nicht durch dynamische Inhalte (z.B. Login-Status) in der Reihenfolge verschieben. Neue Items ans Ende, nicht in die Mitte.

### NAV-002 — Navigation in <nav>-Element mit Label
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Die Hauptnavigation ist in einem `<nav>` Element eingeschlossen. Bei mehreren `<nav>` Elementen (Haupt-Nav, Footer-Nav) hat jedes ein `aria-label` (z.B. `aria-label="Hauptnavigation"`, `aria-label="Footer-Navigation"`).
- **Warum:** `<nav>` erzeugt eine Navigation-Landmark, die Screen Reader als Sprungziel anbieten. Ohne Label bei mehreren Navigationen sind diese nicht unterscheidbar. WCAG 1.3.1, 2.4.1.
- **Test:** `<nav>` Elemente zaehlen. Bei > 1: Jedes muss ein eindeutiges `aria-label` haben. Screen-Reader-Test: Landmark-Liste aufrufen und pruefen, ob Navigationen benannt sind.

### NAV-003 — Navigation per Tastatur vollstaendig bedienbar
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Alle Navigations-Elemente (Links, Dropdown-Trigger, Untermenues) sind per Tab erreichbar und per Enter/Space aktivierbar. Dropdowns oeffnen per Enter/Space/Pfeil-nach-unten und schliessen per Escape.
- **Warum:** WCAG 2.1.1 (Level A). Ca. 15-20% der Nutzer verwenden zeitweise oder dauerhaft die Tastatur statt einer Maus. Motorisch eingeschraenkte Nutzer, Power-User und Screen-Reader-Nutzer sind alle auf Tastatur-Navigation angewiesen.
- **Test:** Tab durch die gesamte Navigation. Dropdowns per Tastatur oeffnen und schliessen. Pruefen, dass kein Element uebersprungen wird und keine Tastaturfalle entsteht.

### NAV-004 — Maximal 5-8 Hauptmenue-Punkte
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Die Hauptnavigation enthaelt 5-8 Items. Nicht mehr als 8 Top-Level-Links.
- **Warum:** Millers Gesetz: Menschen koennen ca. 7 ± 2 Informationseinheiten im Kurzzeitgedaechtnis halten. Mehr als 8 Items ueberladen die Navigation und erhoehen die kognitive Last. Auf Mobile fuehren zu viele Items zu Scroll-Problemen im Hamburger-Menue.
- **Test:** Top-Level-Navigationspunkte zaehlen. Bei > 8: Umstrukturierung empfohlen (Gruppierung in Mega-Menue oder Unterseiten).

### NAV-005 — Mobile Navigation vollstaendig zugaenglich
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Auf Mobile (< 768px) ist die Navigation vollstaendig nutzbar — typischerweise als Hamburger-Menue, das per Touch und Tastatur bedienbar ist. Der Hamburger-Button hat ein `aria-label` (z.B. "Menue oeffnen") und `aria-expanded` Attribut.
- **Warum:** Ueber 60% des Web-Traffics kommt von Mobilgeraeten. Eine nicht-funktionierende Mobile-Navigation bedeutet, dass die Mehrheit der Nutzer die Website nicht navigieren kann. Google indexiert die Mobile-Version.
- **Test:** Auf 375px Viewport: Hamburger-Menue muss oeffnen/schliessen, alle Links muessen erreichbar sein. `aria-expanded="true/false"` muss korrekt umschalten. Fokus muss bei Oeffnung in das Menue wandern.
- **Fehler vermeiden:** Hamburger-Icon darf nicht nur ein visuelles Element sein — es muss ein `<button>` sein, kein `<div>` mit Click-Handler.

### NAV-006 — Aktiver Menue-Punkt markiert
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Der aktuelle Navigationspunkt ist visuell hervorgehoben UND hat `aria-current="page"`.
- **Warum:** Nutzer muessen wissen, wo sie sich befinden. Visuell: Unterstreichung, Farbwechsel oder fetter Schriftschnitt. Programmatisch: `aria-current="page"` fuer Screen Reader. WCAG 2.4.8 (Location).
- **Test:** Verschiedene Seiten besuchen und pruefen, ob der zugehoerige Nav-Punkt visuell und per `aria-current` markiert ist.

### NAV-007 — Footer-Navigation mit rechtlichen Links
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Der Footer enthaelt mindestens: Impressum, Datenschutzerklaerung, und optionale weitere Links (Kontakt, AGB, Sitemap). Rechtliche Links muessen von jeder Seite aus erreichbar sein.
- **Warum:** DDG §5 (ehemals TMG §5) und DSGVO erfordern, dass Impressum und Datenschutz von jeder Seite aus "leicht erkennbar, unmittelbar erreichbar und staendig verfuegbar" sind. Der Footer ist der Standard-Ort dafuer.
- **Test:** Footer auf Impressum- und Datenschutz-Links pruefen. Links muessen funktionieren und zu den richtigen Seiten fuehren.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### NAV-008 — Breadcrumb-Navigation vorhanden
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Unterseiten haben eine Breadcrumb-Navigation (z.B. "Startseite > Leistungen > Dachsanierung"). Breadcrumbs verwenden `<nav aria-label="Breadcrumb">` und eine `<ol>` Liste. Der aktuelle Eintrag ist NICHT verlinkt.
- **Warum:** Breadcrumbs zeigen die Position in der Seitenhierarchie und bieten einen schnellen Rueckweg. Google zeigt Breadcrumbs in Suchergebnissen an (wenn per BreadcrumbList Schema markiert). Baymard-Studie: 36% der E-Commerce-Nutzer navigieren per Breadcrumbs.
- **Test:** Unterseiten auf Breadcrumb-Praesenz pruefen. Letztes Element darf kein Link sein. Schema.org `BreadcrumbList` Markup vorhanden? Google Rich Results Test fuer Validierung.

### NAV-009 — Breadcrumbs als Structured Data
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Breadcrumbs sind per JSON-LD als `BreadcrumbList` mit `ListItem`-Eintraegen markiert. Mindestens 2 ListItems. Der Pfad spiegelt die logische Hierarchie wider, nicht die URL-Struktur.
- **Warum:** Google zeigt Breadcrumb-Pfade in Suchergebnissen anstelle der URL an — professioneller und klickfreundlicher. Google Search Central empfiehlt: Breadcrumbs sollen den typischen Nutzerpfad abbilden.
- **Test:** JSON-LD Block auf `@type: "BreadcrumbList"` pruefen. Google Rich Results Test ausfuehren.

### NAV-010 — Beschreibende Link-Texte in Navigation
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Navigationslabels beschreiben klar den Inhalt der Zielseite. Kein "Produkte" fuer eine Seite, die nur Dienstleistungen zeigt. Keine Fachbegriffe, die die Zielgruppe nicht kennt.
- **Warum:** Nutzer entscheiden anhand der Labels, wohin sie klicken. Unklare Labels fuehren zu "Pogo-Sticking" (klicken, zurueck, anderer Link). Klare Labels verbessern sowohl UX als auch SEO (Anchor-Text als Ranking-Signal).
- **Test:** Labels isoliert lesen — versteht ein Erstbesucher, was sich hinter jedem Punkt verbirgt? User-Testing oder Card-Sorting zur Validierung.

### NAV-011 — Keine verwaisten Seiten
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Jede oeffentliche Seite ist ueber mindestens einen internen Link erreichbar (kein "Orphan Content").
- **Warum:** Verwaiste Seiten werden von Google seltener gecrawlt und von Nutzern nie gefunden. Interne Verlinkung verteilt "Link Juice" und hilft beim Ranking.
- **Test:** Sitemap-URLs gegen tatsaechlich verlinkte Seiten abgleichen. Crawl-Tool (Screaming Frog) fuer vollstaendige Analyse.

### NAV-012 — Skip-Link zur Hauptnavigation
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Neben dem Skip-Link zum Hauptinhalt gibt es optional einen Skip-Link zur Navigation ("Zur Navigation springen") — besonders nuetzlich bei langen Seiten.
- **Warum:** Auf Unterseiten mit viel Content vor der Navigation (z.B. One-Pager) muessen Tastaturnutzer sonst durch den gesamten Inhalt tabben.
- **Test:** Tab-Taste druecken und auf zusaetzliche Skip-Links pruefen.

### NAV-013 — Suchfunktion vorhanden (bei > 20 Seiten)
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Websites mit mehr als 20 Seiten bieten eine Suchfunktion an. Suche ist per Tastaturkuerzel (z.B. `/` oder `Ctrl+K`) erreichbar.
- **Warum:** WCAG 2.4.5 (Level AA) — Mehrere Wege zum Auffinden von Inhalten. Manche Nutzer bevorzugen Suche ueber Navigation, besonders bei umfangreichen Websites.
- **Test:** Suchfeld auf Vorhandensein und Funktionalitaet pruefen.

---

## COULD-Checks (Exzellenz)

### NAV-014 — Mega-Menue fuer umfangreiche Sites
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Websites mit > 30 Unterseiten verwenden ein Mega-Menue mit kategorisierten Links statt einfacher Dropdown-Listen.
- **Warum:** Mega-Menues zeigen alle Optionen gleichzeitig und reduzieren die Klick-Tiefe. NNGroup-Forschung zeigt: Mega-Menues verbessern die Auffindbarkeit bei grossen Sites um 50%.
- **Test:** Navigation auf Mega-Menue-Muster pruefen bei > 30 Seiten.

### NAV-015 — Klicktiefe maximal 3 Ebenen
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Jede Seite ist mit maximal 3 Klicks von der Startseite erreichbar.
- **Warum:** Die "3-Klick-Regel" ist zwar kein absolutes Gesetz, aber Google empfiehlt eine flache Seitenhierarchie fuer besseres Crawling. Nutzer erwarten, schnell zum Ziel zu kommen.
- **Test:** Seitenstruktur-Baum pruefen — maximale Tiefe messen.

### NAV-016 — "Zurueck nach oben"-Button auf langen Seiten
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Seiten mit mehr als 3 Bildschirmhoehen Content haben einen "Zurueck nach oben"-Button (Scroll-to-Top).
- **Warum:** Spart Nutzern auf Mobile das muehsame Zurueck-Scrollen. Besonders wichtig bei One-Pagern und langen Blog-Artikeln.
- **Test:** Lange Seiten auf Scroll-to-Top-Funktion pruefen.

### NAV-017 — Sticky Navigation (optional)
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Die Hauptnavigation bleibt beim Scrollen sichtbar (sticky/fixed header) — in kompakter Form, um Platz zu sparen.
- **Warum:** Sticky Navigation eliminiert das Scrollen zurueck zur Navigation. Besonders auf Mobile nuetzlich, aber: Header-Hoehe minimieren (max. 60px sticky).
- **Test:** Herunterscrollen und pruefen, ob Navigation sichtbar bleibt. Auf Mobile: Nicht mehr als 10% der Viewporthehoehe einnehmen.

### NAV-018 — HTML-Sitemap-Seite
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Neben der XML-Sitemap fuer Google gibt es eine HTML-Sitemap-Seite fuer Nutzer, die alle Seiten hierarchisch auflistet.
- **Warum:** WCAG 2.4.5 — Alternativer Weg zum Auffinden von Inhalten. Besonders hilfreich fuer Nutzer mit kognitiven Einschraenkungen, die eine Uebersicht bevorzugen.
- **Test:** HTML-Sitemap-Seite auf Vorhandensein und Vollstaendigkeit pruefen.
