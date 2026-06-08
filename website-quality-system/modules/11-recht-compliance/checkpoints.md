# Modul 11: Recht & Compliance (DE/EU)

> DSGVO, Impressum, Cookie-Consent, BFSG, Urheberrecht, TDDDG, E-Commerce.
> 28 Checkpoints | Kategorie: Legal
>
> Quellen: §5 DDG (ehemals TMG), DSGVO Art. 13/14, TDDDG §25 (ehemals TTDSG),
> BFSG (ab 28.06.2025), EN 301 549, EuGH/BGH-Rechtsprechung, IHK-Merkblaetter
>
> **WICHTIG:** Dieses Modul ersetzt keine Rechtsberatung. Alle Checkpoints basieren auf dem Stand 02/2026.
> Bei rechtlichen Fragen immer einen spezialisierten Anwalt konsultieren.

---

## MUST-Checks (Release-Blocker)

### RECHT-001 — Impressum vorhanden (§5 DDG)
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Ein vollstaendiges Impressum ist vorhanden und von jeder Seite aus ueber maximal 2 Klicks erreichbar (typischerweise Footer-Link "Impressum").
- **Warum:** §5 DDG (ehemals TMG §5) — Pflicht fuer alle geschaeftsmaessigen digitalen Dienste. Verstoss ist eine Ordnungswidrigkeit mit Bussgeld bis 50.000 Euro. Zusaetzlich drohen wettbewerbsrechtliche Abmahnungen (Abmahnkosten 500-5.000 Euro ueblich).
- **Test:** Impressum-Link von mindestens 3 verschiedenen Seiten aus erreichbar? Impressum-Seite vollstaendig ausfuellen und pruefen.
- **Fehler vermeiden:** "Impressum" muss als Label verwendet werden — nicht "Kontakt", "Ueber uns" oder "Rechtliches". Das OLG Duesseldorf hat entschieden: Der Link muss als "Impressum" erkennbar sein.

### RECHT-002 — Impressum: Pflichtangaben vollstaendig
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Das Impressum enthaelt ALLE gesetzlichen Pflichtangaben nach §5 DDG:
  - **Natuerliche Person / Einzelunternehmer:** Vollstaendiger Vor- und Nachname
  - **Juristische Person (GmbH, AG etc.):** Firmenname, Rechtsform, Vertretungsberechtigter (Name des Geschaeftsfuehrers)
  - **Anschrift:** Vollstaendige ladungsfaehige Postanschrift (Strasse, Hausnummer, PLZ, Ort) — kein Postfach!
  - **Kontakt:** E-Mail-Adresse UND Telefonnummer (oder vergleichbar schnelle Kontaktmoeglichkeit)
  - **Registereintrag:** Registergericht und Registernummer (wenn im Handels-/Vereinsregister eingetragen)
  - **USt-IdNr. oder W-IdNr.:** Umsatzsteuer-Identifikationsnummer oder Wirtschafts-Identifikationsnummer (wenn vorhanden)
  - **Berufsrechtliche Angaben:** Bei reglementierten Berufen (Aerzte, Anwaelte, Steuerberater): Berufsbezeichnung, Kammer, berufsrechtliche Regelungen
- **Warum:** Jede fehlende Pflichtangabe kann Bussgeld und Abmahnung nach sich ziehen. Seit dem DDG (Mai 2024) zusaetzlich die W-IdNr. als Alternative zur USt-IdNr. moeglich.
- **Test:** Jede Pflichtangabe einzeln gegen das Impressum pruefen. IHK-Impressum-Check als Referenz nutzen.

### RECHT-003 — Datenschutzerklaerung vorhanden (DSGVO Art. 13)
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Eine vollstaendige Datenschutzerklaerung ist vorhanden und von jeder Seite aus ueber maximal 2 Klicks erreichbar (typischerweise Footer-Link "Datenschutz" oder "Datenschutzerklaerung").
- **Warum:** DSGVO Art. 13 — Bei jeder Erhebung personenbezogener Daten muessen Betroffene informiert werden. Verstoss: Bussgeld bis 20 Mio. Euro oder 4% des Jahresumsatzes. Auch eine reine Info-Website erhebt Daten (IP-Adressen in Server-Logs).
- **Test:** Datenschutz-Link von jeder Seite aus erreichbar? Eigene Seite, nicht nur ein Anker im Impressum?

