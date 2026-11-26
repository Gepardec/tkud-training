# Trainingsplan: Technische Kommunikation und Dokumentation

**Schwerpunkt:** Softwarearchitektur dokumentieren mit arc42  
**Zielgruppe:** Softwareentwickler:innen und Softwarearchitekt:innen  
**Dauer:** ein Trainingstag, 10:00–17:00 Uhr\
**Arbeitsstil:** praxisnah, kurze Impulse, Gruppenübungen und gemeinsame Auswertung

> **Arbeitsannahmen für diesen Entwurf:** Die Teilnehmenden bringen gemischte Vorkenntnisse zu Architektur und arc42 mit. Sie arbeiten in Kleingruppen mit Papier/Whiteboard oder einem Diagrammwerkzeug. Der Zeitplan enthält 90 Minuten Pausen inklusive Mittagspause und damit 5,5 Stunden Lernzeit.

## Lernziele

Am Ende des Tages können die Teilnehmenden:

- den Zweck von Architekturdokumentation aus Stakeholder-Fragen ableiten;
- die arc42-Abschnitte passend zu Informationsbedürfnissen nutzen und bewusst zuschneiden;
- Qualitätsziele konkretisieren und mit Architekturentscheidungen verbinden;
- Kontext-, Baustein-, Laufzeit- und Deployment-Sichten auswählen und verständlich skizzieren;
- eine Architekturentscheidung als ADR festhalten;
- Zweck und Aufbau querschnittlicher Konzepte am Beispiel erläutern;
- Review, Pflege und Zuständigkeiten für Architekturdokumentation gemeinsam klären.

## Durchgehender Übungsfall

Die Übungen verwenden den leicht verständlichen Anwendungsfall **automatische Pflanzenbewässerung** (Hogarama als Inspiration). Das Trainingssystem ist ausdrücklich **fiktiv** und keine Beschreibung der tatsächlichen Hogarama-Architektur.

### Gemeinsames Systemmodell

Eine Pflanze wird von einem Feuchtigkeitssensor überwacht. Messwerte gelangen an einen Bewässerungsdienst. Dieser entscheidet anhand konfigurierbarer Regeln, ob gegossen werden soll, und sendet einen Befehl an eine Pumpensteuerung. Eine Nutzerin kann Grenzwerte konfigurieren und Status sowie Warnungen sehen.

Für Übungen dürfen Gruppen fehlende Details ergänzen. Sie schreiben Annahmen sichtbar dazu, statt sie als feststehende Fakten auszugeben. Technologien bleiben zunächst offen; bei ADR-Übungen werden Alternativen und Konsequenzen erarbeitet.

### Fallannahmen für die Moderation

- **Akteure:** Pflanzenverantwortliche Person, Sensor, Pumpensteuerung.
- **Kernablauf:** Messung → Bewertung → Bewässerungsbefehl → Rückmeldung/Status.
- **Mögliche externe Systeme:** Benachrichtigungsdienst; Identitätsdienst nur, falls eine Übung Authentifizierung berührt.
- **Mögliche Qualitätsbedürfnisse:** keine Überbewässerung, nachvollziehbarer Status, angemessene Reaktion auf Ausfälle, einfache Erweiterbarkeit.
- **Bewusst offen:** konkrete Protokolle, Datenbank, Hosting, Redundanz und Grenzwerte.

## Tagesablauf im Überblick

| Zeit | Thema | Methode / Ergebnis |
|---|---|---|
| 10:00–10:20 | Begrüßung, Erwartungen, Einstieg über neue Teammitglieder | Fragen sammeln; Lernziele und Arbeitsfall klären |
| 10:20–10:50 | Warum Architekturdokumentation? | Kurzimpuls, Reflexion, Dokumentationsziele für den Fall |
| 10:50–11:25 | Stakeholder und Informationsbedürfnisse | Einfluss-Interesse-Matrix und Auswahl eines Qualitätsanliegens |
| 11:25–12:10 | Mittagspause | |
| 12:10–12:45 | Qualitätsziele | Ein Stakeholder-Anliegen als überprüfbares Qualitätsziel formulieren |
| 12:45–13:15 | arc42-Struktur und angemessener Umfang | arc42-Zuordnung; individuelles Dokumentationsgerüst |
| 13:15–13:30 | Pause | |
| 13:30–14:25 | Sichten, Notationen und Konsistenz | Kontextsicht skizzieren, Laufzeitbeispiel besprechen und Sichten abgleichen |
| 14:25–14:40 | Pause | |
| 14:40–15:20 | Architekturentscheidungen und ADRs | ADR zu einer offenen Fallfrage |
| 15:20–15:55 | Querschnittliche Konzepte | Wiederholungsbeispiel mit ADR und Qualitätsziel verknüpfen |
| 15:55–16:10 | Pause | |
| 16:10–16:40 | Werkzeuge, Qualität, Reviews und Pflege | Zuständigkeiten und Review-Auslöser besprechen |
| 16:40–17:00 | Zusammenfassung und Transfer | Erkenntnisse und nächster Schritt |

