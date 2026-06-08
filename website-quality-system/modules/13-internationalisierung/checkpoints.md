# Modul 13: Internationalisierung & Lokalisierung

> lang-Attribut, hreflang, UTF-8, Datums-/Zahlenformate, RTL-Support, Zeichenkodierung.
> 15 Checkpoints | Kategorie: Foundation

---

## MUST-Checks (Release-Blocker)

### I18N-001 — lang-Attribut auf <html>
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** `<html lang="de">` (oder passender BCP 47 Language Tag) ist korrekt gesetzt. Fuer Deutschland: `de` oder `de-DE`. Fuer Oesterreich: `de-AT`. Fuer die Schweiz: `de-CH`.
- **Warum:** Screen Reader waehlen die Aussprache basierend auf dem `lang`-Attribut. Falsche Sprache = unverstaendliche Vorlesung. Google nutzt es zur Sprachbestimmung. WCAG 3.1.1 (Level A).
- **Test:** `<html>` Tag auf `lang`-Attribut pruefen. Wert muss gueltiger BCP 47 Code sein.

### I18N-002 — UTF-8 Zeichenkodierung
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** `<meta charset="UTF-8">` ist als erstes Element im `<head>` (innerhalb der ersten 1024 Bytes). HTTP-Header `Content-Type: text/html; charset=utf-8` stimmt ueberein.
- **Warum:** Ohne UTF-8 werden deutsche Umlaute (ae, oe, ue, ss) und Sonderzeichen (€, ©) als Fragezeichen oder Kauderwelsch dargestellt. UTF-8 ist der universelle Standard fuer alle Sprachen.
- **Test:** Charset-Meta-Tag pruefen. Response-Header pruefen. Umlaute in der Darstellung pruefen.

### I18N-003 — og:locale korrekt
- **Prioritaet:** MUST | **Schwere:** Mittel
- **Pruefung:** `<meta property="og:locale" content="de_DE">` ist gesetzt und stimmt mit der Seitensprache ueberein.
- **Warum:** Social-Media-Plattformen nutzen og:locale fuer die Sprachzuordnung beim Teilen. Falsche Locale kann zu falscher Darstellung fuehren.
- **Test:** og:locale Meta-Tag pruefen.

