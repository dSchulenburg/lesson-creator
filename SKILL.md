---
name: lesson-creator
description: Vollständiges Unterrichts-Produktionssystem — vom Arbeitsblatt bis zum fertigen Moodle-Kurs. Recherchiert Quellen, plant Didaktik (Storytelling, Differenzierung, Bloom), produziert HTML5/React-Materialien mit Multimedia (Media Factory), prüft Qualität und publiziert auf Moodle, Lernmodule-Portal, Social Media. H5P nur bei Tracking-Bedarf.
---

# Lesson Creator

Vollständiges Unterrichts-Produktionssystem für berufliche Lernsituationen. Vom einzelnen Arbeitsblatt bis zum kompletten Moodle-Kurs mit Multimedia.

## Scope: Was kann der Lesson Creator?

| Größe | Beispiel | Schritte |
|-------|----------|----------|
| **Klein** | Einzelnes Arbeitsblatt | Recherche → Didaktik → Produktion |
| **Mittel** | Lernsituation (12 UStd) | Alle 10 Schritte |
| **Groß** | Kompletter Moodle-Kurs / Lernmodul | Alle 10 Schritte + Multi-Plattform-Distribution |

## Zielplattformen

| Plattform | Typ | Format |
|-----------|-----|--------|
| **Moodle** | LMS | Pages, Labels, H5P-Activities, Quizze |
| **lernmodule.dirk-schulenburg.net** | Lernportal | HTML/React SPA, iframe-Einbettung |
| **Mastodon** | Social Media | Teaser-Text + Bild/Infografik + Link |
| **Instagram** | Social Media | Karussell-Posts, Infografik-Slides, Reels |

## Technologie-Entscheidung (VERBINDLICH)

### Standard: HTML5 / CSS / JavaScript / React + Vite
Alle interaktiven Komponenten (Quizze, Flashcards, Drag&Drop, Simulationen, Rechner) werden als **HTML5/CSS/JS oder React/Vite** erstellt. Das gibt volle Kontrolle über Design, Verhalten und Deployment.

### Ausnahme: H5P — nur bei konkretem Grund
H5P **nur** verwenden wenn:
- **Nachverfolgung/Benotung** über Moodle Gradebook nötig ist (xAPI-Reporting)
- **Spezielle Inhaltstypen** die in HTML5 unverhältnismäßig aufwändig wären:
  - Interactive Video (Zeitmarken-basierte Fragen im Video)
  - Branching Scenario (komplexe Entscheidungsbäume mit Tracking)
- Der User **explizit H5P anfordert**

> **Im Zweifel: HTML5/React.** Immer.

## Wann nutzen

- Neue Lernsituation aus einem Lernfeld erstellen
- Arbeitsblätter mit echten Eingabefeldern (Input/Textarea) generieren
- Interaktive Komponenten als HTML5/CSS/JS oder React/Vite
- Excel-Vorlagen für Berechnungen
- Übersichtsseiten mit Navigation
- Material in Moodle-Kurs hochladen

## Output-Struktur

```
lesson-creator/output/[LF]_[LS]/
├── recherche.md                  # Schritt 1: Quellenrecherche
├── didaktik.md                   # Schritt 2: Didaktische Architektur
├── index.html                    # Übersichtsseite mit Links
├── [Nr]a_[Einstieg].html        # Problemsituation
├── [Nr]b_Dossier_[Thema].html   # Infomaterial
├── [Nr]c_UEB_[Thema].html       # Übungsaufgaben
├── [Nr]d_[Fallmaterial].html    # Fallstudie/Angebote
├── [Nr]e_[Arbeitsblatt].html    # Arbeitsblatt
├── ...
├── [Nr]k_Checkliste.html        # Selbstcheck
├── interactive/
│   ├── *.html                   # Standalone HTML5/JS-Komponenten
│   ├── react-app/               # React/Vite-App (falls nötig)
│   └── h5p/                     # H5P nur bei Tracking-Bedarf
│       ├── *.h5p
│       └── upload_all_h5p.ps1
├── media/
│   ├── infographics/            # SVG-Infografiken (Media Factory)
│   ├── images/                  # Pexels-Fotos, AI-Bilder
│   ├── audio/                   # Kokoro TTS Narration
│   └── social/                  # Mastodon/Instagram-Assets
├── excel/
│   ├── *.xlsx                   # Excel-Vorlagen
│   └── create_excel_templates.py
└── redaktion.md                  # Schritt 9: Qualitätsprüfung + Publish-Log
```

## HTML-Arbeitsblatt-Pattern

### Grundstruktur mit Eingabefeldern

