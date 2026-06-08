# Scoring-System — Website Quality System v1.0

> Detaillierte Dokumentation des Bewertungssystems, der Gewichtung und der Zertifizierungslogik.

---

## Grundprinzip

Das Scoring-System basiert auf drei Saeulen:

1. **Prioritaeten** — Wie wichtig ist der Check? (MUST / SHOULD / COULD)
2. **Gewichtung** — Wie stark zaehlt der Check im Score? (3 / 2 / 1)
3. **Zertifizierung** — Wann ist eine Website "zertifiziert"?

---

## Prioritaetsstufen (nach RFC 2119)

| Stufe | Gewicht | Bedeutung | Konsequenz bei Nicht-Erfuellung |
|-------|---------|-----------|--------------------------------|
| **MUST** | 3 | Release-Blocker | Website darf NICHT live gehen |
| **SHOULD** | 2 | Qualitaetsmerkmal | Deutlich sichtbare Verbesserung, kein Blocker |
| **COULD** | 1 | Exzellenz | Hebt die Website von der Konkurrenz ab |

### Verteilung (380 Checkpoints)

| Stufe | Anzahl | Anteil | Gewichtete Punkte |
|-------|--------|--------|-------------------|
| MUST | 131 | 34% | 393 (131 × 3) |
| SHOULD | 142 | 37% | 284 (142 × 2) |
| COULD | 107 | 28% | 107 (107 × 1) |
| **Gesamt** | **380** | **100%** | **784** |

---

## Score-Berechnung

### Modul-Score

```
Modul-Score = (Summe gewichteter bestandener Checks / Summe gewichteter Gesamt-Checks) × 100
```

**Beispiel Modul "Accessibility" (35 Checks):**
- 13 MUST (Gewicht 3) = 39 gewichtete Punkte
- 14 SHOULD (Gewicht 2) = 28 gewichtete Punkte
- 8 COULD (Gewicht 1) = 8 gewichtete Punkte
- Gesamt: 75 gewichtete Punkte

Wenn 13 MUST + 10 SHOULD + 3 COULD bestanden:
```
Score = (13×3 + 10×2 + 3×1) / (13×3 + 14×2 + 8×1) × 100
      = (39 + 20 + 3) / (39 + 28 + 8) × 100
      = 62 / 75 × 100
      = 82.7%
```

### Gesamt-Score

**Offizielle Methode:** Durchschnitt aller Modul-Scores (jedes Modul zaehlt gleich):

```
Gesamt-Score = Summe aller Modul-Scores / Anzahl Module
```

> **Hinweis:** Alternativ kann der Score auch global ueber alle Checks berechnet werden:
> `(Summe ALLER gewichteten bestandenen Checks / Summe ALLER gewichteten Checks) × 100`.
> Diese Variante gewichtet Module mit mehr Checks staerker. Die Modul-Durchschnitts-Methode
> wird als Standard empfohlen, da sie Module gleichwertig behandelt.

---

## Zertifizierung

### Bedingungen

Eine Website erhaelt das **Qualitaets-Zertifikat** wenn BEIDE Bedingungen erfuellt sind:

1. **Alle MUST-Checks bestanden** (131/131 = 100% MUST-Quote)
2. **Gesamt-Score >= 90%**

### Qualitaetsstufen

| Stufe | Badge | Score | MUST-Quote | Bedeutung |
|-------|-------|-------|------------|-----------|
| **Platin** | ★★★★★ | >= 95% | 100% | Herausragend — Best-in-Class Website |
| **Gold** | ★★★★ | >= 90% | 100% | Zertifiziert — Professionelle Qualitaet |
| **Silber** | ★★★ | >= 80% | >= 90% | Gut — nahe an Zertifizierung, wenige MUST fehlen |
| **Bronze** | ★★ | >= 70% | >= 80% | Akzeptabel — deutlicher Verbesserungsbedarf |
| **Nicht bestanden** | ★ | < 70% | beliebig | Grundlegende Maengel — Ueberarbeitung noetig |

### Was bedeutet "MUST-Quote"?

```
MUST-Quote = Bestandene MUST-Checks / Alle MUST-Checks × 100
```

- **Gold/Platin:** 100% MUST-Quote (alle 131 MUST bestanden)
- **Silber:** >= 90% MUST-Quote (max. 13 MUST nicht bestanden) UND Score >= 80%
- **Bronze:** >= 80% MUST-Quote (max. 26 MUST nicht bestanden) UND Score >= 70%
- **Nicht bestanden:** Score < 70% (unabhaengig von MUST-Quote)

---

## Modul-Gewichtung

Alle Module werden gleich gewichtet im Gesamt-Score. Die Logik:
- Jeder Check zaehlt gleich innerhalb seiner Prioritaet
- Module mit mehr Checks haben mehr absolute Punkte, aber der Modul-Score normalisiert auf 0-100%
- Der Gesamt-Score mittelt ueber alle Module

