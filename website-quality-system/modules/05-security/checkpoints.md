# Modul 05: Security & Datensicherheit

> HTTPS, Security Headers, CSP, XSS-Schutz, Cookie-Sicherheit, OWASP Top 10.
> 30 Checkpoints | Kategorie: Security

---

## MUST-Checks (Release-Blocker)

### SEC-001 — HTTPS aktiv
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Gesamte Website ist ueber HTTPS erreichbar. HTTP leitet per 301 auf HTTPS um.
- **Warum:** HTTPS schuetzt Daten in Transit (Login, Formulare, Cookies). Google bevorzugt HTTPS-Seiten. Browser zeigen "Nicht sicher" fuer HTTP.
- **Test:** HTTP-URL aufrufen — muss auf HTTPS umleiten. SSL-Labs Test fuer Zertifikatsgueltigkeit.

### SEC-002 — HSTS Header
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** `Strict-Transport-Security: max-age=31536000; includeSubDomains` Header ist gesetzt.
- **Warum:** HSTS zwingt den Browser, kuenftig immer HTTPS zu verwenden — schuetzt vor SSL-Stripping-Angriffen.
- **Test:** Response-Headers auf HSTS pruefen. max-age sollte >= 1 Jahr (31536000) sein.

### SEC-003 — X-Content-Type-Options
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** `X-Content-Type-Options: nosniff` Header ist gesetzt.
- **Warum:** Verhindert MIME-Type-Sniffing, bei dem Browser eine Datei als anderen Typ interpretieren (z.B. Text als JavaScript).
- **Test:** Response-Headers pruefen.

### SEC-004 — X-Frame-Options / CSP frame-ancestors
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** `X-Frame-Options: DENY` oder `Content-Security-Policy: frame-ancestors 'none'` ist gesetzt.
- **Warum:** Verhindert Clickjacking-Angriffe, bei denen die Seite in einem unsichtbaren Iframe eingebettet wird.
- **Test:** Response-Headers pruefen.

### SEC-005 — Referrer-Policy
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** `Referrer-Policy: strict-origin-when-cross-origin` (oder restriktiver) ist gesetzt.
- **Warum:** Verhindert, dass die vollstaendige URL (inkl. Parameter) an Drittseiten uebermittelt wird.
- **Test:** Response-Headers pruefen.

### SEC-006 — rel="noopener" bei target="_blank"
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Alle Links mit `target="_blank"` haben `rel="noopener"` (oder `rel="noopener noreferrer"`).
- **Warum:** Ohne `noopener` kann die geoeffnete Seite ueber `window.opener` die Ursprungsseite manipulieren (Tabnabbing).
- **Test:** Alle `<a target="_blank">` auf `rel="noopener"` pruefen.

### SEC-007 — Keine Inline-Event-Handler
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Kein `onclick="..."`, `onload="..."` oder aehnliche Inline-Event-Handler im HTML.
- **Warum:** Inline-Handler erfordern `unsafe-inline` in der CSP und erhoehen die XSS-Angriffsflaeche.
- **Test:** HTML nach `on*="` Attributen durchsuchen.

### SEC-008 — Keine javascript:-URLs
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Keine Links mit `href="javascript:..."`.
- **Warum:** JavaScript-URLs sind ein klassischer XSS-Vektor. CSP blockiert sie nicht zuverlaessig.
- **Test:** HTML nach `javascript:` in href-Attributen durchsuchen.

### SEC-009 — HTML-Escaping fuer User-Input
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Alle Nutzereingaben werden korrekt escaped: `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;`, `"` → `&quot;`, `'` → `&#x27;`.
- **Warum:** Fehlendes Escaping ermoeglicht Stored XSS — der gefaehrlichste XSS-Typ, da er alle Besucher betrifft.
- **Test:** Nutzereingaben mit `<script>alert(1)</script>` testen — muss als Text angezeigt werden.

### SEC-010 — Sichere Cookie-Attribute
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Session-Cookies haben `Secure`, `HttpOnly` und `SameSite=Strict` (oder `Lax`).
- **Warum:** `Secure` = nur HTTPS, `HttpOnly` = kein JS-Zugriff (XSS-Schutz), `SameSite` = CSRF-Schutz.
- **Test:** DevTools > Application > Cookies > Attribute pruefen.