```html
<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <title>[Titel]</title>
    <style>
        @page { size: A4; margin: 1.5cm; }
        body {
            font-family: Arial, Helvetica, sans-serif;
            font-size: 10pt;
            line-height: 1.5;
            color: #333;
            max-width: 800px;
            margin: 0 auto;
            padding: 15px;
        }
        .header {
            display: flex;
            justify-content: space-between;
            border-bottom: 2px solid #003366;
            padding-bottom: 8px;
            margin-bottom: 15px;
        }
        .header h1 { color: #003366; font-size: 13pt; margin: 0; }

        /* Eingabefelder */
        input[type="text"] {
            border: 1px solid #ccc;
            border-radius: 4px;
            padding: 4px 6px;
            font-size: 10pt;
            background: #fffef0;
            text-align: center;
        }
        input[type="text"]:focus {
            outline: none;
            border-color: #0077b6;
            background: #fff;
        }
        .name-input {
            border: none;
            border-bottom: 1px solid #333;
            background: transparent;
            width: 150px;
        }

        /* Tabellen */
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 10px 0;
        }
        th, td {
            border: 1px solid #333;
            padding: 6px 8px;
        }
        th {
            background: #003366;
            color: white;
        }
        .input-cell {
            background: white;
            padding: 3px;
        }
        .input-cell input[type="text"] {
            width: 90%;
        }

        /* Info-Boxen */
        .info-box {
            background: #e8f4f8;
            border-left: 4px solid #0077b6;
            padding: 10px;
            margin: 10px 0;
        }
        .tip-box {
            background: #d4edda;
            border-left: 4px solid #28a745;
            padding: 10px;
            margin: 10px 0;
        }
        .warning-box {
            background: #fff3cd;
            border-left: 4px solid #ffc107;
            padding: 10px;
            margin: 10px 0;
        }

        /* Page Sections für Print */
        .page-section {
            margin-bottom: 20px;
        }

        /* ===== PRINT STYLES ===== */
        @media print {
            body { padding: 0; margin: 0 auto; }

            .page-section.page-break-after {
                page-break-after: always;
            }

            /* Farben erhalten */
            th, .info-box, .tip-box, .warning-box {
                -webkit-print-color-adjust: exact;
                print-color-adjust: exact;
            }

            /* Eingabefelder für Print */
            input[type="text"], textarea {
                border: none !important;
                border-bottom: 1px solid #333 !important;
                background: transparent !important;
            }
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>[Titel]</h1>
        <div style="text-align: right; font-size: 9pt;">
            [LF] [LS] | Station [N]<br>
            Name: <input type="text" class="name-input" placeholder="">
        </div>
    </div>

    <!-- Inhalt hier -->

</body>
</html>
```

### Eingabefeld-Typen

| Typ | HTML | Verwendung |
|-----|------|------------|
| Kurzer Text | `<input type="text" placeholder="0,00 EUR">` | Zahlen, kurze Antworten |
| Langer Text | `<textarea placeholder="..."></textarea>` | Berechnungen, Begründungen |
| In Tabelle | `<td class="input-cell"><input type="text"></td>` | Vergleichstabellen |
| Name/Datum | `<input type="text" class="name-input">` | Header |

### Page Breaks für PDF

```html
<!-- Erste Seite -->
<div class="page-section page-break-after">
    <h2>Schritt 1</h2>
    ...
</div>

<!-- Zweite Seite -->
<div class="page-section page-break-after">
    <h2>Schritt 2</h2>
    ...
</div>

<!-- Letzte Seite (kein break) -->
<div class="page-section">
    <h2>Ergebnis</h2>
    ...
</div>
```

## Material-Typen

| Nr-Suffix | Typ | Beschreibung | Template |
|-----------|-----|--------------|----------|
| a | Einstieg | Problemsituation, E-Mail, Auftrag | Mail, Memo |
| b, f | Dossier | Infomaterial, Fachtexte | Info-Box, Definitionen |
| c, j | Übung | Aufgaben mit Eingabefeldern | Input-Tabellen |
| d | Fallmaterial | Angebote, Belege, Dokumente | Tabellen |
| e, g | Arbeitsblatt | Strukturierte Aufgaben | Kalkulations-Tabellen |
| h | Vorlage | Templates zum Ausfüllen | Formular |
| i | Bewertung | Kriterienkatalog | Bewertungstabelle |
| k | Checkliste | Selbsteinschätzung | Checkbox-Liste |

## Interaktive Komponenten

### Standard: HTML5 / CSS / JS / React + Vite

Interaktive Elemente werden als eigenständige Web-Komponenten erstellt:

| Komponenten-Typ | Technologie | Beispiel |
|-----------------|-------------|----------|
| Quiz / Multiple Choice | HTML5 + JS | Single-file `quiz.html` mit State-Management |
| Flashcards | HTML5 + CSS Flip | Animierte Karten mit localStorage-Fortschritt |
| Drag & Drop | HTML5 Drag API oder React DnD | Zuordnungsaufgaben, Sortierungen |
| Rechner / Kalkulation | React + Vite | Bezugskalkulation mit Live-Validierung |
| Simulation | React + Vite | Geschäftsprozess-Simulation |
| Lückentext | HTML5 + JS | Input-Felder mit Sofort-Feedback |
| Zeitstrahl / Sortierung | HTML5 + JS | Drag-Sortierung mit Feedback |

**Deployment:** 2-fach (Moodle als Page/iframe + lernmodule.dirk-schulenburg.net)

### Ausnahme: H5P (nur bei Tracking oder Interactive Video)