### RECHT-004 — Datenschutzerklaerung: Pflichtinhalte
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Die Datenschutzerklaerung enthaelt mindestens (Art. 13 DSGVO):
  - **Verantwortlicher:** Name und Kontaktdaten des Verantwortlichen
  - **Datenschutzbeauftragter:** Kontaktdaten (falls vorhanden/pflicht)
  - **Zwecke und Rechtsgrundlagen:** Fuer jede Datenverarbeitung (z.B. Kontaktformular = Art. 6 Abs. 1 lit. b, Analytics = Art. 6 Abs. 1 lit. a)
  - **Empfaenger:** An wen werden Daten weitergegeben (Hosting, Analytics-Anbieter, Newsletter-Service)
  - **Drittland-Transfer:** Falls Daten ausserhalb EU verarbeitet werden (z.B. Google Analytics = USA)
  - **Speicherdauer:** Wie lange werden Daten gespeichert oder Kriterien fuer die Speicherdauer
  - **Betroffenenrechte:** Auskunft, Berichtigung, Loeschung, Einschraenkung, Datenportabilitaet, Widerspruch
  - **Beschwerderecht:** Hinweis auf Beschwerderecht bei Aufsichtsbehoerde
  - **Cookies:** Welche Cookies werden gesetzt, zu welchem Zweck, mit welcher Rechtsgrundlage
  - **Spezifische Dienste:** Google Analytics, Google Maps, YouTube, Social Media Plugins etc.
- **Warum:** Unvollstaendige Datenschutzerklaerung = Verstoss gegen Art. 13 DSGVO. Die Aufsichtsbehoerden pruefen aktiv.
- **Test:** Datenschutzerklaerung gegen Art. 13 Checkliste pruefen. Jeden eingesetzten Dienst als eigenen Abschnitt pruefen.

### RECHT-005 — Cookie-Consent vor Tracking (TDDDG §25)
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Vor dem Setzen nicht-technisch-notwendiger Cookies/Tracker wird eine aktive Einwilligung eingeholt (Opt-In). Technisch notwendige Cookies (Session, Warenkorb) duerfen OHNE Einwilligung gesetzt werden.
- **Warum:** TDDDG §25 (ehemals TTDSG §25) — Zugriff auf Endeinrichtungen nur mit Einwilligung. Google Analytics, Facebook Pixel, Marketing-Cookies etc. sind NICHT technisch notwendig. Verstoss: Bussgeld bis 300.000 Euro.
- **Test:** Alle Cookies VOR Consent-Interaktion pruefen (DevTools > Application > Cookies). Es duerfen nur Session- und technisch notwendige Cookies vorhanden sein. Erst nach Klick auf "Alle akzeptieren" duerfen Tracking-Cookies gesetzt werden.
- **Fehler vermeiden:** "Weitersurfen = Zustimmung" ist NICHT erlaubt. Vorausgewaehlte Checkboxen sind NICHT erlaubt. Consent muss aktiv erfolgen.

### RECHT-006 — Cookie-Banner: Ablehnen gleichwertig
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Der Cookie-Banner hat einen "Alle ablehnen"-Button, der:
  1. Auf der **ersten Ebene** sichtbar ist (nicht hinter "Einstellungen" versteckt)
  2. Optisch **gleichwertig** zum "Alle akzeptieren"-Button ist (gleiche Groesse, gleiche Farbe, gleiche Prominenz)
- **Warum:** VG Hannover (Maerz 2025) und BGH-Rechtsprechung: Der Ablehnen-Button muss gleichwertig sein. Dark Patterns (versteckter Ablehnen-Button, graue Schrift auf grauem Grund) sind rechtswidrig. Bussgelder und Abmahnungen drohen.
- **Test:** Cookie-Banner visuell pruefen: Sind beide Buttons auf der ersten Ebene? Gleiche Groesse und Farbe?

### RECHT-007 — Cookie-Banner: Granulare Auswahl
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Nutzer koennen granular waehlen, welche Cookie-Kategorien sie akzeptieren (z.B. Notwendig / Statistik / Marketing). Jede Kategorie mit Beschreibung der Dienste, Anbieter und Speicherdauer.
- **Warum:** DSGVO Art. 7 — Einwilligung muss informiert und freiwillig sein. Pauschal "Alle oder nichts" ist nicht granular genug. Aktuelle TDDDG-Anforderungen: Granulare Informationen auf Banner-Ebene.
- **Test:** Cookie-Banner auf Kategorie-Auswahl pruefen. Jede Kategorie muss einzeln an/abwaehlbar sein.

