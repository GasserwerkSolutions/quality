# Modul 15: Fehlerbehandlung & Robustheit

> 404-Seiten, Fehlermeldungen, Graceful Degradation, Offline-Fallback.
> 15 Checkpoints | Kategorie: Robustness

---

## MUST-Checks (Release-Blocker)

### ERR-001 — Custom 404-Seite vorhanden
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Bei nicht-existierenden URLs wird eine benutzerdefinierte 404-Seite angezeigt (nicht der Server-Default). Die 404-Seite enthaelt: verstaendliche Fehlermeldung auf Deutsch, Navigation/Header/Footer der Website, Link zur Startseite, optional Suchfunktion.
- **Warum:** Eine generische Server-404 ("Not Found") ist eine Sackgasse. Nutzer verlassen die Website sofort. Eine gute 404-Seite haelt Besucher und bietet Orientierung. Google bewertet die 404-Behandlung fuer Crawl-Qualitaet.
- **Test:** Beliebige nicht-existierende URL aufrufen (z.B. /asdfghjkl). HTTP-Status muss 404 sein (nicht 200!). Custom-Layout pruefen.
- **Fehler vermeiden:** Die 404-Seite muss den HTTP-Status 404 senden — nicht 200 mit "Seite nicht gefunden"-Text (das ist ein "Soft 404" und schlecht fuer SEO).

### ERR-002 — Keine leeren Links/Buttons
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Keine Links mit leerem `href=""` oder `href="#"` ohne JavaScript-Funktion. Keine Buttons ohne Text oder aria-label.
- **Warum:** Leere Links verwirren Nutzer und Screen Reader. `href="#"` springt zum Seitenanfang — das ist fast nie beabsichtigt. Leere Buttons sind nicht zugaenglich.
- **Test:** Alle Links auf leeren href pruefen. Alle Buttons auf Text oder aria-label pruefen.

### ERR-003 — Fehlerseiten mit korrektem HTTP-Status
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Fehlerseiten senden den korrekten HTTP-Statuscode: 404 fuer "nicht gefunden", 500 fuer Serverfehler, 301/302 fuer Weiterleitungen.
- **Warum:** Falsche Statuscodes verwirren Suchmaschinen. Ein 200 mit "Fehler"-Inhalt (Soft Error) verhindert, dass Google den Fehler erkennt.
- **Test:** Fehlersituationen provozieren und HTTP-Status in DevTools pruefen.

### ERR-004 — Keine sichtbaren Fehlermeldungen/Stack Traces
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Keine technischen Fehlermeldungen, Stack Traces, Datenbankfehler oder Debug-Informationen sind fuer Endnutzer sichtbar.
- **Warum:** Stack Traces verraten Technologie-Stack, Dateipfade und potenzielle Schwachstellen. Fuer Nutzer sind sie unverstaendlich und beunruhigend.
- **Test:** Fehlersituationen provozieren (ungueltige Formulareingaben, ungueltige URLs, ungueltige API-Requests). Keine technischen Details in der Response?

---

## SHOULD-Checks (Qualitaetsmerkmal)

### ERR-005 — Freundliche Fehlermeldungen
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Fehlermeldungen sind in verstaendlichem Deutsch formuliert, erklaeren was passiert ist und bieten eine Handlungsoption (z.B. "Leider konnten wir diese Seite nicht finden. Versuchen Sie es ueber unsere Startseite oder die Suche.").
- **Warum:** "Error 500: Internal Server Error" hilft niemandem. Freundliche Fehlermeldungen halten den Nutzer und bieten einen Ausweg.
- **Test:** Fehlermeldungen auf Verstaendlichkeit und Hilfsangebote pruefen.

### ERR-006 — 301-Redirects fuer geaenderte URLs
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Wenn URLs sich aendern (Redesign, Umbenennung), sind 301-Redirects von alten auf neue URLs eingerichtet.
- **Warum:** Ohne Redirects verlieren alte URLs ihr Google-Ranking und externe Links fuehren ins Leere. 301-Redirects uebertragen Ranking-Power.
- **Test:** Alte URLs aufrufen — muessen auf neue URLs weiterleiten (nicht auf die Startseite!).