H5P **nur** wenn:
1. **Moodle Gradebook** die Ergebnisse tracken muss (xAPI-Reporting)
2. **Interactive Video** mit Zeitmarken-Fragen
3. **Branching Scenario** mit komplexen Entscheidungsbäumen + Tracking
4. User **explizit H5P** anfordert

```python
# Nur wenn H5P wirklich nötig ist:
from h5p_generator import create_multi_choice, THEMES

result = create_multi_choice(
    "Quiz-Titel",
    questions=[...],
    "output_name",
    style=THEMES['education']
)
```

H5P-Upload nach Moodle:
```
moodle_upload_h5p → moodle_create_h5p_activity
```

## Excel-Vorlagen

### Template-Script

```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Border, Side

def create_template():
    wb = Workbook()
    ws = wb.active
    ws.title = "Vorlage"

    # Header
    header_fill = PatternFill(start_color="003366", fill_type="solid")
    for col, header in enumerate(["A", "B", "C"], 1):
        cell = ws.cell(row=1, column=col, value=header)
        cell.fill = header_fill
        cell.font = Font(color="FFFFFF", bold=True)

    wb.save("Vorlage.xlsx")
```

## Index-Seite

Die `index.html` enthält:

1. **Header** mit Metadaten (Lernfeld, Zeit, Ausbildungsjahr)
2. **Ausgangssituation** mit Lernzielen
3. **Phasen** als Karten mit Material-Links
4. **H5P-Hinweise** (in Moodle)
5. **Footer** mit Moodle-Link

### Material-Karten

```html
<a href="05c_UEB_Bezugskalkulation.html" class="material-card">
    <span class="type type-uebung">Übung</span>
    <h4>05c: Übungen Bezugskalkulation</h4>
    <p>Praktische Übungsaufgaben mit Eingabefeldern</p>
</a>
```

### Typ-Badges

```css
.type-info { background: #e3f2fd; color: #1565c0; }
.type-uebung { background: #e8f5e9; color: #2e7d32; }
.type-arbeitsblatt { background: #fff3e0; color: #ef6c00; }
.type-fallmaterial { background: #fce4ec; color: #c2185b; }
.type-bewertung { background: #f3e5f5; color: #7b1fa2; }
.type-checkliste { background: #e0f2f1; color: #00796b; }
```

## Moodle-Integration

### Kursabschnitt erstellen

```
1. moodle_create_section (optional, falls neuer Abschnitt)
2. moodle_create_label (Phasen-Überschriften)
3. moodle_create_page (HTML-Inhalte als Page)
4. moodle_upload_h5p + moodle_create_h5p_activity (interaktive Elemente)
```

### ⚠️ KRITISCH: Umlaute als HTML-Entities

Bei allen Moodle MCP Aufrufen:

| Zeichen | Entity |
|---------|--------|
| ä | `&auml;` |
| ö | `&ouml;` |
| ü | `&uuml;` |
| ß | `&szlig;` |
| Ä | `&Auml;` |
| Ö | `&Ouml;` |
| Ü | `&Uuml;` |

## Workflow: Neue Lernsituation

### Schritt 1: Recherche (PFLICHT — vor jeder Materialerstellung)

Bevor Material erstellt wird, wird das Thema breit recherchiert. Ziel: fachlich fundiert, praxisnah, mit Best Practices.

#### 1a. Suchauftrag klären

```yaml
recherche:
  thema: "Angebotsvergleich / Bezugskalkulation"
  lernfeld: LF02
  zielgruppe: "Kaufleute Groß-/Außenhandel, 1. Ausbildungsjahr"
  tiefe: detailliert          # überblick | detailliert
  quellen_art:                # was wird gesucht?
    - Fachinhalte & Definitionen
    - Praxisbeispiele & Fallstudien
    - Best Practices (didaktisch)
    - Gelungene Unterrichtsbeispiele
    - Aktuelle Branchenzahlen/Statistiken
```

#### 1b. Quellensuche durchführen

**Quellenregel (VERBINDLICH, gilt für alle Tabellen darunter)**

Das Ergebnis dieses Skills wird als OER unter CC BY 4.0 veröffentlicht. Deshalb:

1. Quellen dienen der **Orientierung** an Systematik, Begriffen, Prüfungsformaten und Zahlenrahmen. Es wird **kein Text, keine Aufgabe, keine Beispielrechnung und keine Zahlenreihe übernommen oder nachgebaut**, auch nicht umformuliert.
2. Wörtliche Zitate nur aus Quellen mit CC-Lizenz oder gemeinfrei, immer mit Quellenangabe und Lizenz (TASL: Titel, Autor, Quelle, Lizenz).
3. Quellen, die die KI **nicht selbst lesen kann** (gedruckte Lehrbücher, Bezahlinhalte), werden **nicht aus dem Gedächtnis wiedergegeben**. Aus ihnen wird höchstens die Gliederung oder Begriffsliste als Vollständigkeitsprüfung genutzt. Kein Beleg auf eine Seite oder Aufgabe, die nicht tatsächlich eingesehen wurde.
4. Jede genutzte Quelle landet mit Lizenzangabe im Quellenverzeichnis von `recherche.md`. Steht keine Lizenz dabei, gilt: nur Orientierung, keine Übernahme.

