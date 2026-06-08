# Modul 01: Struktur & Semantik

> HTML5-Grundstruktur, DOCTYPE, Landmarks, Heading-Hierarchie, semantische Elemente.
> 25 Checkpoints | Kategorie: Foundation

---

## MUST-Checks (Release-Blocker)

### STR-001 — DOCTYPE-Deklaration
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Dokument beginnt mit `<!DOCTYPE html>`
- **Warum:** Ohne DOCTYPE rendert der Browser im Quirks-Mode, was zu unvorhersehbarem Layout fuehrt. Alle modernen Standards setzen den Standards-Mode voraus.
- **Test:** Erste Zeile des HTML pruefen.
- **Fehler vermeiden:** DOCTYPE muss vor dem `<html>`-Tag stehen, keine Zeichen davor (auch kein BOM).

### STR-002 — HTML-lang-Attribut
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** `<html lang="de">` (oder passender Sprachcode) ist gesetzt.
- **Warum:** Screen Reader verwenden das lang-Attribut fuer korrekte Aussprache. Suchmaschinen nutzen es zur Spracherkennung. WCAG 3.1.1 (Level A).
- **Test:** `<html>` Tag auf `lang`-Attribut pruefen. Wert muss gueltigem BCP 47 Language Tag entsprechen.
- **Fehler vermeiden:** Nicht `lang="german"` oder `lang="deutsch"` verwenden, sondern den ISO-Code `de`.

### STR-003 — Charset UTF-8
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** `<meta charset="UTF-8">` ist innerhalb der ersten 1024 Bytes vorhanden.
- **Warum:** Ohne explizite Zeichenkodierung koennen Umlaute (ae, oe, ue, ss) und Sonderzeichen falsch dargestellt werden. UTF-8 ist der universelle Standard.
- **Test:** Muss innerhalb von `<head>` und vor allen anderen `<meta>`-Tags stehen.
- **Fehler vermeiden:** Nicht `charset="utf8"` (ohne Bindestrich) oder `charset="UTF8"` verwenden.

### STR-004 — Viewport-Meta-Tag
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** `<meta name="viewport" content="width=device-width, initial-scale=1">` ist vorhanden.
- **Warum:** Ohne Viewport-Meta rendert die Seite auf Mobilgeraeten als Desktop-Ansicht (ca. 980px breit). Google bewertet Mobile-Friendliness fuer Rankings.
- **Test:** Meta-Tag auf korrekte Attribute pruefen.
- **Fehler vermeiden:** Nie `maximum-scale=1` oder `user-scalable=no` setzen — das verhindert Zoom und verletzt WCAG 1.4.4.

### STR-005 — Title-Element vorhanden
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** `<title>` Element mit nicht-leerem Text existiert.
- **Warum:** Der Title erscheint im Browser-Tab, in Suchergebnissen und wird von Screen Readern vorgelesen. WCAG 2.4.2 (Level A).
- **Test:** Title-Element pruefen, Laenge sollte 30-60 Zeichen betragen.
- **Fehler vermeiden:** Title nicht mit Seitennamen beginnen, sondern mit dem wichtigsten Keyword. Kein generischer Title wie "Startseite".

### STR-006 — Genau ein H1-Element
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Exakt ein `<h1>` Element pro Seite.
- **Warum:** Das H1 definiert das Hauptthema der Seite. Mehrere H1 verwirren Suchmaschinen und Screen Reader. WCAG 1.3.1.
- **Test:** H1-Elemente zaehlen, Anzahl muss genau 1 sein.
- **Fehler vermeiden:** Logo nicht als H1 taggen. H1 muss den Seiteninhalt beschreiben.

### STR-007 — Heading-Hierarchie korrekt
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Headings folgen einer logischen Reihenfolge ohne Spruenge (H1 → H2 → H3, nicht H1 → H3).
- **Warum:** Screen Reader navigieren per Heading-Hierarchie. Spruenge deuten auf fehlerhafte Dokumentstruktur hin. WCAG 1.3.1 (Level A).
- **Test:** Alle Headings extrahieren und Reihenfolge validieren. H2 darf nach H1 kommen, H3 nach H2, etc. Ein Sprung von H2 zu H4 ist ein Fehler.
- **Fehler vermeiden:** Headings nie nur wegen der Schriftgroesse waehlen — CSS nutzen fuer visuelles Styling.

