# Recap 002 — Trainingsfolien und Moderation

## Ziel und Arbeitsweise

Überarbeitung des Slidev-Decks, damit es zum Trainingsplan für „Technische Kommunikation und Dokumentation“ passt. Die Folien werden im Grilling-Modus nacheinander besprochen: Nach jeder bearbeiteten Folie frage ich, ob sie fertig ist oder noch geändert werden soll. Erst nach „fertig“ oder einer gleichwertigen Bestätigung geht es weiter. Änderungen werden auf Deutsch und direkt in den vorhandenen Dateien umgesetzt.

Ein wiederkehrender inhaltlicher Anspruch ist, Methoden und Mittel so zu vermitteln, dass sie auch für technische Dokumentation jenseits der Softwarearchitektur nützlich sind.

## Dateien

- [`slides.md`](../slides.md): Slidev-Präsentation und Moderationsnotizen.
- [`training-plan.md`](../training-plan.md): Tagesablauf, Lernziele, detaillierte Moderation, Materialien und Quellen.
- [`components/ExerciseTimer.vue`](../components/ExerciseTimer.vue): Startbarer, konfigurierbarer Folientimer.
- [`styles/index.css`](../styles/index.css): Gemeinsame Diagramm- und Layoutregeln.
- [`conversations/001-recap.md`](001-recap.md): Vorherige Zusammenfassung. Angaben darin können durch diesen Recap überholt sein; maßgeblich ist der aktuelle Stand der Dateien.

## Vereinbarte Rahmendaten

- Trainingstag: 10:00–17:00 Uhr, Trainer Christian Salmhofer, Tag 1 · 26.11.2026.
- Leitfrage: „Wie dokumentieren wir technische Zusammenhänge und Entscheidungen so, dass sie anderen bei ihrer Arbeit helfen?“ Sie steht allein auf der Leitfragenfolie.
- Mittagspause ab ca. 11:25 Uhr; die Tagesablauffolie erwähnt weitere Pausen mit einem kurzen humorvollen Zusatz.
- Einheitlicher roter Faden: ein fiktiver Fall zur automatischen Pflanzenbewässerung, inspiriert von Hogarama. Das Training beschreibt ausdrücklich nicht die reale Hogarama-Architektur.
- Unbekannte technische Details werden als Annahmen markiert. Das Trainingssystem und die Beispielwerte sind didaktische Fiktion.

## Aktueller Trainingsablauf

Der Plan umfasst 10:00–17:00 Uhr, 90 Minuten Pausen und 5,5 Stunden Lernzeit. Er ist mit den Folien und den entfernten Übungen abgeglichen.

- 10:00–10:20 Begrüßung, Erwartungen und Einstieg über Fragen neuer Teammitglieder.
- 10:20–10:50 Nutzen von Dokumentation und passende Antworten auf konkrete Fragen.
- 10:50–11:25 Stakeholder und Einfluss-Interesse-Matrix; Auswahl eines Qualitätsanliegens.
- 11:25–12:10 Mittagspause.
- 12:10–12:45 Qualitätsziele; ein Anliegen in ein überprüfbares Ziel überführen.
- 12:45–13:15 arc42 auswählen und passend zuschneiden.
- 13:15–13:30 Pause.
- 13:30–14:25 Sichten, Notationen, Systemkontext und gemeinsamer Abgleich mit Laufzeitsichten.
- 14:25–14:40 Pause.
- 14:40–15:20 Architekturentscheidungen und ADR.
- 15:20–15:55 Querschnittliche Konzepte anhand des Wiederholungsbeispiels mit ADR und Qualitätsziel verknüpfen; Transfergespräch statt Konzept-Schreibübung.
- 15:55–16:10 Pause.
- 16:10–16:40 Werkzeuge, CI/CD, Qualität, Zuständigkeit und Pflege gemeinsam besprechen; keine Mini-Review-Übung.
- 16:40–17:00 Zusammenfassung und persönlicher Transfer.

## Inhaltlicher Stand der Folien