**Primärquellen (kaufmännische Ausbildung)**

| Quelle | URL | Was suchen |
|--------|-----|------------|
| **IHK** | ihk.de | Prüfungsordnungen, Rahmenpläne, Musteraufgaben |
| **BIBB** | bibb.de | Ausbildungsordnungen, Forschungsberichte |
| **KMK** | kmk.org | Rahmenlehrpläne, Handreichungen |
| **Destatis** | destatis.de | Wirtschaftsdaten, Branchenzahlen |
| **BMWi** | bmwi.de | Wirtschaftspolitik, Förderprogramme |

**Fachliche Standardwerke (nur Systematik-Abgleich, keine Inhaltsquelle)**

Diese Werke sind urheberrechtlich geschützt und für die KI nicht einsehbar. Sie werden ausschließlich genutzt, um die eigene Begriffssystematik und Themenabfolge gegen ein Inhaltsverzeichnis zu prüfen. Keine Aufgaben, Beispiele oder Formulierungen daraus, auch nicht sinngemäß.

| Verlag | Reihe | Fokus |
|--------|-------|-------|
| Merkur Verlag | Speth/Hug: BWL der Unternehmung | Theorie & Übungen |
| Westermann | Winklers: Rechnungswesen | Buchführung & Kalkulation |
| Bildungsverlag EINS | Lernfelder-Bücher | Handlungsorientiert |

**Digitale Materialien (Deutschland), nach Nachnutzbarkeit**

Nur was in der Spalte „Lizenz“ eine CC-Lizenz trägt, darf zitiert oder übernommen werden. Alles andere ist Orientierung. Lizenz vor jeder Übernahme auf der Seite selbst prüfen, sie kann sich ändern.

| Quelle | URL | Besonders suchen nach | Lizenz |
|--------|-----|----------------------|--------|
| ZUM-Wiki / ZUM-Unterrichten | zum.de | Methodensammlungen, Aufgabenformate | CC BY-SA (je Seite prüfen) |
| Serlo | serlo.org | Erklärungen, interaktive Übungen | CC BY-SA 4.0 |
| OERinfo (Bildungsserver) | oerinfo.org | OER-Portal speziell für Berufsbildung | Portal, Lizenz je Material |
| Lehrer-Online | lehrer-online.de | Fertige Lernsituationen, Verlaufspläne | eigene Nutzungsbedingungen, nur Orientierung |
| Planet Schule | planet-schule.de | Einstiegsvideos, Fallbeispiele | eigene Nutzungsbedingungen, nur Orientierung, Videos verlinken statt einbetten |
| Wirtschaft und Schule | wirtschaftundschule.de | Branchenbeispiele, Unternehmensdaten | eigene Nutzungsbedingungen, nur Orientierung |

**Europäische Institutionen & Datenbanken**

| Quelle | URL | Was suchen |
|--------|-----|------------|
| **Cedefop** | cedefop.europa.eu | EU-Berufsbildungsforschung, VET-Bib Datenbank, Skill-Forecasts |
| **EPALE** | epale.ec.europa.eu | EU-Plattform für Erwachsenenbildung, Best Practices, Partnerfindung |
| **Eurostat** | ec.europa.eu/eurostat | Bildungsstatistiken, VET-Vergleiche EU-weit, Branchendaten |
| **EUR-Lex** | eur-lex.europa.eu | EU-Gesetzgebung zu Bildung, Berufsanerkennung, VET-Richtlinien |
| **Europass / EQF** | europass.europa.eu | Qualifikationsrahmen, Lernergebnis-Deskriptoren (8 Niveaus) |
| **ESCO** | esco.ec.europa.eu | EU-Taxonomie für Skills, Kompetenzen, Berufe — ideal für Lernziel-Formulierung |

**Europäische OER-Plattformen (nach Region)**

| Quelle | Land | URL | Besonderheit |
|--------|------|-----|--------------|
| **Europeana** | EU | europeana.eu | Kulturerbe, Primärquellen, Bilddatenbank (CC-lizenziert) |
| **Teaching with Europeana** | EU | teachwitheuropeana.eun.org | Fertige Learning Scenarios von EU-Lehrern |
| **Scientix** | EU | scientix.eu | STEM-Education, Projektdatenbank, EU-weite Lehrergemeinschaft |
| **European Schoolnet Academy** | EU | europeanschoolnetacademy.eu | Kostenlose MOOCs für Lehrkräfte (Didaktik, Digital) |
| **iMooX** | AT | imoox.at | Österreichische MOOC-Plattform, alle Inhalte OER (CC-Lizenz) |
| **SFUVET** | CH | sfuvet.swiss | Schweizer Bundesinstitut für Berufsbildung, Forschung + OER |
| **KlasCement** | BE | klascement.net | 69.000+ OER von belgischen Lehrern, Community-Bewertung |
| **Wikiwijs** | NL | wikiwijs.nl | Niederländische OER — suchen, erstellen, teilen |
| **Procomún** | ES | procomun.educalab.es | Spanisches Bildungsministerium, strukturierte OER-Sammlung |
| **TRIO** | IT | progettotrio.it | ~1.800 Kurse Toskana, Berufsbildung & Weiterbildung |

