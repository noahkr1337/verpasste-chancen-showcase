# Verpasste Chancen – Report und Ausschreibungs-Radar

> **Schaufenster-Repository.** Hier zeige ich, was das Projekt kann, wie es aufgebaut ist und wie viel
> Arbeit darin steckt. Der Quellcode liegt in einem privaten Repository.
> **Für Bewerbungen zeige ich den Code gern auf Anfrage** (z. B. als Live-Durchgang oder Lesezugriff).

**Welche öffentlichen Aufträge hätten zu meinem Betrieb gepasst?** Das Projekt wertet offene
Vergabedaten der EU und Deutschlands aus und erstellt für ein Unternehmen einen Report: passende
Aufträge der letzten Monate, wer sie gewonnen und wer sie vergeben hat, welche Ausschreibungen gerade
offen sind und welche Verträge bald neu vergeben werden. Dazu kommt ein **Ausschreibungs-Radar**, der
einmal pro Woche nur die neuen passenden Ausschreibungen als E-Mail-fertige Übersicht liefert.

## Auf einen Blick

| | |
|---|---|
| **Art** | Datenanalyse-Werkzeug in Python mit HTML-Report, CSV-Export und wöchentlichem Radar |
| **Umfang** | rund 2.000 Zeilen Python (85 Funktionen), dazu Dokumentation und Vertriebsunterlagen |
| **Datenquellen** | TED (EU-Amtsblatt, über die TED-API) und Datenservice Öffentlicher Einkauf (nationale Monats- und Tagesexporte) |
| **Abhängigkeiten** | Keine, nur die Python-Standardbibliothek. Keine API-Schlüssel nötig |
| **Datenmenge** | rund 400 MB nationale Rohdaten für 24 Monate, verdichtet zwischengespeichert; weitere Läufe in Sekunden |
| **Beispiel** | Elektrotechnik in Schwaben, 24 Monate: 101 passende Vergaben, davon 53 nur aus den nationalen Daten |
| **Stand** | Dezember 2026, Prototyp mit Beispielprofilen (IT, Elektrotechnik, Fliesen & Boden) |

## Screenshots

Beispiel-Report für einen **fiktiven** Elektrobetrieb, erstellt mit echten, öffentlichen Vergabedaten.

**Übersicht:** Kennzahlen und die gerade offenen, passenden Ausschreibungen

![Report: Übersicht](screenshots/report-uebersicht.png)

**Bald wieder ausgeschrieben:** laufende Verträge, deren Grundlaufzeit bald endet

![Report: Neuvergaben](screenshots/report-neuvergaben.png)

**Markt und Wettbewerb:** wer gewinnt, wer vergibt, wie viele Angebote eingehen, Vergaben pro Monat

![Report: Markt und Wettbewerb](screenshots/report-markt.png)

## Das Problem

Kleine Betriebe verpassen öffentliche Aufträge, weil sie verstreut auf vielen Plattformen erscheinen.
Gerade im Handwerk liegt der Großteil unter der EU-Schwelle und taucht in EU-Suchen gar nicht auf.
Bezahlte Ausschreibungsdienste sind oft bundesweit und branchenübergreifend und damit unübersichtlich.

## Die Lösung

```
Firmenprofil (JSON): CPV-Codes, Stichworte, Ausschlüsse, Region (NUTS + PLZ), Zeitraum, Auftragsgröße
  → TED-API: EU-weite Vergaben und offene Ausschreibungen
  → Nationale Monatsexporte: Verfahren unter der EU-Schwelle (VOB/A, UVgO), eForms-Tagesdaten für Fristen
  → Bereinigen: Dubletten, Platzhalter-Werte, Firmennamen vereinheitlichen, Orte über PLZ zuordnen
  → Bewerten: Passung „hoch“ (Stichwort im Titel) oder „mittel“ (nur in der Beschreibung)
  → Report als eine HTML-Datei (+ CSV, + Interessentenliste) bzw. wöchentlicher Radar
```

## Architektur

```mermaid
flowchart LR
    P["Firmenprofil<br/>JSON"] --> F["Filter<br/>CPV · Stichworte · Region · Wert"]
    T["TED-API<br/>EU-weit"] --> F
    N["Nationale Exporte<br/>Monat + Tag"] --> C[("Cache<br/>verdichtet")] --> F
    F --> A["Analyse<br/>Passung, Gewinner,<br/>Vertragsende, Wettbewerb"]
    A --> H["HTML-Report<br/>mit Diagrammen"]
    A --> CSV["CSV-Export<br/>+ Interessenten"]
    A --> R["Radar<br/>nur Neues seit<br/>dem letzten Lauf"]
```

| Baustein | Aufgabe |
|---|---|
| **TED-Abfrage** | Suchabfragen gegen die TED-API mit Seitenblättern, Feldauswahl und Zwischenspeicher |
| **Nationale Daten** | Monatsexporte laden, entpacken und verdichtet zwischenspeichern; Fristen aus eForms-Tagesdaten nachladen |
| **Ortszuordnung** | Nationale Meldungen nennen oft nur das Bundesland: Eingrenzung über PLZ, Ortsnamen werden über andere Meldungen aufgelöst |
| **Gewinner** | Aus Datenfeldern und, wo nötig, aus dem Meldungstext gelesen; Firmennamen und Umlaute vereinheitlicht |
| **Vertragsende** | Aus Laufzeit und Vertragsdatum berechnet, nur für wiederkehrende Leistungen und Rahmenverträge |
| **Report** | Eine eigenständige HTML-Datei mit Kennzahlen, Tabellen und selbst gezeichneten Diagrammen, jeweils auch als Tabelle |
| **Radar** | Merkt sich, was schon gemeldet wurde, und liefert pro Woche nur Neues, als HTML für E-Mails und als Text |

## Ehrlich zu den Grenzen

Der Report legt seine Methodik offen, damit der Empfänger die Zahlen selbst einordnen kann:
lückenhafte nationale Abdeckung, fehlende Werte und Gewinner, Platzhalter-Beträge wie 1 €, grob
geschätztes Vertragsende und ein bewusst einfacher, nachvollziehbarer Stichwortabgleich.

## Mehr als Code

Zum Projekt gehören auch Vertriebsunterlagen: Positionierung gegenüber bestehenden
Ausschreibungsdiensten, ein Gesprächsleitfaden, Briefvorlagen und ein Pilotangebot, inklusive
der rechtlichen Grenzen für die Kontaktaufnahme (§ 7 UWG) und der Lizenzen der Datenquellen.

## Technik

| | |
|---|---|
| **Sprache** | Python 3.10+, nur Standardbibliothek (urllib, json, gzip, zipfile, csv, statistics) |
| **Daten** | REST-API (TED), große ZIP/CSV-Exporte, eForms, CPV- und NUTS-Klassifikationen |
| **Ausgabe** | HTML mit eigenen Balken- und Säulendiagrammen (ohne Bibliothek), CSV für Excel, E-Mail-taugliches HTML |
| **Datenquellen-Lizenzen** | TED: Weiterverwendung mit Quellenangabe; Datenservice Öffentlicher Einkauf: CC0. Der Report nennt beide automatisch |

---

Entwickelt von [@noahkr1337](https://github.com/noahkr1337): Idee, Konzept, Produktentscheidungen und
Praxistests – **mit** Claude (Anthropic) als KI-Pair-Programmer · Dezember 2026

© 2026 noahkr1337. Alle Rechte vorbehalten. Die Bilder und Texte in diesem Repository dürfen nicht
ohne Erlaubnis weiterverwendet werden.