### Optionale Modul-Relevanz

Nicht alle Module sind fuer jede Website gleich relevant:

| Website-Typ | Relevante Module | Optionale Module |
|-------------|-----------------|-----------------|
| KMU-Website | 01-07, 09-15, 17-18 | 08, 13, 16 |
| Blog/Magazin | 01-07, 09-13, 15 | 08, 14, 16, 17, 18 |
| Online-Shop | Alle Module relevant | — |
| Landing Page | 01-07, 09, 11-12, 14 | 08, 10, 13, 15-18 |

---

## Schweregrade (fuer Priorisierung)

Innerhalb jeder Prioritaet gibt es Schweregrade zur Priorisierung der Behebung:

| Schweregrad | Symbol | Bedeutung |
|-------------|--------|-----------|
| **Kritisch** | 🔴 | Sofort beheben — Sicherheitsrisiko, Rechtsverstoss oder kompletter Funktionsverlust |
| **Hoch** | 🟠 | Vor Go-Live beheben — deutlich sichtbare Auswirkung auf Nutzer |
| **Mittel** | 🟡 | Zeitnah beheben — verbessert Qualitaet merklich |
| **Niedrig** | 🟢 | Bei Gelegenheit — Nice-to-have, Feinschliff |

### Priorisierungs-Matrix

```
               Kritisch    Hoch       Mittel     Niedrig
MUST         → P1 SOFORT  → P1 VOR   → P2 BALD  → P3 SPAETER
                            GO-LIVE
SHOULD       → P2 VOR     → P2 BALD  → P3       → P4
                GO-LIVE
COULD        → P3 BALD    → P3       → P4       → P5 BACKLOG
```

---

## Beispiel-Bewertung

### Schreiner-Website (Handwerker KMU)

**Modul-Scores:**
| Modul | Score | MUST |
|-------|-------|------|
| 01 Struktur | 96% | 11/11 ✓ |
| 02 Accessibility | 88% | 12/13 (1 fehlt) |
| 03 Performance | 92% | 11/11 ✓ |
| 04 SEO | 94% | 12/12 ✓ |
| 05 Security | 85% | 12/13 (1 fehlt) |
| 06 Responsive | 90% | 7/7 ✓ |
| 07 Typografie | 95% | 5/5 ✓ |
| 08 Formulare | 82% | 7/7 ✓ |
| 09 Medien | 88% | 5/5 ✓ |
| 10 Navigation | 91% | 7/7 ✓ |
| 11 Recht | 93% | 10/10 ✓ |
| 12 Content | 85% | 5/5 ✓ |
| 13 i18n | 90% | 4/4 ✓ |
| 14 Vertrauen | 92% | 6/6 ✓ |
| 15 Fehler | 80% | 4/4 ✓ |
| 16 Druck | 75% | 3/3 ✓ |
| 17 Animation | 88% | 4/4 ✓ |
| 18 Third-Party | 86% | 5/5 ✓ |

**Gesamt-Score:** 89% (Durchschnitt)
**MUST-Quote:** 129/131 = 98.5%
**Ergebnis:** **Silber** (Score knapp unter 90%, 2 MUST nicht bestanden)
**Empfehlung:** 2 fehlende MUST beheben → Gold/Zertifizierung

---

## Reporting

### Minimal-Report (Zusammenfassung)

```
Website: www.schreiner-mueller.de
Datum: 12.02.2026
Score: 89% (Silber)
MUST: 129/131 (98.5%)
Zertifiziert: Nein (2 MUST fehlen, Score < 90%)
```

### Standard-Report (Modul-Uebersicht)

Fuer jedes Modul:
- Modul-Score (%)
- MUST bestanden / MUST gesamt
- Nicht bestandene Checks mit Empfehlung

### Detail-Report (vollstaendig)

Fuer jeden Check:
- Status (bestanden / nicht bestanden / nicht anwendbar)
- Prioritaet und Schweregrad
- Fundstelle / Beweis
- Empfehlung zur Behebung

---

## Vergleich mit bestehendem SiteBuildr-Validator

| Eigenschaft | SiteBuildr Validator | Dieses System |
|-------------|---------------------|---------------|
| Checkpoints | 55 | 380 |
| Module | 9 | 18 |
| Prioritaeten | MUST, SHOULD | MUST, SHOULD, COULD |
| Gewichtung | 3, 2, 1 | 3, 2, 1 (identisch) |
| Zertifizierung | MUST 100% + Score >= 90% | MUST 100% + Score >= 90% (identisch) |
| Qualitaetsstufen | 1 (Zertifiziert/Nicht) | 5 (Platin bis Nicht bestanden) |
| Validierung | Automatisch (Regex) | Automatisch + Manuell + LLM |
| Abdeckung | HTML-Output | Gesamte Website |
| Rechts-Checks | 5 | 28 |
| Schweregrade | high/medium/low | Kritisch/Hoch/Mittel/Niedrig |