- Einstieg über typische Fragen neuer Teammitglieder und Stefan Zörners vier typische Antworten.
- Pflanzenbewässerung als bewusst einfaches Systemmodell; Hilfetext und Screenshot als Dokumentationsbeispiel.
- Gute Dokumentation anhand von Nützlichkeit, Aktualität, Verständlichkeit und angemessenem Detailgrad.
- Stakeholder-Analysis-Matrix mit Einfluss und Interesse, Gruppenübung und möglicher Lösung. Die detaillierte Lösungstabelle liegt in den Moderationsnotizen.
- Qualitätsanliegen in ein überprüfbares Qualitätsziel umwandeln. Das Beispiel „Überbewässerung vermeiden“ setzt als Übungsannahme höchstens 100 ml pro Pflanze in 60 Minuten. Die Einordnung verknüpft Q42 `#safe` und ISO/IEC 25010:2023 Safety → Operational constraint.
- arc42-Übersicht, Zuordnungsübung, Lösung und pragmatische Empfehlung für Kapitel 1, 3, 4, 5 (mindestens Ebene 1), 8 und 9; Kapitel 2 ist wichtig. Die Auswahl ist eine Trainingsempfehlung, keine allgemeine arc42-Vorgabe.
- Sichten und Notationen anhand konkreter Fragen, ein Systemkontextdiagramm, zwei Laufzeitdiagramme und gemeinsamer Konsistenzabgleich. ISO/IEC/IEEE 42010:2022 wird als begrifflicher Rahmen erläutert.
- ADR-Übung mit 10 Minuten Schreiben und 10 Minuten Austausch zu zweit. Muster-ADR behandelt das Verhindern doppelter Pumpenbefehle mit einer stabilen Befehls-ID.
- Das ADR wird mit dem Qualitätsziel verknüpft: Eine Befehls-ID verhindert doppelte Ausführung desselben Befehls, begrenzt aber nicht die Wassermenge über verschiedene Befehle.
- Die Folie „Querschnittliche Konzepte“ führt Themen auf und zeigt Wiederholungen über Bewässerungsdienst und Pumpensteuerung. Die frühere Erklärfolie, Beispiel-Einzelfolie und Konzept-Schreibübung wurden auf Wunsch entfernt.
- Die Mini-Review-Übung wurde ebenfalls entfernt. Im Trainingsplan bleibt dafür eine gemeinsame Besprechung von Zuständigkeit, Quelle und Review-Auslöser.
- Abschluss mit erarbeiteten Ergebnissen, persönlichem Transfersatz und drei Gedanken zum Mitnehmen.

## Timer

Der Timer unterstützt Phasen, manuelle Zeitänderung in einem einzelnen Eingabefeld und Sekundenwerte: etwa `21:30` für Minuten und Sekunden oder `45` für nur Sekunden. Das Overlay erscheint groß und leicht transparent mittig im Bild, kann verschoben und weggeklickt werden und über die laufende Zeit wieder erscheinen. In den letzten zehn Sekunden blinkt es dezent rot. Beim Ablauf erscheint zentriert „Time's up!“ mit Shake-Effekt; nach fünf Sekunden oder nach Wegklicken schließt es sich und setzt den Timer zurück. Eine separate Anzeige „Zeit abgelaufen“ ist entfernt. Timer stehen je nach Folie unten mittig, mit kleinerer Schrift in Aufklappmenüs.

## Quellen

Die Quellenfolie ist in zwei Spalten geteilt und umfasst arc42, Q42, ISO/IEC 25010:2023, ISO/IEC/IEEE 42010:2022, die Scottish-Government-Quelle zur Einfluss-Interesse-Matrix, Stefan Zörner und Hogarama. Die Detailgrafik zu ISO 25010 wird extern eingebunden; sie wird nicht heruntergeladen. Die Quellenfolie enthält außerdem die Q42-Seite zu „Operational constraint“ und den Beitrag mit der ISO-25010-Detailgrafik. Zörners bibliografischer Eintrag nennt den Buchtitel, die dritte überarbeitete und erweiterte Auflage, Hanser 2022 sowie Kapitel 1.1.2.

## Zeitanker in den Moderationsnotizen

Jeder Moderationshinweis beginnt mit einem ungefähren `Zeitanker: ca. HH:MM Uhr.`. Auch relevante Ablaufnotizen für Übungen haben Zeitanker. Die Marken laufen vom Start um 10:00 Uhr bis zum Abschluss um 17:00 Uhr und folgen dem Trainingsplan, einschließlich der Mittagspause ab 11:25 Uhr.

## Prüfung und Fortsetzung

- `git diff --check` lief zuletzt für `slides/slides.md` und `slides/training-plan.md` ohne Beanstandungen.
- In diesem letzten Arbeitsschritt wurde kein Slidev-Build oder visueller Browsercheck ausgeführt.
- Die aktuelle Bearbeitung ist mit der Zeitplanung und Moderationsankern abgeschlossen. Bei späteren Änderungen Zeitplan, Übungsdauer, Ergebnisfolie und Anker gemeinsam abgleichen.
