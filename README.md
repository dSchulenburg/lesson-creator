# Lesson Creator

Ein Claude Code Skill zur Erstellung kompletter Unterrichtsmaterialien für berufliche Lernsituationen: vom einzelnen Arbeitsblatt bis zum fertigen Moodle-Kurs mit interaktiven HTML5/React-Komponenten, Multimedia und Veröffentlichungsweg.

**Stand: Skill-Version 3.0 (März 2026).** Version 1.1 vom 20.03.2026 bleibt in der Git-Historie.

## Was ist das?

Der Lesson Creator ist ein **Skill für [Claude Code](https://docs.anthropic.com/en/docs/claude-code)** (Anthropics CLI-Tool). Er gibt Claude strukturierte Anweisungen, wie professionelle Unterrichtsmaterialien erstellt werden — von der Einstiegssituation bis zur Selbstkontrolle.

### Features

- **Recherche zuerst:** Quellen (IHK, BIBB, KMK, Fachverlage) werden vor jeder Materialerstellung gesichtet und dokumentiert
- **Didaktische Architektur:** Storytelling-Rahmen mit Modellunternehmen, Differenzierung auf mehreren Niveaus, Bloom-Stufen, Qualitäts-Gate vor der Produktion
- **HTML-Arbeitsblätter** mit echten Eingabefeldern (`<input>`, `<textarea>`), digital ausfüllbar und druckbar
- **Interaktive Komponenten** als HTML5/CSS/JS oder React + Vite (Rechner, Drag and Drop, Quizze, Simulationen); zu jedem interaktiven Teil eine druckbare Alternative
- **H5P nur mit konkretem Grund** (Moodle-Gradebook, Interactive Video, Branching Scenario)
- **Multimedia** über die Media Factory: SVG-Infografiken, Fotos, Audio-Narration, Social-Assets
- **Excel-Vorlagen** für Kalkulationen und Berechnungen
- **Redaktion und Qualitätsprüfung** als eigener Schritt mit Publish-Log
- **Distribution:** Moodle per MCP-Server, Lernmodul-Portal, WordPress, Mastodon und Instagram

## Installation

### Als Claude Code Skill

```bash
# In deinem Projektverzeichnis
mkdir -p ~/.claude/skills/lesson-creator
cp -r . ~/.claude/skills/lesson-creator/
```

Oder als Symlink:

```bash
ln -s /pfad/zu/lesson-creator ~/.claude/skills/lesson-creator
```

### Als Claude Desktop Project

1. Claude Desktop öffnen → Projects → "Create a project"
2. `SKILL.md` als Custom Instructions einfügen (ab Zeile 6, ohne YAML-Header)
3. Die HTML-Templates aus `templates/` als Knowledge hochladen

## Verwendung

### In Claude Code

Einfach im Chat beschreiben, was du brauchst:

```
Erstelle eine Lernsituation zum Thema "Angebotsvergleich" für Kaufleute im Groß- und Außenhandel, LF02, 12 Unterrichtsstunden.
```

Oder gezielt einzelne Materialien:

```
Erstelle ein Arbeitsblatt zur Bezugskalkulation mit Eingabefeldern für 3 Angebote.
```

### Material-Typen

| Suffix | Typ | Beschreibung |
|--------|-----|--------------|
| `a` | Einstieg | Problemsituation, E-Mail, Auftrag |
| `b`, `f` | Dossier | Infomaterial, Fachtexte |
| `c`, `j` | Übung | Aufgaben mit Eingabefeldern |
| `d` | Fallmaterial | Angebote, Belege, Dokumente |
| `e`, `g` | Arbeitsblatt | Strukturierte Aufgaben, Kalkulationen |
| `h` | Vorlage | Templates zum Ausfüllen |
| `i` | Bewertung | Kriterienkatalog |
| `k` | Checkliste | Selbsteinschätzung |

### Output-Struktur

```
output/LF02_LS05/
├── recherche.md                  # Schritt 1: Quellenrecherche
├── didaktik.md                   # Schritt 2: Didaktische Architektur
├── index.html                    # Übersichtsseite mit Links
├── 05a_Mail_Einkaufsleiter.html  # Einstiegssituation
├── 05b_Dossier_Kalkulation.html  # Infomaterial
├── 05c_UEB_Bezugskalkulation.html # Übungsaufgaben
├── 05d_Angebote.html             # Fallmaterial
├── 05e_Angebotsvergleich.html    # Arbeitsblatt
├── 05k_Checkliste.html           # Selbstcheck
├── interactive/                  # HTML5/JS-Komponenten, React-App, H5P nur bei Bedarf
├── media/                        # Infografiken, Bilder, Audio, Social-Assets
├── excel/                        # Rechenvorlagen
└── redaktion.md                  # Schritt 9: Qualitätsprüfung + Publish-Log
```

Die zehn Schritte des Workflows stehen ausformuliert in `SKILL.md`.

## Templates

### Arbeitsblatt (`templates/arbeitsblatt.html`)

HTML-Template mit:
- Eingabefeldern für Zahlen und Text
- Tabellen mit Input-Zellen
- Info-, Tipp- und Warnungs-Boxen
- Print-Styles mit Page Breaks

### Übersichtsseite (`templates/index.html`)

Navigationsseite mit:
- Header mit Metadaten (Lernfeld, Zeitrichtwert, Ausbildungsjahr)
- Phasen-Karten mit Material-Links
- Typ-Badges (farbcodiert)
- H5P-Hinweise für Moodle

## Design-Komponenten

### Eingabefeld-Typen

```html
<!-- Kurze Eingabe (Zahlen, Ergebnisse) -->
<input type="text" placeholder="0,00 EUR">

<!-- Lange Eingabe (Begründungen) -->
<textarea placeholder="Begründen Sie..."></textarea>

<!-- In Tabellenzelle -->
<td class="input-cell"><input type="text"></td>

<!-- Name im Header -->
<input type="text" class="name-input">
```

### Info-Boxen

```html
<div class="info-box"><strong>Info:</strong> Hintergrundwissen</div>
<div class="tip-box"><strong>Tipp:</strong> Hilfestellung</div>
<div class="warning-box"><strong>Achtung:</strong> Häufiger Fehler</div>
```

### Page Breaks für PDF

```html
<div class="page-section page-break-after">
    <!-- Seite 1 -->
</div>
<div class="page-section">
    <!-- Seite 2 (letzte, kein break) -->
</div>
```

## Optionale Integrationen

| Tool | Verwendung |
|------|------------|
| Media Factory (eigener Skill) | Infografiken, Fotos, Audio-Narration, Social-Assets |
| [H5P Generator](https://github.com/dSchulenburg) | Interaktive H5P-Inhalte, nur bei Tracking-Bedarf |
| Moodle MCP | Materialien direkt in Moodle-Kurse hochladen |
| openpyxl | Excel-Vorlagen programmatisch erstellen |

## Lizenz

MIT License — frei verwenden, anpassen und teilen.

## Autor

**Dirk Schulenburg**
BS:WI — Berufliche Schule für Wirtschaft und Internationales, Hamburg