**Nordisch / Skandinavisch**

| Quelle | URL | Was suchen |
|--------|-----|------------|
| **Nordic VET Journal (NJVET)** | njvet.ep.liu.se | Peer-reviewed Forschung zu Berufsbildung in Skandinavien |
| **NVL (Nordic Network)** | nll.org | Erwachsenenbildung Norden, Digital Toolkit, Methodensammlungen |
| **Nordplus Adult** | nordplusonline.org | Nordische Kooperationsprojekte, Praxisbeispiele |
| **Norden.org** | norden.org | Nordische VET-Vergleichsstudien, Policy-Dokumente |

**EU-Qualitätsrahmen (für Lernziel-Formulierung & Curriculum-Design)**

| Framework | Nutzen für Unterricht |
|-----------|----------------------|
| **EQF** (8 Niveaus) | Lernziele nach EU-Standard formulieren (Wissen/Fertigkeiten/Verantwortung) |
| **EQAVET** | Qualitätssicherung in der Berufsbildung — Checklisten, Indikatoren |
| **Europass** | Kompetenzprofile, Zeugniserläuterungen — zeigt was SuS können sollen |
| **ESCO** | 13.890 Skills + 3.008 Berufe — konkrete Kompetenz-Beschreibungen für Lernziele |

**Best Practices & gelungene Beispiele gezielt suchen**

Nutze WebSearch für:
- `"{Thema}" Lernsituation Arbeitsblatt filetype:pdf` — fertige Materialien anderer Schulen
- `"{Thema}" best practice Unterricht Berufsschule` — didaktische Konzepte
- `"{Thema}" Handlungssituation Modellunternehmen` — praxisnahe Szenarien
- `"{Thema}" IHK Prüfung Beispielaufgabe` — Prüfungsrelevanz sicherstellen
- `"{Thema}" interaktiv digital Unterricht` — innovative Ansätze
- `"{Thema}" vocational education best practice Europe` — europäische Perspektive
- `site:cedefop.europa.eu "{Thema}"` — Cedefop-Forschung zum Thema
- `site:epale.ec.europa.eu "{Thema}"` — EU-Praxisbeispiele Erwachsenenbildung

#### 1c. Quellen bewerten (CRAAP-Kriterien)

Jede Quelle bewerten:
- **C**urrency — Wie aktuell? (Gesetze: max. 1 Jahr, Didaktik: max. 3 Jahre)
- **R**elevance — Passt zum Lernziel & Zielgruppe?
- **A**uthority — Cedefop/EU/IHK/BIBB/KMK > SFUVET/Eurostat > Verlag > OER-Plattform > Blog > Forum
- **A**ccuracy — Fachlich korrekt? Belegt?
- **P**urpose — Bildungszweck oder Werbung?

#### 1d. Recherche-Ergebnis dokumentieren

Speichere als `recherche.md` im Output-Ordner:

```markdown
## Recherche: {THEMA}
**Datum:** {DATUM} | **Lernfeld:** {LF} | **Lernsituation:** {LS}

### Kernerkenntnisse
1. [Wichtigste fachliche Erkenntnis]
2. [Praxisrelevanz / aktuelle Entwicklungen]
3. [Didaktische Empfehlung]

### Best Practices & gelungene Beispiele
| Nr. | Quelle | Was ist gelungen | Übernehmen für |
|-----|--------|------------------|----------------|
| 1 | [Schule/Verlag/Plattform] | [konkretes Element] | [Einstieg/Übung/...] |

### Quellenverzeichnis
| Nr. | Quelle | Typ | CRAAP | Eignung |
|-----|--------|-----|-------|---------|
| 1 | {Titel} ({URL}) | Fachtext | ★★★★☆ | Theorie-Input fürs Dossier |
| 2 | {Titel} ({URL}) | Statistik | ★★★★★ | Echtdaten fürs Arbeitsblatt |
| 3 | {Titel} ({URL}) | Praxisbeispiel | ★★★☆☆ | Handlungssituation |

### Material-Empfehlung (aus Recherche abgeleitet)
- **Handlungssituation:** {Vorschlag basierend auf Best-Practice-Fund}
- **Dossier-Inhalte:** {Welche Fachinhalte aus welchen Quellen}
- **Übungsaufgaben:** {Realistische Zahlen/Szenarien aus Recherche}
- **H5P:** {passender Content-Type + Inhaltsvorschlag}
```

> **WICHTIG:** Die Recherche-Ergebnisse fließen direkt in die Materialerstellung ein:
> - Echtdaten aus Destatis/Branchenberichten → realistische Aufgabenzahlen
> - Best-Practice-Beispiele → Didaktik-Entscheidungen
> - IHK-Prüfungsformate → Aufgabentypen orientieren sich daran
> - Gelungene Beispiele anderer Schulen → Inspiration für Handlungssituation

---

### Schritt 2: Didaktische Architektur (PFLICHT — vor jeder Produktion)