### RECHT-008 — Impressum und Datenschutz: Eigene Seiten
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Impressum und Datenschutzerklaerung haben jeweils eine eigene, separate Seite (nicht beides auf einer Seite zusammengefasst).
- **Warum:** OLG Hamburg: Datenschutzerklaerung muss als eigener Punkt erkennbar sein. Nutzer muessen Impressum und Datenschutz unabhaengig voneinander finden koennen.
- **Test:** Separate URLs fuer `/impressum` und `/datenschutz` vorhanden?

### RECHT-009 — SSL/HTTPS fuer Formulare
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Seiten mit Formularen (Kontakt, Login, Newsletter) sind verschluesselt ueber HTTPS erreichbar.
- **Warum:** DSGVO Art. 32 — Angemessene technische Massnahmen zum Schutz personenbezogener Daten. Unverschluesselte Uebertragung von Kontaktformulardaten ist ein klarer Verstoss.
- **Test:** Formulare auf HTTPS pruefen. HTTP muss auf HTTPS umleiten.

### RECHT-010 — Einwilligung vor Newsletter-Versand (Double Opt-In)
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Newsletter-Anmeldungen nutzen Double Opt-In: Nach Eintragung erhaelt der Nutzer eine Bestaetigungs-E-Mail mit Link. Erst nach Klick auf den Link ist die Anmeldung aktiv.
- **Warum:** UWG §7 + DSGVO — Unaufgeforderte Werbe-E-Mails sind verboten. Double Opt-In ist der einzige gerichtsfeste Nachweis der Einwilligung.
- **Test:** Newsletter-Anmeldung durchfuehren. Bestaetigungs-E-Mail muss kommen. Ohne Klick auf Bestaetigungslink darf kein Newsletter versendet werden.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### RECHT-011 — Barrierefreiheitserklaerung (BFSG)
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Die Website hat eine "Erklaerung zur Barrierefreiheit" — aehnlich wie Impressum und Datenschutz als eigene Seite, von ueberall erreichbar.
- **Warum:** BFSG (seit 28.06.2025) — Betroffene Websites muessen eine Barrierefreiheitserklaerung bereitstellen, die den aktuellen Konformitaetsstand dokumentiert, bekannte Einschraenkungen benennt und einen Feedback-Mechanismus bietet. Ausnahme: Kleinstunternehmen (< 10 Mitarbeiter UND < 2 Mio. Umsatz) bei Dienstleistungen.
- **Test:** Barrierefreiheitserklaerung als eigene Seite vorhanden? Inhalt: Konformitaetsstand, Einschraenkungen, Kontakt fuer Feedback.

### RECHT-012 — WCAG 2.1 AA Konformitaet (BFSG/EN 301 549)
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Die Website erfuellt WCAG 2.1 Level AA (EN 301 549 Kapitel 9-11).
- **Warum:** BFSG verweist auf EN 301 549, die wiederum WCAG 2.1 AA als Standard festlegt. Verstoss: Bussgeld bis 100.000 Euro. Auch ohne BFSG-Pflicht ist WCAG AA Best Practice und rechtlich empfohlen (AGG, UN-BRK).
- **Test:** Lighthouse Accessibility Score >= 95. WAVE-Tool ohne Fehler. axe-core Audit ohne Critical/Serious Issues.

### RECHT-013 — Widerrufsrecht und Einwilligungswiderruf
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Erteilte Cookie-Einwilligungen koennen jederzeit widerrufen werden. Ein Link wie "Cookie-Einstellungen aendern" ist permanent verfuegbar (Footer oder Cookie-Icon).
- **Warum:** DSGVO Art. 7 Abs. 3 — "Der Widerruf der Einwilligung muss so einfach sein wie die Erteilung." Wenn Akzeptieren 1 Klick kostet, muss Widerrufen auch mit 1-2 Klicks moeglich sein.
- **Test:** Cookie-Einstellungen-Link im Footer oder als permanentes Icon vorhanden? Klick darauf oeffnet Cookie-Einstellungen erneut?