### ERR-007 — Formular-Fehlerzustaende gestaltet
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Formulare haben gestaltete Fehlerzustaende: Fehlermeldung am Feld, Fehler-Summary oben, Fokus auf erstes fehlerhaftes Feld. Details in Modul 08 (Formulare).
- **Warum:** Ungestaltete Fehlerzustaende (Browser-Default Validation Bubble) sind auf Mobile schwer lesbar und nicht barrierefrei.
- **Test:** Formular mit leeren Pflichtfeldern absenden. Fehlerzustaende pruefen.

### ERR-008 — Graceful Degradation bei fehlendem JavaScript
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Die Website zeigt zumindest den Hauptinhalt auch ohne JavaScript (Progressive Enhancement). Kritische Informationen (Adresse, Oeffnungszeiten, Kontakt) sind im HTML enthalten.
- **Warum:** 1-2% der Nutzer haben JavaScript deaktiviert. Crawler (Google, Facebook) rendern teilweise ohne JavaScript. Statische HTML-Seiten (wie SiteBuildr-Output) sind hier im Vorteil.
- **Test:** JavaScript in DevTools deaktivieren. Ist der Hauptinhalt noch lesbar?

### ERR-009 — Ladeindikator bei asynchronen Aktionen
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Aktionen, die laenger als 300ms dauern, zeigen einen Ladeindikator (Spinner, Skeleton Screen, Progress Bar).
- **Warum:** Ohne Feedback denken Nutzer, die Seite sei abgestuerzt, und klicken erneut. Ein Ladeindikator signalisiert: "Etwas passiert."
- **Test:** Formular absenden, Seitenwechsel, Daten laden — ist ein Ladeindikator sichtbar?

### ERR-010 — Keine Mixed-Content-Warnungen
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Keine HTTP-Ressourcen (Bilder, Scripts, Stylesheets) werden auf einer HTTPS-Seite geladen.
- **Warum:** Mixed Content bricht das Schloss-Symbol im Browser und kann von Browsern blockiert werden. Manche Ressourcen werden gar nicht geladen.
- **Test:** DevTools > Console auf "Mixed Content" Warnungen pruefen.

---

## COULD-Checks (Exzellenz)

### ERR-011 — Offline-Fallback-Seite
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Bei fehlender Internetverbindung wird eine gestaltete Offline-Seite angezeigt (per Service Worker).
- **Warum:** Statt der Browser-Fehlermeldung sieht der Nutzer eine gebrandete Seite mit hilfreichen Informationen (z.B. Telefonnummer).
- **Test:** Netzwerk in DevTools auf "Offline" setzen und Seite neu laden.

### ERR-012 — Automatische Fehlerberichterstattung
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** JavaScript-Fehler werden automatisch an einen Error-Tracking-Service gemeldet (Sentry, LogRocket, Bugsnag).
- **Warum:** Fehler, die nur bei bestimmten Browsern/Geraeten auftreten, werden sonst nie entdeckt.
- **Test:** Error-Tracking-Integration pruefen.

### ERR-013 — Retry-Mechanismus bei Netzwerkfehlern
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Fehlgeschlagene API-Requests werden automatisch erneut versucht (mit exponential backoff), bevor ein Fehler angezeigt wird.
- **Warum:** Temporaere Netzwerkprobleme (3G/4G-Wechsel, kurze Unterbrechung) sollten nicht sofort als Fehler angezeigt werden.
- **Test:** Netzwerk-Throttling in DevTools und Verhalten bei fehlgeschlagenen Requests pruefen.

### ERR-014 — Fehlerseiten SEO-optimiert
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Die 404-Seite hat keinen `noindex`-Tag (Google soll sie nicht indexieren, was ueber den 404-Status automatisch geschieht) und verlinkt zu den wichtigsten Seiten der Website.
- **Warum:** Eine gut verlinkte 404-Seite leitet Nutzer weiter und verteilt Link Juice.
- **Test:** 404-Seite auf interne Links und Suchfunktion pruefen.

### ERR-015 — Monitoring und Alerting
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Ein Uptime-Monitoring-Service prueft die Website regelmaessig auf Erreichbarkeit und alarmiert bei Ausfaellen.
- **Warum:** Ohne Monitoring bemerkt man Ausfaelle erst, wenn Kunden sich beschweren — oft Stunden spaeter.
- **Test:** Monitoring-Service (UptimeRobot, Pingdom, StatusCake) konfiguriert? Alerting-Kanal (E-Mail, Slack) eingerichtet?
