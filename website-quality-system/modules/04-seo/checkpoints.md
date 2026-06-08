# Modul 04: SEO & Auffindbarkeit

> Meta-Tags, Structured Data, Open Graph, Canonical, Sitemap, robots.txt.
> 25 Checkpoints | Kategorie: SEO

---

## MUST-Checks (Release-Blocker)

### SEO-001 — Title-Tag einzigartig und beschreibend
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Jede Seite hat einen einzigartigen `<title>` mit 30-60 Zeichen, der den Seiteninhalt beschreibt.
- **Warum:** Der Title ist der wichtigste On-Page SEO-Faktor und erscheint als Hauptzeile in Google-Ergebnissen.
- **Test:** Title-Element auf Laenge und Einzigartigkeit pruefen. Nicht "Startseite | Firmenname", sondern "Keyword | Firmenname".

### SEO-002 — Meta-Description vorhanden
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Jede Seite hat eine `<meta name="description">` mit 120-160 Zeichen.
- **Warum:** Die Meta-Description erscheint als Snippet-Text in Suchergebnissen und beeinflusst die Click-Through-Rate.
- **Test:** Meta-Description auf Vorhandensein und Laenge pruefen.

### SEO-003 — Canonical URL
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Jede Seite hat ein `<link rel="canonical" href="...">` Tag mit der kanonischen URL.
- **Warum:** Canonical verhindert Duplicate Content Probleme (www vs. non-www, http vs. https, Parameter-Varianten).
- **Test:** Canonical-Tag auf vollstaendige, absolute URL pruefen.

### SEO-004 — Robots Meta Tag
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** `<meta name="robots" content="index, follow">` fuer oeffentliche Seiten. Nicht-oeffentliche Seiten: `noindex, nofollow`.
- **Warum:** Falsches Robots-Meta kann dazu fuehren, dass Google die Seite nicht indexiert oder private Seiten indexiert.
- **Test:** Robots-Meta-Tag pruefen. Fuer Staging/Dev: `noindex` muss gesetzt sein!

### SEO-005 — Open Graph Title
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** `<meta property="og:title" content="...">` ist gesetzt.
- **Warum:** Wird als Titel angezeigt, wenn die Seite auf Facebook, LinkedIn, WhatsApp etc. geteilt wird.
- **Test:** OG-Title Meta-Tag pruefen.

### SEO-006 — Open Graph Description
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** `<meta property="og:description" content="...">` ist gesetzt.
- **Warum:** Erscheint als Beschreibung bei Social-Media-Shares. Ohne OG-Description nimmt die Plattform beliebigen Text.
- **Test:** OG-Description Meta-Tag pruefen.

### SEO-007 — Open Graph Type
- **Prioritaet:** MUST | **Schwere:** Mittel
- **Pruefung:** `<meta property="og:type" content="website">` (oder `article`, `business.business`) ist gesetzt.
- **Warum:** Definiert den Inhaltstyp fuer Social-Media-Plattformen.
- **Test:** OG-Type Meta-Tag pruefen.

### SEO-008 — Open Graph Image
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** `<meta property="og:image" content="...">` mit absoluter URL zu einem Bild (min. 1200x630px).
- **Warum:** Posts mit Vorschaubild erhalten 2-3x mehr Engagement auf Social Media.
- **Test:** OG-Image auf Vorhandensein, absolute URL und Bildgroesse pruefen.

### SEO-009 — Open Graph Locale
- **Prioritaet:** MUST | **Schwere:** Mittel
- **Pruefung:** `<meta property="og:locale" content="de_DE">` ist gesetzt.
- **Warum:** Signalisiert die Sprache und Region des Inhalts fuer Social-Media-Plattformen.
- **Test:** OG-Locale Meta-Tag pruefen.

### SEO-010 — Genau ein H1 pro Seite
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Exakt ein H1-Element mit dem Haupt-Keyword der Seite.
- **Warum:** Google gewichtet das H1 stark fuer die Themenbestimmung. Mehrere H1 verwaessern das Signal.
- **Test:** H1-Elemente zaehlen, Inhalt auf Keyword-Relevanz pruefen.

### SEO-011 — Twitter Card Meta-Tags
- **Prioritaet:** MUST | **Schwere:** Mittel
- **Pruefung:** `<meta name="twitter:card" content="summary_large_image">` ist gesetzt.
- **Warum:** Ohne Twitter Card werden geteilte Links auf X (Twitter) ohne Vorschau angezeigt.
- **Test:** Twitter Card Meta-Tags pruefen.

### SEO-012 — JSON-LD Structured Data
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Mindestens ein JSON-LD Script-Block mit Schema.org Markup (z.B. `LocalBusiness`, `Organization`, `WebSite`).
- **Warum:** Structured Data ermoeglicht Rich Snippets (Oeffnungszeiten, Bewertungen, Kontaktdaten) in Google.
- **Test:** JSON-LD auf syntaktische Korrektheit und Schema.org Konformitaet pruefen. Google Rich Results Test verwenden.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### SEO-013 — Sitemap.xml vorhanden
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Eine `sitemap.xml` mit allen oeffentlichen URLs liegt im Root-Verzeichnis.
- **Warum:** Hilft Google beim Crawlen, besonders bei neuen oder geaenderten Seiten.
- **Test:** `https://domain.de/sitemap.xml` aufrufen und Struktur pruefen.