Die didaktische Architektur ist das **Herzstück** — sie entscheidet über Qualität, Kohärenz und Wirksamkeit des Materials. Speichere als `didaktik.md` im Output-Ordner.

#### 2a. Storytelling & roter Faden

Jede Lernsituation braucht eine **zusammenhängende Geschichte**:

```markdown
## Narrativer Rahmen
- **Protagonist:** [Azubi-Name] bei [Modellunternehmen]
- **Ausgangsproblem:** [Konkreter Auftrag/Konflikt/Herausforderung]
- **Spannungsbogen:** Problem → Recherche → Lösungsansätze → Entscheidung → Reflexion
- **Handlungsprodukt:** [Was erstellen die SuS am Ende? Brief, Kalkulation, Präsentation...]
```

Prüfkriterien:
- Ist die Geschichte **glaubwürdig** für die Zielgruppe?
- Zieht sich der rote Faden durch **alle** Materialien (a–k)?
- Hat jedes Material einen **klaren Bezug** zur Handlungssituation?
- Gibt es einen **Spannungsbogen** (nicht nur lineare Abarbeitung)?

#### 2b. Differenzierung

Drei Niveaustufen für heterogene Lerngruppen:

| Niveau | Symbol | Beschreibung | Umsetzung |
|--------|--------|-------------|-----------|
| **Basis** | ⭐ | Grundanforderungen, geführt | Lückentext, vorgegebene Struktur, Hilfestellungen |
| **Standard** | ⭐⭐ | Lehrplangemäß, selbständig | Offene Aufgaben, eigenständige Recherche |
| **Experte** | ⭐⭐⭐ | Transfer, Vertiefung, kritisch | Komplexe Szenarien, eigene Lösungswege, Bewertung |

Differenzierung einbauen durch:
- **Gestufte Hilfen** (Tipp-Boxen die optional aufklappbar sind)
- **Wahlaufgaben** (Pflicht + Wahl-Aufgaben, verschiedene Schwierigkeitsgrade)
- **Offene vs. geschlossene Formate** (Multiple Choice für Basis, Essay für Experte)
- **Sprachsensibilität** (einfache Sprache / Fachsprache, ggf. Glossar)

#### 2c. Lernziele nach Bloom (revidiert)

Jedes Material einem Bloom-Niveau zuordnen:

| Bloom-Stufe | Operatoren | Material-Typ |
|-------------|-----------|--------------|
| 1. Erinnern | nennen, aufzählen, beschreiben | Dossier, Lückentext |
| 2. Verstehen | erklären, zusammenfassen, einordnen | Info-Material, Quiz |
| 3. Anwenden | berechnen, durchführen, erstellen | Arbeitsblatt, Excel |
| 4. Analysieren | vergleichen, unterscheiden, untersuchen | Fallstudie, Angebotsvergleich |
| 5. Bewerten | beurteilen, begründen, empfehlen | Nutzwertanalyse, Stellungnahme |
| 6. Erschaffen | entwerfen, entwickeln, gestalten | Handlungsprodukt, Präsentation |

> **Ziel:** Material soll NICHT nur Stufe 1–2 bedienen. Mindestens 50% der Aufgaben auf Stufe 3+.

#### 2d. Methodische Entscheidungen

| Entscheidung | Optionen | Kriterien |
|-------------|----------|-----------|
| **Sozialform** | EA / PA / GA / Plenum | Komplexität, Differenzierung, Zeitbudget |
| **Medien** | Print / Digital / Hybrid | Raumausstattung, Zielgruppe, Interaktivität |
| **Aktivierung** | Problem-Based / Projekt / Szenario | Handlungsorientierung, Prüfungsrelevanz |
| **Sicherung** | Selbstcheck / Peer-Review / Plenum | Lernziel-Stufe, Zeitbudget |

#### 2e. Qualitäts-Gate: Sinnvoll vs. Unsinnig

Bevor Material produziert wird, **jedes geplante Element prüfen**:

| Prüfung | Frage | Bei NEIN → |
|---------|-------|-----------|
| **Relevanz** | Trägt das zur Erreichung eines Lernziels bei? | Streichen |
| **Redundanz** | Gibt es das schon in einem anderen Material? | Zusammenführen |
| **Angemessenheit** | Passt die Komplexität zur Zielgruppe? | Anpassen |
| **Prüfungsrelevanz** | Bereitet das auf IHK-Formate vor? | Umgestalten |
| **Aktivierung** | Machen die SuS etwas, oder konsumieren sie nur? | Interaktiver machen |
| **Multimedia-Mehrwert** | Bringt ein Bild/Audio/Video hier echten Mehrwert? | Nur Text |

> **Prinzip:** Lieber 5 exzellente Materialien als 10 mittelmäßige.

#### 2f. Multimedia-Planung

Für jede Phase festlegen, welche Medien **echten Mehrwert** bringen:

```markdown
## Multimedia-Plan
| Phase | Medium | Typ | Zweck | Tool |
|-------|--------|-----|-------|------|
| Einstieg | Foto | Pexels | Authentische Bürosituation | media-factory |
| Dossier | Infografik | SVG | Prozessvisualisierung Bezugskalkulation | media-factory |
| Übung | - | - | Kein Multimedia-Mehrwert, reine Rechenaufgaben | - |
| Ergebnis | Audio | Kokoro TTS | Narration der Musterlösung (Barrierefreiheit) | media-factory |
| Social | Karussell | 5 Slides | Instagram: "5 Schritte zur Bezugskalkulation" | media-factory |
```