## Ablauf im Detail

### 10:00–10:20 — Begrüßung und Einstieg

**Ziele**

- Gruppe und Erwartungen sichtbar machen.
- Dokumentation als Antwort auf konkrete Fragen einführen.
- Die fiktive Pflanzenbewässerung als gemeinsamen Fall erklären.

**Ablauf**

1. Begrüßung und Tagesziele (3 Min.).
2. Einstieg: Welche Architekturfragen stellt ein neues Teammitglied? Erst allein überlegen, dann im Tandem besprechen (5 Min.).
3. Impuls mit Stefan Zörners vier typischen Antworten neuer Teammitglieder: „Steht alles im Wiki“, „Wir gehen agil vor“, „Das war schon so, als ich neu war“ und „Das ist historisch gewachsen“ (3 Min.).
4. Kurz im Plenum klären, welche Fragen offenbleiben und welche davon den Teilnehmenden im Projektalltag begegnen (5 Min.).
5. Hogarama-inspirierten Übungsfall, Systemmodell und Arbeitsmodus vorstellen (4 Min.).

**Moderationshinweise**

- Die vier Antworten als Gesprächsanstoß einsetzen, nicht als Vorwurf an Teams.
- Auf echte Fragen der Teilnehmenden achten und diese im Tagesverlauf wieder aufgreifen.
- Klar sagen: Der Fall ist eine Lernfiktion; es wird keine reale Hogarama-Systemarchitektur behauptet.

**Ergebnis**

Eine sichtbare Liste mit Architekturfragen und Erwartungen.

### 10:20–10:50 — Motivation und Nutzen

**Kerninhalte**

- Dokumentation kann Architekturarbeit unterstützen, Entscheidungen nachvollziehbar machen und Umsetzung/Weiterentwicklung leiten.
- Dokumentation ist ein Kommunikationsmittel; Umfang und Detailgrad richten sich nach Fragen und Risiken.
- Agilität und Dokumentation schließen einander nicht aus. Veraltete oder unnötig umfangreiche Dokumentation verfehlt ihren Zweck.

**Übung: Gute Antwort statt Folklore (12 Min.)**

Kleingruppen wählen eine Einstiegsfrage, zum Beispiel „Wie finde ich heraus, wann gegossen wird?“ oder „Warum wird eine Messung verworfen?“. Sie formulieren:

1. Wer stellt die Frage?
2. Welche Entscheidung oder Arbeit soll die Antwort ermöglichen?
3. Welche Information wäre die kleinste hilfreiche Dokumentation?

**Auswertung (5 Min.)**

Gruppen vergleichen: Welche Antwort muss im Gespräch gegeben werden, welche lässt sich sinnvoll festhalten? Wo reicht Code nicht als alleinige Erklärung?

**Moderationshinweis**

Die Diskussion nicht auf „Dokumentation versus Code“ verengen. Herausarbeiten, dass Architekturinformationen unterschiedliche Formen haben können und gepflegt werden müssen.

### 10:50–11:25 — Stakeholder und Informationsbedürfnisse

**Kerninhalte**

- Stakeholder haben unterschiedliche Anliegen: Betrieb, Entwicklung, Produktverantwortung, Sicherheit, Nutzer:innen.
- Die Einfluss-Interesse-Matrix hilft einzuschätzen, wie stark Stakeholder an einem Vorhaben interessiert sind und welche Entscheidungen sie beeinflussen können.

**Übung 1: Stakeholder-Matrix (8 Min.)**

Die Gruppen sammeln Stakeholder für das Bewässerungssystem. Sie halten je Rolle fest, was ihr wichtig ist und welche Entscheidungen sie beeinflussen kann. Dann ordnen sie die Rollen nach Stärke des Interesses und des Einflusses in die Vier-Felder-Matrix ein und begründen ihre Einschätzung in Stichworten.

**Auswertung (5 Min.)**