### SEO-014 — robots.txt vorhanden
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Eine `robots.txt` mit korrekten Crawl-Anweisungen und Sitemap-Verweis liegt im Root.
- **Warum:** Ohne robots.txt crawlt Google alles — auch Admin-Bereiche oder Duplikate.
- **Test:** `https://domain.de/robots.txt` aufrufen. `Sitemap:` Verweis pruefen.

### SEO-015 — Interne Links mit beschreibendem Ankertext
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Interne Links verwenden beschreibende Ankertexte (nicht "hier klicken" oder nackte URLs).
- **Warum:** Google nutzt Ankertexte, um die Zielseite thematisch einzuordnen.
- **Test:** Interne Links auf Ankertexte pruefen.

### SEO-016 — URLs sprechend und kurz
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** URLs sind sprechend (z.B. `/leistungen/dachsanierung`), kurz und enthalten keine Parameter-Ketten.
- **Warum:** Sprechende URLs verbessern CTR in Suchergebnissen und sind fuer Nutzer verstaendlich.
- **Test:** URL-Struktur auf Lesbarkeit pruefen. Keine IDs, Sessions oder zufaellige Strings.

### SEO-017 — Breadcrumb-Navigation mit Structured Data
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Breadcrumbs sind vorhanden und als `BreadcrumbList` in JSON-LD oder Microdata markiert.
- **Warum:** Google zeigt Breadcrumbs in Suchergebnissen als Pfadnavigation an.
- **Test:** Breadcrumbs auf Vorhandensein und Schema.org Markup pruefen.

### SEO-018 — Mobile-First Indexierung kompatibel
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Die Mobile-Ansicht enthaelt denselben Inhalt wie die Desktop-Ansicht (Google indexiert die Mobile-Version).
- **Warum:** Seit 2023 indexiert Google ausschliesslich die Mobile-Version. Fehlender Mobile-Content = fehlender Google-Content.
- **Test:** Mobile- und Desktop-Version vergleichen — Content, Links, Structured Data muessen identisch sein.

### SEO-019 — Keine Duplicate Content
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Kein identischer Inhalt auf mehreren URLs (www/non-www, mit/ohne trailing slash, HTTP/HTTPS).
- **Warum:** Duplicate Content verwaessert Rankings und kann zu Indexierungsproblemen fuehren.
- **Test:** Canonical-Tags, 301-Redirects und URL-Varianten pruefen.

### SEO-020 — Bild-Alt-Texte SEO-optimiert
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Alt-Texte sind beschreibend und enthalten relevante Keywords (aber kein Keyword-Stuffing).
- **Warum:** Google Bildersuche ist eine signifikante Traffic-Quelle. Alt-Text = Ranking-Faktor fuer Bilder.
- **Test:** Alt-Texte auf Beschreibungsqualitaet pruefen.

### SEO-021 — Keine defekten Links (404)
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Keine internen oder externen Links fuehren zu 404-Fehlern.
- **Warum:** Defekte Links verschwenden Crawl-Budget und verschlechtern die Nutzererfahrung.
- **Test:** Alle Links auf HTTP-Status pruefen (Screaming Frog, Broken Link Checker).

---

## COULD-Checks (Exzellenz)

### SEO-022 — FAQ Schema Markup
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** FAQ-Bereiche verwenden `FAQPage` Schema.org Markup.
- **Warum:** Erzeugt Rich Snippets mit aufklappbaren Fragen direkt in Google-Ergebnissen.
- **Test:** Google Rich Results Test mit der URL ausfuehren.

### SEO-023 — Hreflang fuer mehrsprachige Seiten
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Bei mehrsprachigen Websites: `<link rel="alternate" hreflang="de" href="...">` fuer jede Sprachversion.
- **Warum:** Google zeigt die korrekte Sprachversion in laenderspezifischen Suchergebnissen.
- **Test:** Hreflang-Tags auf Vollstaendigkeit und korrekte Verweise pruefen.

### SEO-024 — Page Speed Insights Score >= 90
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Google PageSpeed Insights Score >= 90 fuer Mobile und Desktop.
- **Warum:** Direkte Korrelation mit Google-Ranking (Page Experience Signal).
- **Test:** PageSpeed Insights fuer die URL ausfuehren.

### SEO-025 — Local SEO Optimierung
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Fuer lokale Unternehmen: `LocalBusiness` Schema mit Adresse, Oeffnungszeiten, Telefon, Geo-Koordinaten.
- **Warum:** Ermoeglicht Darstellung in Google Maps und Local Pack (Top 3 lokale Ergebnisse).
- **Test:** JSON-LD auf LocalBusiness-Typ mit allen Pflichtfeldern pruefen.
