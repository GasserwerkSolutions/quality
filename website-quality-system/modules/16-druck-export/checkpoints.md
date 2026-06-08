# Modul 16: Druck & Export

> Print-CSS, URL-Anzeige, Seitenumbrueche, Farbanpassung, druckfreundliche Ausgabe.
> 12 Checkpoints | Kategorie: Design

---

## MUST-Checks (Release-Blocker)

### PRINT-001 — Grundlegendes Print-Stylesheet
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Ein `@media print` Stylesheet (inline oder extern) existiert, das mindestens Navigation, Footer-Navigation, Cookie-Banner und andere UI-Elemente ausblendet.
- **Warum:** Ohne Print-CSS druckt der Browser die Website 1:1 — inklusive Navigation, Sidebar, Cookie-Banner und Buttons. Das verschwendet Papier und Tinte und ist fuer den Nutzer unbrauchbar.
- **Test:** Seite drucken (Strg+P) oder Print-Vorschau oeffnen. Navigation, Cookie-Banner und interaktive Elemente sollten ausgeblendet sein.

### PRINT-002 — Hauptinhalt druckbar
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Der `<main>`-Inhalt wird vollstaendig im Druck dargestellt — keine abgeschnittenen Texte, keine per CSS versteckten Inhalte, die nur am Bildschirm sichtbar sind.
- **Warum:** Nutzer drucken Rezepte, Wegbeschreibungen, Kontaktdaten, Anleitungen und Angebote. Wenn der Inhalt nicht druckbar ist, ist die Website fuer diesen Anwendungsfall unbrauchbar.
- **Test:** Print-Vorschau pruefen — ist der gesamte Hauptinhalt sichtbar und lesbar?

### PRINT-003 — Lesbare Schrift im Druck
- **Prioritaet:** MUST | **Schwere:** Hoch
- **Pruefung:** Schriftgroesse fuer den Druck ist mindestens 12pt. Schriftfarbe ist Schwarz auf Weiss. Keine helle Schrift auf hellem Hintergrund im Druck.
- **Warum:** Bildschirmschriften (z.B. graue Schrift auf weissem Grund) sind im Druck kaum lesbar. Drucker geben Farben anders wieder als Monitore.
- **Test:** Print-Vorschau pruefen — ist der Text in Schwarz auf Weiss? Mindestens 12pt?

---

## SHOULD-Checks (Qualitaetsmerkmal)

### PRINT-004 — URLs nach Links anzeigen
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Im Druck werden Link-URLs nach dem Linktext angezeigt: `a[href]:after { content: " (" attr(href) ")"; }`. Ausnahme: Interne Anker-Links und JavaScript-Links ausschliessen.
- **Warum:** Im gedruckten Dokument sind Links nicht klickbar. Ohne URL-Anzeige geht die Link-Information verloren.
- **Test:** Print-Vorschau pruefen — werden URLs nach Links angezeigt?

### PRINT-005 — Seitenumbrueche sinnvoll gesetzt
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** `page-break-before` / `break-before` fuer grosse Abschnitte. `page-break-inside: avoid` / `break-inside: avoid` fuer Bilder, Tabellen und zusammengehoerige Bloecke. Ueberschriften nicht am Seitenende (orphaned headers).
- **Warum:** Ohne Seitenumbruch-Steuerung reisst der Browser mitten durch Bilder, Tabellen und Ueberschriften.
- **Test:** Mehrseitige Print-Vorschau pruefen — brechen Inhalte sinnvoll um?

### PRINT-006 — Hintergrundfarben und -bilder entfernt
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Dunkle Hintergrundfarben und dekorative Hintergrundbilder werden im Druck entfernt (`background: none !important`).
- **Warum:** Hintergrundfarben verbrauchen massiv Tinte/Toner und machen Text auf manchen Druckern unlesbar. Browser drucken Hintergruende standardmaessig nicht — aber wenn sie es tun, sollte das CSS es verhindern.
- **Test:** Print-Vorschau pruefen — keine grossen Farbflaechen?

### PRINT-007 — Bilder in angemessener Groesse
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Bilder im Druck haben eine maximale Breite (`max-width: 100%`), damit sie nicht ueber den Seitenrand ragen. Grosse Hero-Images ggf. verkleinern oder ausblenden.
- **Warum:** Bilder, die ueber den Druckrand ragen, werden abgeschnittenen.
- **Test:** Print-Vorschau pruefen — passen alle Bilder auf die Seite?

### PRINT-008 — Interaktive Elemente ausgeblendet
- **Prioritaet:** SHOULD | **Schwere:** Mittel
- **Pruefung:** Buttons, Formulare, Videoplayer, Karussells, Akkordeons (geoeffnet!) und andere interaktive Elemente sind im Druck sinnvoll behandelt: entweder ausgeblendet oder in statischer Form dargestellt.
- **Warum:** Ein "Jetzt anfragen"-Button ist auf Papier nutzlos. Ein zugeklapptes Akkordeon verbirgt im Druck den Inhalt.
- **Test:** Print-Vorschau pruefen — sind Akkordeons aufgeklappt? Sind nutzlose Buttons ausgeblendet?

---

## COULD-Checks (Exzellenz)

### PRINT-009 — Kopf-/Fusszeile im Druck
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Gedruckte Seiten haben eine Kopf-/Fusszeile mit Website-URL und/oder Firmenname per `@page` Margin oder Header/Footer.
- **Warum:** Auf gedruckten Seiten fehlt ohne Kopfzeile der Bezug zur Website. Besonders bei mehrseitigen Ausdrucken ist die Zuordnung wichtig.
- **Test:** Print-Vorschau pruefen — ist die Website-URL sichtbar?

### PRINT-010 — QR-Code fuer URL im Druck
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Im Druck wird ein QR-Code angezeigt, der zur aktuellen Seite fuehrt.
- **Warum:** Gedruckte Seiten mit QR-Code ermoeglichen den schnellen Ruecksprung zur digitalen Version. Besonders nuetzlich fuer Flyer, Angebote und Rechnungen.
- **Test:** QR-Code im Print-Stylesheet vorhanden?

### PRINT-011 — A4-optimiertes Layout
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Das Print-Layout ist fuer A4-Papier (210mm x 297mm) optimiert mit angemessenen Seitenraendern.
- **Warum:** A4 ist das Standardformat in Deutschland/Europa. Optimiertes Layout nutzt den Platz besser.
- **Test:** `@page { size: A4; margin: 2cm; }` im Print-CSS vorhanden?

### PRINT-012 — PDF-Export-Funktion
- **Prioritaet:** COULD | **Schwere:** Niedrig
- **Pruefung:** Die Website bietet eine "Als PDF speichern"-Funktion fuer relevante Inhalte (Angebote, Rezepte, Anleitungen).
- **Warum:** Manche Nutzer bevorzugen PDF gegenueber dem direkten Browserdruck. PDFs sind portabel und lassen sich archivieren.
- **Test:** PDF-Export-Button vorhanden? Generiertes PDF geprueft?