### RECHT-014 — Urheberrecht: Bildnachweise
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Alle verwendeten Bilder haben korrekte Lizenzen. Stock-Fotos mit erforderlicher Attribution zeigen den Nachweis (auf der Seite, im Impressum oder auf einer Bildnachweise-Seite).
- **Warum:** Urheberrechtsverstoss bei Bildern ist einer der haeufigsten Abmahngruende (Kosten: 800-10.000 Euro pro Bild). Auch "kostenlose" Bilder von Unsplash/Pexels haben Lizenzbedingungen.
- **Test:** Bildquellen dokumentieren. Bei jedem Bild: Lizenz pruefen, Attribution vorhanden?

### RECHT-015 — Schriftarten-Lizenzierung (DSGVO-konform)
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Web Fonts werden lokal gehostet (self-hosted) ODER die Einbindung ueber CDN (Google Fonts, Adobe Fonts) ist in der Datenschutzerklaerung dokumentiert und ggf. per Cookie-Consent abgedeckt.
- **Warum:** LG Muenchen (Januar 2022): Die dynamische Einbindung von Google Fonts ohne Einwilligung verstaesst gegen DSGVO, da die IP-Adresse des Nutzers an Google (USA) uebermittelt wird. Bussgeld: 100 Euro pro Besucher wurde zugesprochen. Massenabmahnungen folgten.
- **Test:** Netzwerk-Tab pruefen: Werden Fonts von externen Domains geladen? Wenn ja: Datenschutzerklaerung und Consent pruefen.

### RECHT-016 — Kontaktformular mit Datenschutzhinweis
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Kontaktformulare haben einen sichtbaren Hinweis/Link auf die Datenschutzerklaerung und ggf. eine Einwilligungscheckbox (wenn Rechtsgrundlage = Einwilligung).
- **Warum:** DSGVO Art. 13 — Information zum Zeitpunkt der Datenerhebung. Der Nutzer muss VOR dem Absenden wissen, was mit seinen Daten passiert.
- **Test:** Kontaktformular auf Datenschutzhinweis und ggf. Checkbox pruefen.

### RECHT-017 — Copyright-Hinweis im Footer
- **Prioritaet:** SHOULD | **Schwere:** Niedrig
- **Pruefung:** Footer enthaelt einen aktuellen Copyright-Hinweis (z.B. "© 2026 Firmenname. Alle Rechte vorbehalten.").
- **Warum:** In Deutschland ist Copyright-Schutz automatisch (kein ©-Zeichen noetig), aber der Hinweis wirkt professionell und kann in internationalen Kontexten relevant sein. Das Jahr sollte aktuell sein.
- **Test:** Footer auf Copyright-Hinweis und aktuelles Jahr pruefen.

### RECHT-018 — AGB bei E-Commerce (Fernabsatz)
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Online-Shops haben vollstaendige AGB mit: Widerrufsbelehrung (14 Tage), Muster-Widerrufsformular, Lieferbedingungen, Zahlungsbedingungen, Haftungsausschluss.
- **Warum:** Fernabsatzgesetz und Verbraucherrechte-Richtlinie — Pflicht bei B2C-Online-Verkaeufen. Fehlende Widerrufsbelehrung verlaengert die Widerrufsfrist auf 12 Monate + 14 Tage.
- **Test:** AGB auf Vollstaendigkeit pruefen. Widerrufsbelehrung als eigener Abschnitt oder eigene Seite.

---

## COULD-Checks (Exzellenz)

### RECHT-019 — Cookie-Consent technisch einwandfrei
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Cookie-Consent-Loesung blockiert tatsaechlich alle Tracking-Scripts bis zur Einwilligung (nicht nur visuell). Consent-Status wird korrekt an Tag Manager/Analytics weitergegeben (Google Consent Mode v2).
- **Warum:** Ein Cookie-Banner, das die Cookies trotzdem setzt, ist rechtlich wertlos und schlimmer als kein Banner.
- **Test:** VOR Consent: DevTools > Network/Cookies — keine Tracking-Requests. NACH Ablehnung: immer noch keine Tracking-Requests.

### RECHT-020 — Consent-Dokumentation (Rechenschaftspflicht)
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Erteilte/verweigerte Einwilligungen werden mit Zeitstempel, Version und Umfang protokolliert.
- **Warum:** DSGVO Art. 5 Abs. 2 — Rechenschaftspflicht. Im Streitfall muss der Websitebetreiber nachweisen koennen, dass eine gueltige Einwilligung vorlag.
- **Test:** Consent-Management-Plattform auf Protokollierungs-Funktion pruefen.

