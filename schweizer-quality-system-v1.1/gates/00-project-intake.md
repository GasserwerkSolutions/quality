# Gate 0 — PROJECT INTAKE (Setup)

**Ziel:** Projekt so aufsetzen, dass die Quality Gates später schnell und reproduzierbar durchlaufen.

> Empfehlung: Lege dieses Paket im Repo als Ordner **`quality/`** ab (statt mit Versionsnamen), damit Pfade in Doku/CI stabil bleiben.

## MUST

### Profil & Budgets
- [ ] Profil gewählt (`profiles/*.yml`) und im Projekt verlinkt
- [ ] Kritische Templates definiert (z. B. Home, Service, Kontakt, Blog)
- [ ] Third-Party Inventar erstellt (Tracking, Maps, Chat, Widgets): **wer**, **wo**, **wann**, **warum**

### Mess-Setup
- [ ] Lighthouse Zielwerte festgelegt (aus Profil)
- [ ] Tooling festgelegt (mind. Lighthouse + PSI + Validator)
- [ ] Evidence-Pfad angelegt: `quality/evidence/YYYY-MM-DD/` (pro Release/Meilenstein)

### Compliance/Legal (projektabhängig)
- [ ] Impressum/Datenschutz Ansprechpartner geklärt
- [ ] Tracking/Consent-Ansatz definiert (wenn Analytics)
- [ ] Formdaten-Fluss (E-Mail/CRM) dokumentiert

## SHOULD

- [ ] CI Plan grob: Link-Check → Lighthouse → A11y Check (später als Gate)
- [ ] Verantwortliche Rollen festgelegt (Owner/Reviewer)
- [ ] Brand Asset Plan: Logo/Favicon/OG Images (damit es nicht „am Schluss“ passiert)