### STR-008 — Main-Landmark vorhanden
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Genau ein `<main>` Element pro Seite.
- **Warum:** Das `<main>` Element markiert den Hauptinhalt und ermoeglicht es Screen Readern, direkt zum Content zu springen. WCAG 1.3.1, 2.4.1.
- **Test:** `<main>` Elemente zaehlen, Anzahl muss genau 1 sein.
- **Fehler vermeiden:** `<main>` darf nicht innerhalb von `<article>`, `<aside>`, `<footer>`, `<header>` oder `<nav>` verschachtelt sein.

### STR-009 — Semantische Struktur (header/main/footer)
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Seite verwendet `<header>`, `<main>` und `<footer>` als Top-Level-Struktur.
- **Warum:** Semantische Landmarks geben der Seite eine maschinenlesbare Struktur. Screen Reader listen diese als Orientierungspunkte auf.
- **Test:** Vorhandensein aller drei Landmark-Elemente pruefen.
- **Fehler vermeiden:** Nicht `<div class="header">` statt `<header>` verwenden. Semantische Elemente haben eingebaute ARIA-Rollen.

### STR-010 — Kein Inline-Style-Missbrauch fuer Struktur
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Strukturelle Elemente werden nicht durch `display:none`/`visibility:hidden` im Inline-Style versteckt, um die Zugaenglichkeit zu umgehen.
- **Warum:** Versteckte semantische Elemente taueschen eine Struktur vor, die fuer Nutzer nicht existiert.
- **Test:** Pruefen, ob Landmark-Elemente (header, nav, main, footer) sichtbar sind.
- **Fehler vermeiden:** Fuer visuell versteckte, aber zugaengliche Inhalte `.sr-only` CSS-Klasse verwenden.

### STR-011 — Valides HTML
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** HTML validiert ohne Fehler (W3C Nu HTML Checker).
- **Warum:** Invalides HTML fuehrt zu unvorhersehbarem Browser-Verhalten und kann Assistive Technologies verwirren. WCAG 4.1.1 (Parsing).
- **Test:** W3C Validator oder `html-validate` laufen lassen. Keine Fehler (Warnungen akzeptabel).
- **Fehler vermeiden:** Haeufige Fehler: nicht geschlossene Tags, verschachtelte `<a>` Links, doppelte IDs, fehlende Alt-Texte.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### STR-012 — Nav-Element fuer Navigation
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Hauptnavigation ist in `<nav>` Element eingeschlossen.
- **Warum:** `<nav>` erzeugt automatisch eine Navigation-Landmark. Bei mehreren `<nav>` Elementen `aria-label` zur Unterscheidung verwenden.
- **Test:** Navigationslinks pruefen, ob sie in `<nav>` stehen.

### STR-013 — Article-Element fuer eigenstaendige Inhalte
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Blog-Posts, Nachrichtenartikel oder aehnliche eigenstaendige Inhalte verwenden `<article>`.
- **Warum:** `<article>` signalisiert, dass der Inhalt auch ausserhalb des Seitenkontexts sinnvoll ist (z.B. in einem RSS-Feed).
- **Test:** Pruefen, ob eigenstaendige Inhaltseinheiten in `<article>` stehen.

### STR-014 — Section-Element mit Heading
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Jedes `<section>` Element hat ein zugehoeriges Heading (H2-H6) oder ein `aria-label`/`aria-labelledby`.
- **Warum:** Ein `<section>` ohne Label ist fuer Screen Reader nicht sinnvoll benannt. W3C empfiehlt ein Heading pro Section.
- **Test:** Alle `<section>` Elemente auf Heading oder ARIA-Label pruefen.

### STR-015 — Aside fuer Nebeninhalte
- **Prioritaet:** SHOULD | **Schwere:** Niedrig
- **Pruefung:** Seitenleisten, verwandte Links oder ergaenzende Inhalte verwenden `<aside>`.
- **Warum:** `<aside>` erzeugt eine Complementary-Landmark und trennt Nebeninhalte vom Hauptinhalt.
- **Test:** Seitenleisten-Inhalte pruefen.