### I18N-004 — Deutsche Sonderzeichen korrekt dargestellt
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Umlaute (Ae, Oe, Ue, ae, oe, ue), scharfes S (ss), Euro-Zeichen (€) und typografische Zeichen (–, „", ') werden korrekt dargestellt.
- **Warum:** Kaputte Sonderzeichen (Ã¤ statt ae, â‚¬ statt €) wirken extrem unprofessionell und deuten auf Zeichenkodierungs-Fehler hin.
- **Test:** Seiten mit deutschen Sonderzeichen visuell pruefen. Verschiedene Browser testen.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### I18N-005 — Deutsches Datumsformat
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Datumswerte verwenden das deutsche Format: TT.MM.JJJJ (z.B. "12.02.2026") oder ausgeschrieben "12. Februar 2026". Kein US-Format (MM/DD/YYYY) oder ISO-Format als einzige Darstellung.
- **Warum:** Deutsche Nutzer erwarten das deutsche Datumsformat. "02/12/2026" wird als 2. Dezember interpretiert, nicht als 12. Februar.
- **Test:** Alle sichtbaren Datumswerte auf deutsches Format pruefen.

### I18N-006 — Deutsche Zahlenformate
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Zahlen verwenden deutsches Format: Dezimalkomma (3,50), Tausenderpunkt (1.000), Waehrung nach Zahl (49,00 €) oder davor mit Leerzeichen.
- **Warum:** Deutsche Nutzer lesen "1,000" als "eins Komma null null null" und "1.5" als "eineinhalb". Falsches Format verwirrt und kann bei Preisangaben zu Missverstaendnissen fuehren.
- **Test:** Preise und Zahlen auf deutsches Format pruefen.

### I18N-007 — Hreflang bei mehrsprachigen Websites
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Bei mehrsprachigen Websites: `<link rel="alternate" hreflang="de" href="...">` fuer jede Sprachversion, plus `hreflang="x-default"` fuer die Default-Version.
- **Warum:** Google zeigt die korrekte Sprachversion in laenderspezifischen Suchergebnissen. Ohne hreflang koennen deutsche und englische Seiten miteinander konkurrieren.
- **Test:** Hreflang-Tags auf Vollstaendigkeit pruefen. Jede Sprachversion muss alle anderen referenzieren (bidirektional).

### I18N-008 — Sprachwechsel fuer anderssprachige Passagen
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Textabschnitte in einer anderen Sprache als der Hauptsprache haben ein `lang`-Attribut (z.B. `<span lang="en">Made in Germany</span>`).
- **Warum:** WCAG 3.1.2 (Level AA). Screen Reader wechseln die Aussprache-Engine bei korrekt markierten Sprachpassagen.
- **Test:** Fremdsprachige Passagen (englische Fachbegriffe, franzoesische Zitate) auf `lang`-Attribut pruefen.

### I18N-009 — Telefonnummern im E.164-Format mit Link
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Telefonnummern sind als klickbare `tel:`-Links formatiert, mit internationaler Vorwahl: `<a href="tel:+4989123456">089 / 123 456</a>`. Anzeige im deutschen Format, Link im E.164-Format.
- **Warum:** Klickbare Telefonnummern sind der wichtigste Conversion-Faktor auf Mobile. E.164-Format (+49...) funktioniert weltweit.
- **Test:** Telefonnummern auf `tel:`-Link und korrektes Format pruefen.

### I18N-010 — Waehrungsangaben korrekt
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Waehrung ist klar angegeben (€, EUR). Bei internationalen Shops: Waehrungscode (EUR, CHF, USD) fuer Eindeutigkeit.
- **Warum:** "49,00" ohne Waehrung ist mehrdeutig. "$" kann USD, CAD, AUD sein. Waehrungsangabe ist bei E-Commerce Pflicht (PAngV).
- **Test:** Preisangaben auf Waehrungssymbol/-code pruefen.

---

## COULD-Checks (Exzellenz)

### I18N-011 — Sprachumschalter bei mehrsprachigen Websites
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Ein Sprachumschalter ist sichtbar und zugaenglich. Er zeigt die Sprachoptionen in der jeweiligen Sprache (nicht Flaggen-Icons, da Sprache ≠ Land).
- **Warum:** Flaggen fuer Sprachen sind problematisch: Welche Flagge fuer Deutsch? DE, AT, CH? Englisch: UK, US, AU? Besser: "Deutsch | English | Francais".
- **Test:** Sprachumschalter auf Text-Labels (statt Flaggen) pruefen.

### I18N-012 — RTL-Grundunterstuetzung
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** CSS nutzt logische Properties (`margin-inline-start` statt `margin-left`, `padding-block` statt `padding-top`), die sich automatisch an RTL-Sprachen anpassen.
- **Warum:** Bei spaeterer Internationalisierung (Arabisch, Hebraeisch) funktioniert RTL automatisch.
- **Test:** CSS auf logische Properties pruefen (optional, nur bei geplanter RTL-Unterstuetzung).

### I18N-013 — Adressformat länderspezifisch
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Adressen verwenden das deutsche Format: Strasse + Hausnummer / PLZ + Ort / Land (optional). Nicht das US-Format (Ort, Bundesstaat ZIP).
- **Warum:** Korrekte Adressformatierung ist ein Zeichen von Professionalitaet und erleichtert die Verarbeitung.
- **Test:** Impressum und Kontaktseite auf korrektes Adressformat pruefen.

### I18N-014 — Zeitzone beruecksichtigt
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Zeitangaben (Oeffnungszeiten, Event-Termine) nennen die Zeitzone oder nutzen die lokale Zeitzone (CET/CEST).
- **Warum:** Ohne Zeitzone sind Uhrzeitangaben fuer internationale Besucher mehrdeutig.
- **Test:** Zeitangaben auf Zeitzone-Angabe pruefen.

### I18N-015 — Schema.org Daten lokalisiert
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** JSON-LD Structured Data enthalt lokalisierte Werte: `"areaServed"`, `"address"` mit `"addressCountry": "DE"`, Oeffnungszeiten im ISO-Format.
- **Warum:** Korrekt lokalisiertes Schema.org ermoeglicht Rich Snippets fuer die richtige Region.
- **Test:** JSON-LD auf laenderspezifische Felder pruefen.
