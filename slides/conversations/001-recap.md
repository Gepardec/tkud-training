# Recap 001 — Technische Kommunikation und Architekturdokumentation

## Ziel

Ein eintägiges Training für Softwareentwickler:innen und Softwarearchitekt:innen zu technischer Kommunikation und Dokumentation, mit Schwerpunkt auf arc42 und Softwarearchitekturdokumentation. Das Gespräch und die Trainingsmaterialien sind auf Deutsch.

## Vereinbarte Ausrichtung

- Praxisnaher, eher knapper Stil mit Übungen und Moderationshinweisen im Trainingsplan.
- Ein durchgehender, leicht verständlicher Pflanzenbewässerungsfall dient als roter Faden.
- Hogarama ist die Inspiration für den Anwendungsfall. Das Trainingssystem und seine Architektur sind fiktiv und beschreiben nicht die reale Hogarama-Implementierung.
- Der Fall umfasst Sensor-Messwerte, einen Bewässerungsdienst, eine Pumpensteuerung sowie konfigurierbare Grenzwerte und Status/Warnungen.
- Fehlende Details dürfen die Gruppen als Annahmen ergänzen und sollen sie sichtbar kennzeichnen.

## Erstellte Dateien

- [`training-plan.md`](../training-plan.md): Tagesplan 09:00–17:00 Uhr, 90 Minuten Pausen und 6,5 Stunden Lernzeit. Enthält Lernziele, Zeitplan, detaillierten Ablauf, Übungen, Moderationshinweise, Material- und Vorbereitungsliste sowie Quellen.
- [`slides.md`](../slides.md): Slidev-Foliendeck mit Übungsanweisungen, Moderationsnotizen und Quellenfolie.
- [`package.json`](../package.json): Slidev-Skripte und Abhängigkeiten; Theme ist `@gepardec/slidev-theme-gepardec`.

## Inhaltliche Schwerpunkte

Einstieg über typische Antworten auf Fragen neuer Teammitglieder nach Stefan Zörner; Dokumentationsnutzen; Stakeholder und Qualitätsziele; arc42-Struktur; Sichten, Diagramme und ISO/IEC/IEEE 42010; ADRs; querschnittliche Konzepte; Toolchain, Reviews, Pflege und Transfer.

## Deck starten

Im Projektverzeichnis:

```bash
npm install
npm run dev
```

Die Abhängigkeiten wurden in dieser Unterhaltung nicht installiert und das Deck wurde nicht gerendert.

## Quellen

- [arc42-Übersicht](https://arc42.org/overview/)
- [arc42-Dokumentation](https://docs.arc42.org/)
- [Q42-Qualitätsmodell](https://quality.arc42.org/articles/arc42-quality-model)
- [ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74393.html)
- [Stefan Zörner, Leseprobe zu Kapitel 1.1.2](https://api.pageplace.de/preview/DT0400.9783446472464_A42831971/preview-9783446472464_A42831971.pdf)
- [Gepardec-Beitrag zu Hogarama](https://www.gepardec.com/blog/hogarama/)