Die Gruppen vergleichen ihre Einordnungen und wählen je ein Qualitätsanliegen aus, das sie nach der Mittagspause ausarbeiten.

**Ergebnis**

Stakeholder-Matrix und ein ausgewähltes Qualitätsanliegen pro Gruppe.

### 12:10–12:45 — Qualitätsziele

**Kerninhalte**

- arc42 beginnt mit Zielen und Anforderungen; Qualitätsziele sollen priorisiert und möglichst überprüfbar formuliert sein.
- Q42 kann als Orientierung für Qualitätsmerkmale und Beispiele dienen. ISO/IEC 25010 ist ein Qualitätsmodell-Standard; Q42 ist keine ISO-Norm.

**Einstieg in Qualitätsziele und Modelle (10 Min.)**

**Übung 2: Qualitätsziel formulieren (20 Min.)**

Jede Gruppe nimmt das vor der Mittagspause ausgewählte Qualitätsanliegen und formuliert daraus ein überprüfbares Qualitätsziel in einem Satz. Sie beschreibt, was das System leisten soll und woran erkennbar ist, dass das Ziel erreicht ist. Ergänzte Messwerte kennzeichnet die Gruppe als Annahmen.

**Auswertung (5 Min.)**

Die Gruppen lesen ihre Qualitätsziele vor und prüfen gemeinsam, ob klar ist, was erreicht werden soll und woran sie es erkennen.

**Ergebnis**

Ein überprüfbares Qualitätsziel pro Gruppe.

### 12:45–13:15 — arc42: Struktur und angemessener Umfang

**Kerninhalte**

arc42 stellt zwölf anpassbare Abschnitte bereit:

1. Einführung und Ziele
2. Randbedingungen
3. Kontextabgrenzung
4. Lösungsstrategie
5. Bausteinsicht
6. Laufzeitsicht
7. Verteilungssicht
8. Querschnittliche Konzepte
9. Architekturentscheidungen
10. Qualitätsanforderungen
11. Risiken und technische Schulden
12. Glossar

**Einstieg: arc42 und passender Umfang (5 Min.)**

Die zwölf Abschnitte als anpassbares Gerüst vorstellen und mit den Fragen „Was sollten wir festhalten?“ und „Wie kommunizieren wir es verständlich?“ verknüpfen.

**Übung: Was gehört wohin? (15 Min.)**

Die Gruppen ordnen die fünf Beispiele auf der Übungsfolie den arc42-Abschnitten zu und markieren mögliche Querverweise. Bei unterschiedlichen Zuordnungen begründen sie, wo sie die Information pflegen würden.

**Lösung besprechen (3 Min.)**

An den Beispielen Ablageort und Querverweise begründen.

**Übung: Schlankes Inhaltsverzeichnis (5 Min.)**

Der Betrieb fragt: „Was passiert, wenn keine aktuellen Messwerte verfügbar sind?“ Die Gruppen priorisieren drei arc42-Abschnitte und notieren je Abschnitt, welche Information sie dort festhalten würden und wie sie dem Betrieb hilft. Sie nennen einen Abschnitt, den sie vorerst offenlassen.

**Pragmatischen Kern vorstellen (2 Min.)**

Die sechs empfohlenen Abschnitte benennen und daran erinnern, dass weitere Prioritäten von Fragen und Risiken abhängen.

**Moderationshinweise**

- Nicht alle zwölf Abschnitte müssen gleich ausführlich sein.
- Eine Information hat einen führenden Ablageort; andere Abschnitte können darauf verweisen.
- Die Bezeichnungen sind Orientierung, keine Pflicht zur Textproduktion ohne konkreten Nutzen.

**Ergebnis**

Ein zugeschnittenes arc42-Inhaltsverzeichnis mit einer priorisierten Ausarbeitungsreihenfolge.

### 13:30–14:25 — Sichten und Notationen

**Kerninhalte**

- Sichten beantworten unterschiedliche Fragen und adressieren Stakeholder-Anliegen.
- ISO/IEC/IEEE 42010 bietet Begriffe und Anforderungen für Architekturbeschreibungen, Viewpoints und Model-Kinds; sie schreibt keine bestimmte Diagrammnotation oder Vorgehensweise vor.
- C4, UML und BPMN sind mögliche Notationen für unterschiedliche Zwecke. Verständlichkeit und konsistente Bedeutung sind wichtiger als möglichst viele Symbole.
- Level of Detail richtet sich nach Kommunikationsziel und Änderungsrisiko.