### STR-016 — Figure/Figcaption fuer Abbildungen
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Bilder mit Bildunterschriften verwenden `<figure>` und `<figcaption>`.
- **Warum:** Die Verbindung zwischen Bild und Beschreibung wird semantisch hergestellt. Screen Reader lesen die Caption als Teil der Abbildung vor.
- **Test:** Bilder mit sichtbarer Beschreibung pruefen.

### STR-017 — Time-Element fuer Datumswerte
- **Prioritaet:** SHOULD | **Schwere:** Niedrig
- **Pruefung:** Datums- und Zeitangaben verwenden `<time datetime="...">`.
- **Warum:** Maschinenlesbare Datumswerte ermoeglichen Rich Snippets in Suchergebnissen und korrektes Parsen durch Browser/Tools.
- **Test:** Sichtbare Datumsangaben auf `<time>` Element pruefen.

### STR-018 — Address fuer Kontaktdaten
- **Prioritaet:** SHOULD | **Schwere:** Niedrig
- **Pruefung:** Kontaktinformationen (Adresse, E-Mail, Telefon) im Footer oder Impressum verwenden `<address>`.
- **Warum:** `<address>` markiert Kontaktdaten semantisch und erleichtert die maschinelle Extraktion.
- **Test:** Kontaktbereiche auf `<address>` Element pruefen.

### STR-019 — Keine div/span als Interaktionselemente
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Klickbare Elemente verwenden `<a>` (Navigation) oder `<button>` (Aktionen), nicht `<div onclick="...">`.
- **Warum:** Native Elemente bringen Tastaturzugaenglichkeit, Fokus-Management und ARIA-Rollen gratis mit. WCAG 4.1.2.
- **Test:** Elemente mit onClick-Handlern pruefen, ob sie `<a>` oder `<button>` sind.

### STR-020 — Listen fuer Aufzaehlungen
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Aufzaehlungen verwenden `<ul>`, `<ol>` oder `<dl>` — nicht Absaetze mit Sonderzeichen.
- **Warum:** Screen Reader kuendigen Listen an ("Liste mit 5 Elementen") und ermoeglichen Navigation per Listenelement.
- **Test:** Visuell erkennbare Aufzaehlungen auf korrekte Listen-Elemente pruefen.

### STR-021 — Keine leeren Elemente
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Keine leeren `<p>`, `<h2>`, `<li>` oder aehnliche Elemente ohne Inhalt.
- **Warum:** Leere Elemente erzeugen unnoetigen DOM-Overhead und koennen Screen Reader verwirren.
- **Test:** Block-Elemente auf leeren Text-Content pruefen.

### STR-022 — Eindeutige IDs
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Alle `id`-Attribute im Dokument sind eindeutig.
- **Warum:** Doppelte IDs verursachen Fehler bei ARIA-Referenzen (`aria-labelledby`, `aria-describedby`), CSS-Selektoren und JavaScript-Zugriff.
- **Test:** Alle IDs sammeln und auf Duplikate pruefen.

---

## COULD-Checks (Exzellenz)

### STR-023 — Schema.org Microdata oder JSON-LD
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Structured Data (Schema.org) ist als JSON-LD oder Microdata eingebunden.
- **Warum:** Ermoeglicht Rich Snippets in Google-Suchergebnissen (Sternebewertungen, Oeffnungszeiten, FAQs etc.).
- **Test:** JSON-LD Script-Tags oder Microdata-Attribute pruefen. Google Rich Results Test verwenden.

### STR-024 — Details/Summary fuer Akkordeons
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** FAQ-Bereiche oder Akkordeons verwenden native `<details>`/`<summary>` Elemente.
- **Warum:** Native Browser-Unterstuetzung ohne JavaScript. Tastaturzugaenglich und semantisch korrekt.
- **Test:** Akkordeon-Bereiche auf native Elemente pruefen.

### STR-025 — Korrekte Verwendung von role-Attributen
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** ARIA-Rollen werden nur verwendet, wenn kein semantisches HTML-Equivalent existiert. Erste Regel von ARIA: "Benutze kein ARIA, wenn ein natives HTML-Element existiert."
- **Warum:** Redundante ARIA-Rollen (z.B. `<nav role="navigation">`) sind ueberfluessig und koennen zu Konflikten fuehren.
- **Test:** Elemente mit `role`-Attribut pruefen, ob ein natives Element besser geeignet waere.