---

### Schritt 3: Planung

```yaml
lernsituation:
  lernfeld: LF02
  ls_nummer: 05
  titel: "Angebote vergleichen"
  zeitrichtwert: 12 UStd
  modellunternehmen: "Jungkuhn GmbH"
  recherche: recherche.md
  didaktik: didaktik.md          # Verweis auf Didaktische Architektur

phasen:
  - name: "Einstieg"
    material: [05a_Mail]
    bloom: [1, 2]
    differenzierung: nein        # Einstieg ist für alle gleich
    multimedia: [foto_buero.jpg]
    quellen: [recherche.md#best-practices]
  - name: "Erarbeitung"
    material: [05b_Dossier, 05c_UEB]
    bloom: [2, 3, 4]
    differenzierung: ja          # Basis/Standard/Experte-Aufgaben
    multimedia: [infografik_bezugskalkulation.svg]
    quellen: [recherche.md#quellenverzeichnis]
  - name: "Sicherung"
    material: [05k_Checkliste]
    bloom: [5]
    differenzierung: ja
    multimedia: [audio_musterloesung.mp3]
  ...
```

### Schritt 4: HTML-Materialien erstellen

> **Recherche + Didaktik nutzen!** Echtdaten aus `recherche.md`, Storytelling + Differenzierung aus `didaktik.md`.

1. Ordner anlegen: `output/LF02_LS05/`
2. HTML-Dateien mit Eingabefeldern
3. Print-Styles mit Page Breaks
4. BS:WI Corporate Design
5. **Differenzierung einbauen** (⭐/⭐⭐/⭐⭐⭐ Markierungen, Tipp-Boxen)
6. **Storytelling durchhalten** (roter Faden in jedem Material)

### Schritt 5: Interaktive Komponenten erstellen

1. Fragen/Inhalte definieren — orientiert an IHK-Prüfungsformaten + Bloom-Stufen (aus Didaktik)
2. **Standard:** HTML5/CSS/JS oder React/Vite Komponenten erstellen
   - Quizze, Flashcards, Drag&Drop, Rechner, Simulationen
   - Deployment: 2-fach (Moodle + lernmodule)
   - **Differenzierung:** Schwierigkeitsauswahl einbauen wo sinnvoll
3. **Ausnahme H5P:** Nur bei Tracking-Bedarf (Gradebook) oder Interactive Video
   - `h5p-generator` Skill nutzen
   - Dateien in `interactive/h5p/` Ordner

### Schritt 6: Multimedia-Produktion (Media Factory)

Nutze den `media-factory` Skill für alle Medien gemäß Multimedia-Plan aus Schritt 2f:

| Medium | Tool / Methode | Output |
|--------|---------------|--------|
| **Infografiken** | SVG via media-factory | `media/infographics/*.svg` |
| **Fotos** | Pexels-Suche via media-factory | `media/images/*.jpg` |
| **AI-Bilder** | AI-Generierung via media-factory | `media/images/*.png` |
| **Audio-Narration** | Kokoro TTS via media-factory | `media/audio/*.mp3` |
| **Diagramme** | Mermaid via media-factory | `media/infographics/*.svg` |
| **Social-Assets** | Karussell-Slides, Teaser-Bilder | `media/social/*.png` |

> **Grundsatz:** Multimedia nur wo Mehrwert (Schritt 2e). Kein Bild um des Bildes willen.

### Schritt 7: Excel-Vorlagen

1. Python-Script für Vorlagen
2. Formeln und Formatierung — realistische Zahlen aus Recherche
3. In `excel/` Ordner

### Schritt 8: Index-Seite

1. `index.html` mit allen Links
2. Phasen-Struktur mit Bloom-Icons und Differenzierungs-Badges
3. Multimedia-Verweise (Infografiken, Audio)

### Schritt 9: Redaktion & Qualitätsprüfung

Bevor publiziert wird, durchläuft alles eine **Redaktionsprüfung**. Speichere als `redaktion.md`:

#### 9a. Inhaltliche Prüfung

| Kriterium | Prüfung | Status |
|-----------|---------|--------|
| **Fachliche Korrektheit** | Stimmen alle Zahlen, Formeln, Definitionen? | ☐ |
| **Storytelling-Kohärenz** | Zieht sich der rote Faden durch alle Materialien? | ☐ |
| **Differenzierung** | Sind alle 3 Niveaus angemessen bedient? | ☐ |
| **Bloom-Abdeckung** | Mind. 50% der Aufgaben auf Stufe 3+? | ☐ |
| **Prüfungsrelevanz** | Orientieren sich Aufgaben an IHK-Formaten? | ☐ |
| **Umlaute** | HTML-Entities in Moodle-Inhalten? | ☐ |
| **Herkunftsprobe** | Kommt eine Aufgabe, ein Beispiel oder eine Zahlenreihe bekannt vor (Lehrbuch, Prüfungssatz, Portal)? Wenn ja: neu entwerfen. Jedes Zitat hat Quelle und CC-Lizenz? | ☐ |