### SEC-011 — CSRF-Schutz
- **Prioritaet:** MUST | **Schwere:** Kritisch
- **Pruefung:** Zustandsaendernde Requests (POST, PUT, DELETE) sind per CSRF-Token oder SameSite-Cookie geschuetzt.
- **Warum:** Ohne CSRF-Schutz koennen Angreifer Aktionen im Namen des eingeloggten Nutzers ausfuehren.
- **Test:** Formulare auf hidden CSRF-Token-Feld pruefen. API-Endpoints auf Token-Validation pruefen.

### SEC-012 — Rate Limiting
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Login-, Registrierungs- und Kontaktformular-Endpoints haben Rate Limiting (z.B. max. 5 Versuche pro Minute).
- **Warum:** Ohne Rate Limiting sind Brute-Force-Angriffe auf Passwoerter und Spam-Angriffe auf Formulare trivial.
- **Test:** Mehrere Requests in kurzer Zeit senden — muss mit 429 Too Many Requests antworten.

### SEC-013 — Input-Validierung mit Zod/Schema
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Alle API-Eingaben werden serverseitig gegen ein Schema (z.B. Zod) validiert. Nie nur clientseitige Validierung.
- **Warum:** Clientseitige Validierung kann umgangen werden. Server ist die letzte Verteidigungslinie.
- **Test:** API-Endpoints mit ungueltigen/uebergrossen Daten testen.

---

## SHOULD-Checks (Qualitaetsmerkmal)

### SEC-014 — Content-Security-Policy (CSP)
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Ein `Content-Security-Policy` Header definiert erlaubte Quellen fuer Scripts, Styles, Bilder etc.
- **Warum:** CSP ist die staerkste Verteidigung gegen XSS. Selbst bei einer XSS-Luecke wird eingeschleuster Code blockiert.
- **Test:** CSP-Header pruefen. Minimum: `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'`.

### SEC-015 — Permissions-Policy
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** `Permissions-Policy` Header schraenkt Browser-APIs ein (Kamera, Mikrofon, Geolocation etc.).
- **Warum:** Verhindert, dass eingebettete Drittanbieter-Inhalte auf sensible Browser-APIs zugreifen.
- **Test:** `Permissions-Policy: camera=(), microphone=(), geolocation=()` Header pruefen.

### SEC-016 — Subresource Integrity (SRI)
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Externe Scripts und Stylesheets haben `integrity` und `crossorigin` Attribute.
- **Warum:** SRI stellt sicher, dass CDN-gelieferte Dateien nicht manipuliert wurden. Schutz vor Supply-Chain-Angriffen.
- **Test:** Externe `<script>` und `<link rel="stylesheet">` auf integrity-Attribut pruefen.

### SEC-017 — Sichere Passwortspeicherung
- **Prioritaet:** SHOULD | **Schwere:** Kritisch
- **Pruefung:** Passwoerter werden mit bcrypt, scrypt oder Argon2 gehasht. Kein MD5, SHA1 oder plaintext.
- **Warum:** Bei einem Datenleck schuetzt starkes Hashing die Passwoerter der Nutzer.
- **Test:** Code-Review der Passwort-Speicherlogik. Bcrypt-Kosten >= 10.

