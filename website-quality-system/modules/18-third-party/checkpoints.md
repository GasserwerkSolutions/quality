# Modul 18: Third-Party & Integration

> Externe Scripts, SRI, Consent-Pflicht, Performance-Impact, Google Fonts, Analytics, Maps.
> 16 Checkpoints | Kategorie: Security / Performance

---

## MUST-Checks (Release-Blocker)

### 3RD-001 — Consent vor Third-Party-Tracking
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Kein Third-Party-Tracking-Script (Google Analytics, Facebook Pixel, Hotjar, HubSpot etc.) wird geladen, BEVOR der Nutzer aktiv eingewilligt hat.
- **Warum:** TDDDG §25 (ehemals TTDSG §25) und DSGVO — Third-Party-Tracker setzen Cookies und uebermitteln personenbezogene Daten (IP-Adresse) ohne Rechtsgrundlage. Bussgeld bis 300.000 Euro (TDDDG) oder 20 Mio. Euro (DSGVO).
- **Test:** DevTools > Network-Tab VOR Cookie-Consent pruefen: Keine Requests an google-analytics.com, facebook.net, hotjar.com, doubleclick.net etc. Erst nach Klick auf "Akzeptieren" duerfen diese Scripts laden.
- **Fehler vermeiden:** Google Tag Manager laedt NICHT automatisch — aber die darin konfigurierten Tags koennen ohne Consent feuern. Consent Mode v2 korrekt konfigurieren!

### 3RD-002 — Google Fonts lokal oder mit Consent
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Web Fonts von Google Fonts werden entweder **lokal gehostet** (self-hosted) ODER die externe Einbindung ist per Cookie-Consent abgedeckt und in der Datenschutzerklaerung dokumentiert.
- **Warum:** LG Muenchen (20.01.2022, Az. 3 O 17493/20): Dynamische Einbindung von Google Fonts = DSGVO-Verstoss, da IP-Adresse an Google (USA) uebermittelt wird. Schadensersatz: 100 Euro pro Besucher. Massenabmahnungen folgten. Empfehlung: IMMER lokal hosten.
- **Test:** Netzwerk-Tab pruefen: Requests an fonts.googleapis.com oder fonts.gstatic.com? Wenn ja: Consent-Pflicht und Datenschutzerklaerung pruefen. Besser: Lokal hosten und kein Problem.

### 3RD-003 — Keine Third-Party-Scripts im <head> ohne async/defer
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Externe Scripts (CDN, Analytics, Widgets) haben `async` oder `defer` Attribut. Kein synchrones Laden im `<head>`.
- **Warum:** Synchrone Third-Party-Scripts blockieren den gesamten Seitenaufbau. Wenn der CDN langsam antwortet, sieht der Nutzer eine weisse Seite.
- **Test:** Alle `<script src="https://...">` im `<head>` auf async/defer pruefen.

### 3RD-004 — Third-Party-Scripts in Datenschutzerklaerung
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Jeder externe Dienst, der Daten verarbeitet, ist in der Datenschutzerklaerung aufgefuehrt: Name des Dienstes, Anbieter, Zweck, Rechtsgrundlage, Speicherdauer, Opt-Out-Moeglichkeit.
- **Warum:** DSGVO Art. 13 — Informationspflicht bei Datenerhebung. Jeder Dienst, der Nutzerdaten beruehrt, muss dokumentiert sein.
- **Test:** Liste aller Third-Party-Requests (Netzwerk-Tab) gegen Datenschutzerklaerung abgleichen.

### 3RD-005 — rel="noopener" bei externen Links
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Alle Links zu externen Domains mit `target="_blank"` haben `rel="noopener"` (oder `rel="noopener noreferrer"`).
- **Warum:** Ohne `noopener` kann die geoeffnete Seite die Ursprungsseite per `window.opener` manipulieren (Reverse Tabnabbing). Moderne Browser setzen `noopener` zwar implizit, aber explizit ist sicherer.
- **Test:** Alle externen Links mit `target="_blank"` auf `rel="noopener"` pruefen.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### 3RD-006 — Subresource Integrity (SRI) fuer CDN-Scripts
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Externe Scripts und Stylesheets von CDNs haben `integrity` und `crossorigin="anonymous"` Attribute.
  ```html
  <script src="https://cdn.example.com/lib.js"
          integrity="sha384-HASH"
          crossorigin="anonymous"></script>
  ```
- **Warum:** SRI stellt sicher, dass die Datei nicht manipuliert wurde (Supply-Chain-Attack-Schutz). Wenn der CDN kompromittiert wird, blockiert der Browser das manipulierte Script.
- **Test:** Alle externen `<script>` und `<link>` auf `integrity`-Attribut pruefen.

### 3RD-007 — Third-Party Performance-Budget
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Third-Party-Scripts verbrauchen zusammen weniger als 30% der gesamten Seitenladezeit und weniger als 100 KB JavaScript.
- **Warum:** Third-Party-Scripts sind der haeufigste Performance-Killer. Ein einzelnes Chat-Widget kann 300KB+ JS laden. Lighthouse Third-Party Summary zeigt den Impact.
- **Test:** Lighthouse > "Third-party code" Audit. Netzwerk-Tab auf Third-Party-Groesse filtern.