### RECHT-021 — Preisangabenverordnung (bei E-Commerce)
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Preise enthalten MwSt. und Versandkosten-Hinweis. Bei Grundpreispflicht: Grundpreis pro Mengeneinheit angegeben.
- **Warum:** PAngV — Pflicht fuer alle gewerblichen Verkaeufer. Fehlende Preisangaben = Abmahngrund.
- **Test:** Produktseiten auf vollstaendige Preisangaben pruefen.

### RECHT-022 — Button-Loesung (bei E-Commerce)
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Der Bestell-Button ist mit "Zahlungspflichtig bestellen" oder gleichwertig beschriftet (nicht "Weiter", "Bestellen" oder "Jetzt kaufen").
- **Warum:** §312j BGB — Seit 2012 Pflicht fuer Online-Shops. Fehlende Button-Loesung: Vertrag kommt nicht wirksam zustande.
- **Test:** Checkout-Prozess durchgehen und Button-Beschriftung pruefen.

### RECHT-023 — Social-Media-Plugins datenschutzkonform
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Social-Media-Buttons (Facebook Like, Twitter Share) laden NICHT automatisch beim Seitenbesuch, sondern erst nach Klick (2-Klick-Loesung oder Shariff).
- **Warum:** Direkte Einbindung von Social-Media-Plugins uebertraegt sofort Daten an Facebook/Twitter — ohne Einwilligung ein DSGVO-Verstoss.
- **Test:** Netzwerk-Tab pruefen: Keine Requests an facebook.com/twitter.com vor Nutzer-Interaktion.

### RECHT-024 — Jugendschutz-Hinweis (JMStV)
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Bei jugendgefaehrdenden Inhalten: Alterskennzeichnung und ggf. technische Zugangsbeschraenkung.
- **Warum:** Jugendmedienschutz-Staatsvertrag (JMStV) — Pflicht fuer Inhalte, die Kinder/Jugendliche beeintraechtigen koennten.
- **Test:** Inhalte auf Jugendgefaehrdung pruefen. Bei Bedarf: Alterskennzeichnung vorhanden?

### RECHT-025 — OS-Plattform-Link (bei B2C E-Commerce)
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Online-Shops haben einen klickbaren Link zur EU Online-Streitbeilegungsplattform (https://ec.europa.eu/consumers/odr) im Footer oder AGB.
- **Warum:** EU-Verordnung 524/2013 — Pflicht fuer alle Online-Haendler, die an Verbraucher verkaufen.
- **Test:** Link auf OS-Plattform im Footer oder AGB vorhanden und klickbar?

### RECHT-026 — Impressum auch in Social Media
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Wenn die Website Social-Media-Profile verlinkt: Diese Profile haben ebenfalls ein Impressum (oder Link darauf).
- **Warum:** Die Impressumspflicht gilt auch fuer geschaeftsmaessige Social-Media-Profile. Abmahnungen fuer fehlende Impressums in Facebook/Instagram sind haeufig.
- **Test:** Verlinkte Social-Media-Profile auf Impressum pruefen.

### RECHT-027 — Datenschutzerklaerung aktuell
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Die Datenschutzerklaerung ist aktuell (Stand-Datum vorhanden) und listet alle tatsaechlich eingesetzten Dienste auf — nicht mehr und nicht weniger.
- **Warum:** Eine veraltete Datenschutzerklaerung, die z.B. Google Analytics erwaehnt, obwohl Matomo genutzt wird (oder umgekehrt), ist fehlerhaft.
- **Test:** Eingesetzte Dienste (Analytics, Maps, Fonts, CDN) gegen Datenschutzerklaerung abgleichen.

### RECHT-028 — Auftragsverarbeitungsvertraege (AVV)
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Fuer alle Dienstleister, die personenbezogene Daten verarbeiten (Hosting, Analytics, Newsletter, CDN), liegt ein Auftragsverarbeitungsvertrag (AVV) nach Art. 28 DSGVO vor.
- **Warum:** Ohne AVV ist die Datenverarbeitung durch Dritte rechtswidrig — auch wenn ein Cookie-Banner vorhanden ist.
- **Test:** Liste aller Datenverarbeiter erstellen. Fuer jeden pruefen: AVV abgeschlossen?