### SEC-018 — SSL/TLS-Konfiguration
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Server unterstuetzt TLS 1.2+ (kein TLS 1.0/1.1). Starke Cipher Suites aktiv.
- **Warum:** Aeltere TLS-Versionen haben bekannte Schwachstellen (POODLE, BEAST).
- **Test:** SSL Labs Test (https://www.ssllabs.com/ssltest/). Mindestens Note "A".

### SEC-019 — Fehlerseiten ohne Stack Traces
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Fehlerseiten (500, 404) zeigen keine Stack Traces, Datenbankabfragen oder interne Pfade.
- **Warum:** Stack Traces verraten die verwendete Technologie und erleichtern gezielte Angriffe.
- **Test:** Fehlersituationen provozieren und Response-Body pruefen.

### SEC-020 — Keine sensiblen Daten in URLs
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** Keine Tokens, Passwoerter oder persoenliche Daten in URL-Parametern.
- **Warum:** URLs erscheinen in Server-Logs, Browser-Verlauf, Referrer-Headers und Analytics.
- **Test:** URLs auf sensible Daten pruefen (Session-IDs, API-Keys, Nutzer-IDs).

### SEC-021 — Sicheres File-Upload
- **Prioritaet:** SHOULD | **Schwere:** Hoch
- **Pruefung:** File-Uploads validieren Dateityp (Magic Bytes, nicht nur Extension), begrenzen Groesse und speichern ausserhalb des Web-Roots.
- **Warum:** Manipulierte Uploads (PHP als .jpg) koennen Remote Code Execution ermoeglichen.
- **Test:** Upload mit manipulierter Extension und zu grossen Dateien testen.

---

## COULD-Checks (Exzellenz)

### SEC-022 — Cross-Origin Headers (CORP/COEP/COOP)
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Cross-Origin-Resource-Policy, Cross-Origin-Embedder-Policy und Cross-Origin-Opener-Policy sind konfiguriert.
- **Warum:** Schuetzt vor Spectre-artigen Side-Channel-Angriffen und ermoeglicht SharedArrayBuffer.
- **Test:** Response-Headers auf CORP/COEP/COOP pruefen.

### SEC-023 — Trusted Types
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Trusted Types Policy ist via CSP aktiviert: `Content-Security-Policy: trusted-types ...`.
- **Warum:** Trusted Types verhindern DOM-basierte XSS-Angriffe durch typisierte DOM-Manipulationen.
- **Test:** CSP-Header auf `trusted-types` Direktive pruefen.

### SEC-024 — Security.txt
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** `/.well-known/security.txt` mit Kontaktinformationen fuer Sicherheitsforscher ist vorhanden.
- **Warum:** RFC 9116. Erleichtert verantwortungsvolle Offenlegung (Responsible Disclosure) von Schwachstellen.
- **Test:** `https://domain.de/.well-known/security.txt` aufrufen.

### SEC-025 — Dependency Audit
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** `npm audit` / `yarn audit` zeigt keine bekannten Schwachstellen in High/Critical.
- **Warum:** Abhaengigkeiten sind der haeufigste Angriffsvektor (Supply-Chain-Attacks).
- **Test:** `npm audit --production` ausfuehren. Lockfile auf bekannte CVEs pruefen.

### SEC-026 — DNSSEC aktiv
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Domain hat DNSSEC aktiviert.
- **Warum:** DNSSEC schuetzt vor DNS-Spoofing und -Hijacking.
- **Test:** Online DNSSEC-Checker verwenden.

### SEC-027 — Certificate Transparency Monitoring
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Certificate Transparency Logs werden ueberwacht fuer unberechtigte Zertifikatsausstellungen.
- **Warum:** Erkennt fruehzeitig, wenn jemand ein Zertifikat fuer die Domain faelscht.
- **Test:** CT-Monitoring-Service (z.B. certspotter) ist eingerichtet.

### SEC-028 — Content-Security-Policy Report-Only
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** CSP-Report-Only Header mit Report-URI/report-to fuer Monitoring aktiv.
- **Warum:** Ermoeglicht das Testen strengerer CSP-Regeln ohne Seitenbruch.
- **Test:** `Content-Security-Policy-Report-Only` Header pruefen.

### SEC-029 — Automatische Abhaengigkeits-Updates
- **Prioritaet:** COULD | **Schwere:** Mittel
- **Pruefung:** Dependabot, Renovate oder aehnlicher Service ist konfiguriert.
- **Warum:** Automatisierte Updates halten Abhaengigkeiten aktuell und schliessen Sicherheitsluecken zeitnah.
- **Test:** Renovate/Dependabot-Konfiguration im Repository pruefen.

### SEC-030 — CAA DNS Records
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** CAA DNS-Records begrenzen, welche CAs Zertifikate fuer die Domain ausstellen duerfen.
- **Warum:** CAA Records verhindern, dass beliebige CAs Zertifikate fuer die Domain ausstellen. (HTTP Public Key Pinning/HPKP ist seit 2018 deprecated und wird nicht mehr empfohlen.)
- **Test:** DNS CAA Records pruefen: `dig CAA domain.de`.