**Übung 1: Kontext (10 Min.)**

Gruppen skizzieren Systemgrenze, Nutzer:in, Sensor, Pumpensteuerung und mögliche externe Dienste. Sie benennen Beziehungen mit Protokollen nur dann, wenn sie diese als Annahme markieren.

**Beispiel: Laufzeitsicht**

Die Moderation zeigt zwei Ablaufdiagramme zur Laufzeitsicht: „Messwert führt zur Bewässerung“ und „Drei Messintervalle ohne Messwert“.

**Gemeinsamer Abgleich im Plenum (10 Min.)**

Die Teilnehmenden beantworten gemeinsam die Frage „Passen Kontext- und Laufzeitsicht zusammen?“. Sie vergleichen die Systemgrenze, die Beteiligten und den Informationsaustausch in den gezeigten Diagrammen.

**Moderationshinweise**

- Auf Pfeilrichtung, Systemgrenze und Benennung achten.
- Diagramme nicht nach Schönheit bewerten, sondern danach, ob sie eine konkrete Frage beantworten.
- Für UML/C4/BPMN nur so viel Notation erklären, wie die Übung benötigt.

**Ergebnis**

Kontextskizzen aus der Gruppenarbeit und ein gemeinsamer Abgleich der Kontext- und Laufzeitsicht.

### 14:40–15:20 — Architekturentscheidungen dokumentieren

**Kerninhalte**

- ADRs halten wichtige Entscheidungen samt Kontext, Alternativen und Folgen fest.
- Eine Entscheidung sollte auf relevante Qualitätsziele und Risiken verweisen.
- Ein ADR dokumentiert den damaligen Entscheidungsstand; es ist bei neuen Erkenntnissen erneut zu prüfen.

**Übung: ADR schreiben (10 Min.)**

Jede Person wählt eine offene Frage, zum Beispiel:

- Soll die Bewässerungsentscheidung bei Netzausfall lokal oder zentral getroffen werden?
- Wie werden Befehle gegen doppelte Ausführung geschützt?
- Wie wird eine neue Sensorart integriert?

Jede Person schreibt einen kurzen ADR-Entwurf mit Titel, Status, Kontext, Entscheidung, betrachteten Alternativen, Konsequenzen sowie Bezügen zu Qualitätszielen und Risiken.

**Austausch zu zweit (10 Min.)**

Die Teilnehmenden lesen zu zweit ihre ADRs und prüfen, ob sie die jeweilige Entscheidung nachvollziehen können und welche Konsequenzen noch fehlen.

**Moderationshinweis**

Technische Debatten nicht lösen müssen. Lernziel ist die nachvollziehbare Begründung und die Verbindung zu Anforderungen, nicht die eine „richtige“ Architektur.

**Ergebnis**

Ein kurzer, überprüfbarer ADR-Entwurf.

### 15:20–15:55 — Querschnittliche Konzepte

**Kerninhalte**

- Querschnittliche Konzepte gelten über mehrere Bausteine hinweg, zum Beispiel Logging, Fehlerbehandlung, Sicherheit, Teststrategie oder Technologieauswahl.
- Gute Konzepte zeigen Regeln und deren Anwendung: Struktur, Ablauf, Beispiele und Grenzen.
- Ein Konzept soll Wiederverwendung unterstützen und trotzdem konkrete Architekturbezüge nennen.

**Gemeinsame Beispielbesprechung (15 Min.)**

An der Wiederholungsregel nachvollziehen, wie ein querschnittliches Konzept dieselbe Regel in mehreren Bausteinen beschreibt. Das Beispiel mit dem zuvor erstellten ADR und dem Qualitätsziel „Überbewässerung vermeiden“ verbinden.

**Transfer ins Plenum (20 Min.)**

Diskutiert, welche weiteren Regeln im Bewässerungsfall mehrere Bausteine betreffen könnten, etwa Fehlerbehandlung, Logging oder Sicherheit. Klärt, woran ein Konzept erkennbar wäre, das ein Team tatsächlich anwenden kann.

### 16:10–16:40 — Toolchain, Qualität, Reviews und Pflege

**Kerninhalte**