#### 9b. Technische Prüfung

| Kriterium | Prüfung | Status |
|-----------|---------|--------|
| **Print-Layout** | Seitenumbrüche korrekt? Druckvorschau OK? | ☐ |
| **Responsive** | Mobile-fähig (falls digital genutzt)? | ☐ |
| **Eingabefelder** | Alle Inputs funktionieren + haben Placeholder? | ☐ |
| **Links** | Alle Verweise in index.html funktionieren? | ☐ |
| **Multimedia** | Bilder laden, Audio spielt, SVGs rendern? | ☐ |

#### 9c. Barrierefreiheit

| Kriterium | Prüfung | Status |
|-----------|---------|--------|
| **Alt-Texte** | Alle Bilder mit beschreibendem Alt-Text? | ☐ |
| **Kontrast** | Text/Hintergrund-Kontrast ausreichend? | ☐ |
| **Audio-Alternative** | Narration hat Text-Transkript? | ☐ |
| **Strukturierung** | Korrekte Heading-Hierarchie (h1→h2→h3)? | ☐ |

### Schritt 10: Distribution & Publishing

Multi-Plattform-Veröffentlichung:

#### 10a. Moodle (Primär)

```
1. moodle_create_section (optional)
2. moodle_create_label (Phasen-Überschriften)
3. moodle_create_page (HTML-Inhalte)
4. moodle_upload_h5p + moodle_create_h5p_activity (falls H5P)
⚠️ Umlaute als HTML-Entities!
```

#### 10b. Lernmodule-Portal

```
SCP → /home/dirk/docker/lernmodule/html/[modul-name]/
  └── HTML/React-App als eigenständiges Modul
```

#### 10c. WordPress / Blog (optional)

```
media-factory → Titelbild erstellen
blog-article-workflow → Begleitenden Blog-Post publizieren
  └── Zusammenfassung der Lernsituation + Link zum Modul
```

#### 10d. Social Media (optional)

**Mastodon:**
```markdown
Neues Lernmodul: [Titel] 📚

[2-3 Sätze was SuS lernen]

→ [Link zum Modul auf lernmodule.dirk-schulenburg.net]

#Berufsbildung #OER #Unterricht #[Thema]
```

**Instagram:**
```
media-factory → Karussell-Post (5-8 Slides):
  Slide 1: Titel + Hook ("Wusstest du, dass...?")
  Slide 2-6: Key Facts als Infografik-Slides
  Slide 7: Call-to-Action ("Vollständiges Modul auf...")
  Slide 8: QR-Code zum Modul
```

#### 10e. Publish-Log

Dokumentiere in `redaktion.md` was wo veröffentlicht wurde:

```markdown
## Publish-Log
| Datum | Plattform | URL / ID | Status |
|-------|-----------|----------|--------|
| 2026-03-23 | Moodle Kurs 13 | Section 7 | ✅ |
| 2026-03-23 | lernmodule | /bezugskalkulation/ | ✅ |
| 2026-03-23 | Mastodon | [Post-URL] | ✅ |
| 2026-03-23 | Instagram | [Post-URL] | ✅ |
```

## Beispiel-Projekte

| Projekt | Pfad | Beschreibung |
|---------|------|--------------|
| LF02 LS05 | `output/LF02_LS05/` | Angebotsvergleich (vollständig) |

## Abhängigkeiten

| Skill/Tool | Verwendung | Priorität |
|------------|------------|-----------|
| `WebSearch` | Schritt 1: Quellenrecherche, Best Practices | PFLICHT |
| `media-factory` | Schritt 6: Infografiken, Fotos, Audio, Social-Assets | PFLICHT |
| `React + Vite` | Schritt 5: Interaktive Komponenten | Standard |
| `moodle-mcp` | Schritt 10a: Upload nach Moodle | Standard |
| `blog-article-workflow` | Schritt 10c: WordPress-Blog-Post | Bei Bedarf |
| `openpyxl` | Schritt 7: Excel-Vorlagen | Bei Bedarf |
| `h5p-generator` | Schritt 5: NUR bei Tracking oder Interactive Video | Ausnahme |

## Referenzen

- [[LF02-LS05-Angebotsvergleich]] - Beispiel-Dokumentation
- [[Moodle-H5P-API-Plugin]] - H5P-Upload-API
- [[h5p-generator]] - H5P-Generator Skill

---

*Skill Version: 3.0*
*Erstellt: 2026-02-02, aktualisiert: 2026-03-23*
*Basiert auf: LF02 LS05 Angebotsvergleich*
*v1.1: BS:WI Corporate Design (Arial, 4px)*
*v2.0: Recherche-Phase + europäische Quellen + HTML5-first*
*v3.0: Didaktische Architektur (Storytelling, Differenzierung, Bloom, Qualitäts-Gate) + Media Factory als Pflicht + Redaktion & Multi-Plattform-Distribution (Moodle, Lernmodule, Mastodon, Instagram)*