### 3RD-008 — Google Maps mit Consent oder Platzhalter
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Google Maps Embeds laden erst nach Cookie-Consent. Vor Consent: Statisches Kartenbild oder Platzhalter mit Hinweis "Klicken Sie, um Google Maps zu laden" und Datenschutz-Hinweis.
- **Warum:** Google Maps Embed uebertraegt sofort Daten an Google. Ohne Consent ein DSGVO-Verstoss. 2-Klick-Loesung ist der Standard.
- **Test:** Seite laden OHNE Cookie-Consent: Keine Requests an maps.googleapis.com? Platzhalter sichtbar?

### 3RD-009 — YouTube/Video-Embeds datenschutzkonform
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** YouTube-Embeds nutzen `youtube-nocookie.com` Domain und laden erst nach Consent. Platzhalter mit Vorschaubild vor Consent.
- **Warum:** Standard YouTube-Embed (youtube.com) setzt sofort Cookies und uebertraegt Daten. `youtube-nocookie.com` reduziert das Problem, laedt aber trotzdem Ressourcen.
- **Test:** Netzwerk-Tab auf youtube.com/youtube-nocookie.com Requests VOR Consent pruefen.

### 3RD-010 — Social-Media-Buttons als 2-Klick-Loesung
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Facebook-Like, Twitter-Share und aehnliche Social-Media-Widgets laden erst nach Nutzer-Interaktion (2-Klick per Shariff oder aehnlich). Vorher: Statische Icons mit Share-Links.
- **Warum:** Direkte Social-Media-Embeds laden sofort Tracking-Scripts und setzen Cookies. Ohne Consent ein DSGVO-Verstoss.
- **Test:** Netzwerk-Tab auf Requests an facebook.com, twitter.com, linkedin.com VOR Nutzer-Interaktion pruefen.

### 3RD-011 — Third-Party-Ausfallsicherheit
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Die Website funktioniert grundlegend auch wenn Third-Party-Services ausfallen (CDN down, Analytics nicht erreichbar, Chat-Widget offline).
- **Warum:** Third-Party-Ausfaelle sollten die Kernfunktionalitaet nicht beeintraechtigen. Wenn Analytics ausfaellt, muss die Website trotzdem funktionieren.
- **Test:** Third-Party-Domains in DevTools blockieren (Request Blocking) und Seitenfunktionalitaet pruefen.

---

## COULD-Checks (Exzellenz)

### 3RD-012 — Third-Party Inventar dokumentiert
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Eine Liste aller eingebundenen Third-Party-Services ist dokumentiert: Dienst, Anbieter, Zweck, Datenverarbeitung, AVV-Status, Performance-Impact.
- **Warum:** Ohne Inventar weiss niemand, welche Dienste aktiv sind. Bei DSGVO-Anfragen oder Security-Audits ist die Liste essentiell.
- **Test:** Third-Party-Inventar vorhanden und aktuell?

### 3RD-013 — Tag Manager korrekt konfiguriert
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Google Tag Manager (oder aehnlich) respektiert den Consent-Status. Tags feuern nur bei passender Einwilligung. Consent Mode v2 ist implementiert.
- **Warum:** Ein falsch konfigurierter Tag Manager umgeht das Cookie-Consent — Tags feuern trotz Ablehnung.
- **Test:** Tag Manager Container in Debug-Modus pruefen. Bei abgelehntem Consent: Keine Tags gefeuert?

### 3RD-014 — Facades fuer Heavy Embeds
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Schwere Embeds (YouTube, Google Maps, Chat-Widgets) nutzen Facade Pattern: Statisches Vorschaubild, das erst bei Klick den echten Embed laedt.
- **Warum:** YouTube Embed allein laedt 500KB+. Eine Facade spart diese Daten bis der Nutzer das Video wirklich sehen will. Lighthouse empfiehlt Facades.
- **Test:** Embeds pruefen: Laden sie sofort oder erst bei Interaktion?

### 3RD-015 — Auftragsverarbeitungsvertraege (AVV) vorhanden
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Fuer jeden Third-Party-Dienst, der personenbezogene Daten verarbeitet, ist ein Auftragsverarbeitungsvertrag (AVV) nach Art. 28 DSGVO abgeschlossen.
- **Warum:** Ohne AVV ist die Datenverarbeitung durch Dritte rechtswidrig. Google, Facebook, Mailchimp etc. bieten Standard-AVVs an.
- **Test:** Liste der AVVs gegen Third-Party-Inventar abgleichen.

### 3RD-016 — Regular Third-Party Audit
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Quartalsweiser Audit aller Third-Party-Services: Werden sie noch benoetigt? Sind sie aktuell? Gibt es Sicherheitsprobleme? Hat sich die Datenschutzlage geaendert?
- **Warum:** Third-Party-Services aendern ihre Datenschutzpraktiken, werden verkauft oder eingestellt. Regelmaeßiger Audit verhindert boese Ueberraschungen.
- **Test:** Letzte Audit-Dokumentation pruefen. Alle Services noch aktiv und noetig?