- Markdown und versionierte Diagrammquellen unterstützen gemeinsame Änderungen und Review im Code-Workflow.
- Confluence kann Zusammenarbeit erleichtern; klare Zuständigkeit, Verlinkung und Änderungsprozess bleiben trotzdem nötig.
- PlantUML und Draw.io sind mögliche Diagrammwerkzeuge; OpenAPI kann Schnittstellenbeschreibungen aus strukturierten Quellen liefern.
- CI/CD kann Links, Format, Diagrammquellen oder generierte Artefakte prüfen. Automatisierung ersetzt keine fachliche Review.
- Es gibt eine Quelle pro Information und eine benannte Pflegeverantwortung. Code ist für viele Architekturgründe nicht automatisch die einzige Quelle der Wahrheit.

**Gemeinsame Besprechung**

Diskutiert, wie die Kriterien Angemessenheit, Aktualität, Verständlichkeit, Konsistenz und Auffindbarkeit im Arbeitsalltag berücksichtigt werden. Klärt dabei, wer Änderungen einpflegt, wann ein Review fällig ist, was die Pipeline prüfen kann und wo die maßgebliche Version liegt.

**Moderationshinweise**

- Tooldiskussionen nicht als Produktauswahl-Wettbewerb führen.
- Für den fiktiven Fall reicht eine einfache Toolchain-Skizze.
- Pflege als Teil der Änderung besprechen: Architekturänderung und Dokumentationsänderung gehören in denselben Arbeitsfluss.

### 16:40–17:00 — Zusammenfassung und Transfer

**Ablauf**

1. Jede Gruppe nennt ein Artefakt, das besonders hilfreich war (5 Min.).
2. Einzelreflexion: „Welche konkrete Frage werde ich in meinem Projekt als Nächstes besser dokumentieren?“ (5 Min.).
3. Runde mit persönlichem nächsten Schritt und offenem Punkt (8 Min.).
4. Abschluss und Feedback (2 Min.).

**Ergebnis**

Jede Person geht mit einem umsetzbaren nächsten Schritt und einer kleinen Auswahl geeigneter arc42-Abschnitte zurück.

## Benötigte Materialien

- Präsentation `slides.md` und Anzeige/Beamer.
- Whiteboard oder Flipchart, Haftnotizen und Stifte; alternativ ein gemeinsames digitales Board.
- Ausgedruckte oder digitale Arbeitsblätter: Stakeholder-Matrix, Qualitätsziel und ADR-Vorlage.
- Optional: Laptops und ein Diagrammwerkzeug. Keine spezielle Laufzeitumgebung oder echte Hogarama-Installation ist erforderlich.

## Vorbereitungscheck für Trainer:innen

- Zeitplan und Pausen mit Veranstalter abstimmen.
- Gruppengröße prüfen und Teams von drei bis fünf Personen planen.
- Whiteboard-Flächen/Arbeitsblätter vorbereiten.
- Fiktive Fallannahmen sichtbar bereithalten; ergänzte Annahmen markieren lassen.
- Ein Beispiel für ein knappes Qualitätsziel und ein ADR als Moderationshilfe vorbereiten.
- Falls Live-Tooling geplant ist, Diagrammwerkzeug und Projektion vorher prüfen; Tooling ist für die Lernziele nicht zwingend.

## Quellen und fachliche Einordnung

- Stefan Zörner: *Softwarearchitekturen dokumentieren und kommunizieren*, 3., überarbeitete und erweiterte Auflage, Hanser 2022, Kapitel 1.1.2, Leseprobe: <https://api.pageplace.de/preview/DT0400.9783446472464_A42831971/preview-9783446472464_A42831971.pdf>
- arc42-Übersicht mit den zwölf Abschnitten: <https://arc42.org/overview/>
- arc42 Dokumentation: <https://docs.arc42.org/>
- Q42 Qualitätsmodell: <https://quality.arc42.org/articles/arc42-quality-model>
- Q42 Operational constraint: <https://quality.arc42.org/qualities/operational-constraint>
- Q42 ISO 25010:2023 mit Detailgrafik: <https://quality.arc42.org/articles/iso-25010-update-2023>
- ISO/IEC 25010:2023: <https://www.iso.org/standard/78176.html>
- Scottish Government, Influence and Interest Matrix: <https://www.gov.scot/publications/project-initiation-business-cases-handbook/pages/6/>
- ISO/IEC/IEEE 42010:2022: <https://www.iso.org/standard/74393.html>
- Gepardec-Beitrag zu Hogarama als Inspiration für den Pflanzenbewässerungsfall: <https://www.gepardec.com/blog/hogarama/>

**Einordnung:** Hogarama liefert hier den verständlichen Anwendungskontext. Das im Training dokumentierte System ist eine didaktische Fiktion; Architekturdetails und Technologiewahl werden für Übungen neu festgelegt.
