---
theme: '@gepardec/slidev-theme-gepardec'
title: Technische Kommunikation und Dokumentation
info: Ein Praxistag zu arc42 und Softwarearchitektur-Dokumentation
class: text-left
transition: slide-left
mdc: true
---

<h1 style="font-size: 2.8rem">Technische Kommunikation und Dokumentation</h1>


Christian Salmhofer

Tag 1 · 26.11.2026

<!--
Zeitanker: ca. 10:00 Uhr.
Moderation: Begrüßen, kurz den Rahmen setzen. Training von 10:00 bis 17:00 Uhr mit gemischten Vorkenntnissen und Kleingruppenarbeit.
-->

---

# Heute arbeiten wir an einer Frage

<p>&nbsp;</p>

> Wie dokumentieren wir technische Zusammenhänge und Entscheidungen so, dass sie anderen bei ihrer Arbeit helfen?

<!--
Zeitanker: ca. 10:02 Uhr.
Moderation: Die Frage den ganzen Tag sichtbar halten. Keine Definitionen vorwegnehmen; erst Erwartungen einsammeln.
-->

---

# Unser Tagesziel

Am Ende kannst du …

- Informationsbedürfnisse in Dokumentation übersetzen
- Qualitätsziele überprüfbar formulieren und mit technischen Entscheidungen verknüpfen
- arc42 passend zuschneiden
- sinnvolle Sichten und Diagramme wählen
- Entscheidungen nachvollziehbar festhalten und querschnittliche Konzepte einordnen
- Dokumentationspflege und Review im Team verankern

---

# Tagesablauf

**10:00–17:00 Uhr**

- **Vormittag** · Stakeholder-Fragen sammeln und ein Qualitätsanliegen wählen
- **Früher Nachmittag** · Qualitätsszenario formulieren, arc42 zuschneiden, Sichten skizzieren
- **Später Nachmittag** · ADR schreiben, Konzepte am Beispiel besprechen, Werkzeuge und Dokumentationspflege klären

**Mittagspause ca. um 11.25 Uhr**

Weitere Pausen gibt’s auch. (auch ohne Änderungsantrag 😉)

---

# Einstieg: Montagmorgen

Denk an ein technisches System aus deinem Arbeitsalltag.

**Welche drei Fragen würde ein neues Teammitglied stellen, um dort selbstständig mitarbeiten zu können?**

- 2 Minuten allein
- 3 Minuten zu zweit

Denkt auch darüber nach, warum diese Frage für ein neues Teammitglied wichtig ist.

<ExerciseTimer
  style="justify-content: center; margin-top: 2rem"
  :phases="[
    { label: 'Allein', minutes: 2 },
    { label: 'Zu zweit', minutes: 3 },
  ]"
  show-overlay
/>

<!--
Zeitanker: ca. 10:03 Uhr.
Übung, 5 Minuten. Fragen auf Karten sammeln. Typische Beispiele: Was macht das System? Wo ändere ich etwas? Wie hängen die Teile zusammen? Warum wurde es so entschieden?
-->

---

# Vier vertraute Antworten

- „Steht alles im Wiki!“
- „Wir gehen agil vor.“
- „Das war schon so, als ich neu war.“
- „Das ist historisch gewachsen.“

**Welche eurer Fragen bleibt nach diesen Antworten offen? Was hätte euch stattdessen beim Einstieg geholfen?**

<!--
Zeitanker: ca. 10:08 Uhr.
Moderation: Stefan Zörners vier exemplarische Antworten aus Kapitel 1.1.2 sinngemäß/kurz wiedergeben. Nicht als Schuldzuweisung, sondern als Einstieg in fehlende oder unauffindbare Architekturinformationen.

Reservebeispiel: Bei der Frage „Wo ändere ich eine Schnittstelle?“ hilft ein Link zur Schnittstellenübersicht mit einem kurzen Hinweis darauf, welcher Baustein dafür zuständig ist.
-->

---
layout: two-cols-header
---

# Wer gießt die Büropflanze am Wochenende?

::left::

Ein Sensor misst, wie feucht die Erde ist. Wird sie zu trocken, startet der Bewässerungsdienst die Pumpe.

Am Montag kann die zuständige Person nachsehen, ob gegossen wurde und ob es Warnungen gab. Ab wann gegossen wird, kann sie selbst einstellen.

*Fiktiver Übungsfall, inspiriert von Hogarama*

::right::

<img src="./assets/bueropflanze-bewaesserung.png" alt="Büropflanze mit Feuchtigkeitssensor in der Erde und einem Bewässerungsschlauch am Topfrand" style="display: block; width: 85%; height: auto; margin-inline: auto" />

<!--
Zeitanker: ca. 10:16 Uhr.
Wichtig: Hogarama inspiriert den Anwendungsfall. Unser Trainingssystem ist fiktiv und beschreibt nicht die reale Hogarama-Architektur.
-->

---

# Unser bewusst einfaches Systemmodell

```mermaid
flowchart LR
  Gärtnerin["Pflanzenverantwortliche Person"] -->|Grenzwerte einstellen| Dienst["Bewässerungsdienst"]
  Sensor["Feuchtigkeitssensor"] -->|Messwert| Dienst
  Dienst -->|Bewässerungsbefehl| Pumpe["Pumpensteuerung"]
  Pumpe -->|Befehl ausgeführt?| Dienst
  Dienst -->|Status und Warnungen anzeigen| Gärtnerin
```

**Technologien und interne Bausteine legen wir für Übungen fest.**

---

# Arbeitsregel für Annahmen

Wenn uns ein Detail fehlt:

1. eine plausible Annahme treffen
2. sie sichtbar markieren
3. prüfen, welche Entscheidung davon abhängt

> **<u>Beispiel</u>**
>
> **Annahme:** Der Sensor sendet einmal pro Minute einen Messwert.
>
> **Warum das wichtig ist:** Das Messintervall hilft uns festzulegen, ab wann das System fehlende Messwerte melden soll.

<!--
Zeitanker: ca. 10:17 Uhr.
Moderation: Entlastet die Gruppe vom Drang, reale Implementierungsdetails zu kennen. Details bleiben absichtlich offen, bis eine Übung sie benötigt.
-->

---

# Warum dokumentieren?

- **Eine Lösung gemeinsam entwerfen** · Was soll passieren, wenn der Sensor keine Werte mehr liefert?
- **Eine Entscheidung nachvollziehen und prüfen** · Warum setzt das System bei fehlenden Messwerten die automatische Bewässerung aus?
- **Die Weiterentwicklung erleichtern** · Wo binden wir eine neue Sensorart an?

Sie ist Kommunikationsmittel und Arbeitsgrundlage.

<!--
Zeitanker: ca. 10:20 Uhr.
Moderation: Drei Ziele nach Zörner knapp erläutern. Das Aussetzen der automatischen Bewässerung ist eine mögliche Entscheidung für den Übungsfall. Fragen, wo diese Zwecke im eigenen Alltag sichtbar werden.
-->

---

# Von der Frage zur passenden Doku

Wählt eine Frage aus der Einstiegsrunde. Haltet eure Antworten auf einer Karte fest.

1. Wer stellt sie?
2. Welche Arbeit soll die Antwort ermöglichen?
3. Was ist die kleinste hilfreiche Dokumentation?

**Ersatzfrage:** „Wo sehe ich, ob am Wochenende gegossen wurde?“

**5 Minuten in Kleingruppen, danach vergleichen.**

<ExerciseTimer
  :phases="[{ label: 'Kleingruppen', minutes: 5 }]"
  show-overlay
  style="justify-content: center"
/>

<!--
Zeitanker: ca. 10:25 Uhr.
Übung 12 Minuten, danach 5 Minuten Auswertung. Erinnerung: Manches braucht ein Gespräch, anderes eine dauerhaft auffindbare Erklärung. Dokumentation soll nicht jede Kommunikation ersetzen.
-->

---

# Mögliche Lösung

**„Wo sehe ich, ob am Wochenende gegossen wurde?“**

- **Wer fragt?** Die Person, die für die Büropflanze zuständig ist.
- **Was möchte sie tun?** Am Montag prüfen, ob die Pumpe am Wochenende gelaufen ist.
- **Welche Doku hilft?** Ein kurzer Hinweis in der Bedienhilfe mit dem Pfad zur Anzeige und einer Erklärung, woran sie einen erfolgreichen Vorgang erkennt.

<!--
Zeitanker: ca. 10:42 Uhr.
Moderation: Erst zeigen, nachdem die Gruppen ihre Antworten vorgestellt haben.
-->

---
layout: two-cols-header
class: gepardec-text-sm
---

# Beispiel für die Bedienhilfe

::left::

> **Beispiel für den Hilfetext:** 
>
>„Öffne **Status → Bewässerungsverlauf**. Ein Eintrag wie **Sonntag, 08:15 · ausgeführt** zeigt, dass die Pumpensteuerung den Vorgang bestätigt hat.“


> **Bilder vermitteln Informationen auf einen Blick.** Ein markierter Screenshot zeigt hier, wo der Eintrag steht.

*Annahme für diese Lösung: Die Anwendung hat einen Bewässerungsverlauf.*

::right::

<img
  src="./assets/bewaesserungsverlauf-screenshot.png"
  alt="Fiktiver Screenshot der Pflanzenbewässerung. Unter Status → Bewässerungsverlauf ist der Eintrag Sonntag, 08:15 · ausgeführt orange umrandet."
  style="display: block; width: 100%; max-height: 19.5rem; object-fit: contain"
/>

<!--
Zeitanker: ca. 10:46 Uhr.
Moderation: Fragen, welche Information im Hilfetext die konkrete Prüfung ermöglicht.
-->

---

# Woran erkennen wir gute Doku?

- **Nützlich** · Welche konkrete Frage beantwortet sie?
- **Aktuell** · Stimmt die Information nach der letzten Änderung noch?
- **Verständlich** · Kann die Zielgruppe damit selbstständig weiterarbeiten?
- **Angemessen** · Welcher Detailgrad reicht für die Aufgabe und ihr Risiko?

---

# Für wen dokumentieren wir?

Am Montag ist im Bewässerungsverlauf kein Eintrag fürs Wochenende zu sehen.

| Wer fragt? | Was möchte die Person wissen? |
|---|---|
| Pflanzenverantwortliche Person | Muss ich jetzt selbst gießen? |
| Entwicklungsteam | Welche Regel hat entschieden, ob gegossen wird? |
| Betrieb | Hat der Sensor am Wochenende Messwerte geliefert? |
| Produktverantwortung | Wann soll das System die zuständige Person warnen? |

---
layout: two-cols-header
---

# Stakeholder-Analysis-Matrix

::left::

Sie hilft, Beteiligte und Betroffene systematisch einzuschätzen und zu entscheiden, wie wir sie einbinden.

Eine verbreitete Variante bewertet **Interesse am Vorhaben** und **Einfluss auf Entscheidungen**.

**Beispiel:** Hat der Betrieb viel Einfluss und hohes Interesse, binden wir ihn früh ein und klären gemeinsam, welche Informationen er für die Störungsanalyse braucht.

::right::

<StakeholderMatrix />

<!--
Zeitanker: ca. 10:53 Uhr.
Moderation: Die Einordnung hängt vom Vorhaben ab. Im Bewässerungsfall kann der Betrieb etwa die Warnregeln mitgestalten. In der folgenden Übung vertiefen wir die Informationsbedürfnisse der Beteiligten.
Quelle zur Einfluss-Interesse-Matrix: https://www.gov.scot/publications/project-initiation-business-cases-handbook/pages/6/

Anmerkung: Bild auch auf Übungsseite
-->

---

# Übung: Stakeholder-Matrix

**8 Minuten in Kleingruppen**

1. Sammelt Stakeholder für die Pflanzenbewässerung.
2. Überlegt für jede Rolle, was ihr wichtig ist und welche Entscheidungen sie beeinflussen kann.
3. Ordnet die Rollen nach Interesse und Einfluss in die Vier-Felder-Matrix ein. Begründet eure Einordnung in Stichworten.

**5 Minuten Diskussion** · Vergleicht eure Einordnungen und wählt pro Gruppe ein Qualitätsanliegen für nach der Mittagspause.

<ExerciseTimer
  :phases="[
    { label: 'Kleingruppen', minutes: 8 },
    { label: 'Diskussion', minutes: 5 },
  ]"
  show-overlay
  style="position: fixed; inset-inline: var(--gepardec-margin-x); bottom: 1.5rem; justify-content: center"
/>

<!--
Zeitanker: ca. 11:00 Uhr.
Moderation: Gruppen à 3–5 Personen. In der Diskussion nachfragen, auf welche Entscheidungen eine Rolle konkret Einfluss hat. Annahmen zur Einordnung sichtbar machen. Pro Gruppe ein Qualitätsanliegen für die Übung nach der Mittagspause festhalten. Mittagspause ab 11:25 Uhr.
-->

---
layout: two-cols-header
---

# Mögliche Lösung zur Stakeholder-Matrix

::left::

*Die Einordnung beruht auf angenommenen Zuständigkeiten im Übungsfall.*

**Qualitätsanliegen für nach der Mittagspause:** Fehlende Messwerte früh erkennen.

::right::

<StakeholderMatrix
  high-interest-low-influence="Pflanzenbesitzer"
  high-interest-high-influence="Betrieb"
  low-interest-low-influence=""
  low-interest-high-influence="Gebäude-IT"
/>

<!--
Zeitanker: ca. 11:13 Uhr.
Moderation: Nach den Gruppenergebnissen zeigen. Fragen, welche Einordnung sich ändert, wenn die pflanzenverantwortliche Person auch über die Warnregeln entscheidet.

| Stakeholder | Was ist ihnen wichtig? | Was können sie beeinflussen? | Einordnung |
|---|---|---|---|
| Pflanzenbesitzer | Sie möchte wissen, ob sie selbst gießen muss. | Sie stellt Grenzwerte ein und entscheidet bei Warnregeln kaum mit. | Hohes Interesse, wenig Einfluss auf die Warnregeln |
| Betrieb | Er möchte fehlende Messwerte früh erkennen. | Er legt mit fest, wann und wie das System warnt. | Hohes Interesse, viel Einfluss |
| Gebäude-IT | Ihr ist ein stabiler Netzbetrieb wichtig. | Sie entscheidet, welche Geräte ins WLAN dürfen. | Geringes Interesse an der Bewässerung, viel Einfluss auf die Netzanbindung |
-->

---
class: gepardec-text-sm
---

# Von „zuverlässig“ zu überprüfbar

Ein Qualitätsziel wird überprüfbar, wenn es ein beobachtbares Verhalten in einer konkreten Situation beschreibt.

- **Auslöser:** In drei aufeinanderfolgenden Messintervallen trifft kein Messwert ein.
- **Reaktion:** Das System löst bis zum nächsten gültigen Messwert keine automatische Bewässerung aus und zeigt eine Warnung an.
- **Messkriterium:** Die Warnung erscheint spätestens fünf Minuten nach dem dritten ausgebliebenen Messwert.

> **Qualitätsziel** · Trifft in drei aufeinanderfolgenden Messintervallen kein Messwert ein, setzt das System die automatische Bewässerung bis zum nächsten gültigen Messwert aus und zeigt spätestens fünf Minuten nach dem dritten ausgebliebenen Messwert eine Warnung an.

---
layout: two-cols-header
class: gepardec-text-sm
---

# Q42 und ISO/IEC 25010

::left::

- **ISO/IEC 25010:2023** definiert ein Modell mit Merkmalen, anhand derer sich die Qualität von Software- und anderen IT-Produkten beschreiben, messen und bewerten lässt.
- **<a href="https://quality.arc42.org/articles/arc42-quality-model" target="_blank" rel="noopener">Q42</a>** ist das Qualitätsmodell von arc42. Es bietet Qualitätsdimensionen wie „betriebsfähig“ (`operable`) und „zuverlässig“ (`reliable`) sowie Beispielanforderungen zum Nachschlagen.

::right::

<a href="https://quality.arc42.org/images/articles/iso-25010/ISO-25010-2023-detailed.png" target="_blank" rel="noopener" aria-label="Grafik zu ISO/IEC 25010:2023 in voller Größe öffnen" style="display: block; border: 0">
  <img src="https://quality.arc42.org/images/articles/iso-25010/ISO-25010-2023-detailed.png" alt="Detaillierte Übersicht der Qualitätsmerkmale nach ISO/IEC 25010:2023" style="display: block; width: 100%; max-height: 19.5rem; object-fit: contain; background: white" />
</a>

<!--
Zeitanker: ca. 12:15 Uhr.
Moderation: Die Modelle kurz einordnen und zur nächsten Übung überleiten.

- [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html)
- [Q42-Qualitätsmodell](https://quality.arc42.org/articles/arc42-quality-model)
-->

---

# Übung: Qualitätsziel formulieren

**15 Minuten in Kleingruppen** · Nehmt ein Qualitätsanliegen aus der Stakeholder-Matrix und formuliert daraus ein überprüfbares Qualitätsziel in einem Satz.

- Was soll das System leisten, damit das Anliegen erfüllt ist?
- Woran könnt ihr erkennen, dass das Ziel erreicht ist? (Messbarkeit)
- Zu welchem Qualitätsmerkmal nach Q42 oder ISO 25010:2023 passt es?

**5 Minuten Diskussion** · Lest eure Qualitätsziele vor und prüft gemeinsam, ob klar ist, was erreicht werden soll und woran ihr es erkennt. Ist es testbar? Passt das Qualitätsmerkmal?

<ExerciseTimer
  :phases="[
    { label: 'Kleingruppen', minutes: 15 },
    { label: 'Diskussion', minutes: 5 },
  ]"
  show-overlay
  style="position: fixed; inset-inline: var(--gepardec-margin-x); bottom: 1.5rem; justify-content: center"
/>

<!--
Zeitanker: ca. 12:20 Uhr.
Moderation: Bei vagen Formulierungen nach beobachtbarem Verhalten oder einem sinnvollen Messwert fragen. Ergänzte Messwerte als Annahmen kennzeichnen.
-->

---

# Mögliches Qualitätsziel

**Qualitätsanliegen** · Überbewässerung vermeiden

> Das System gibt pro Pflanze innerhalb von 60 Minuten höchstens 100 ml Wasser ab, auch wenn mehrere Messwerte unter dem Feuchtigkeitsgrenzwert liegen.

**Einordnung als Schutzgrenze** · Q42 <a href="https://quality.arc42.org/tag-safe/" target="_blank" rel="noopener">#safe</a> · ISO/IEC 25010:2023 **Safety → Operational constraint**

**So lässt es sich prüfen** · Speist innerhalb einer Stunde mehrere Messwerte unter dem Feuchtigkeitsgrenzwert ein und messt die abgegebene Wassermenge.

*Die 100 ml und 60 Minuten sind Annahmen für den Übungsfall.*

<!--
Zeitanker: ca. 12:40 Uhr.
Moderation: Nach den Gruppenergebnissen zeigen. Fragen, woran die Gruppen erkennen würden, dass ihr eigenes Qualitätsziel erreicht ist.

Die Einordnung geht davon aus, dass die Mengenbegrenzung Schäden durch Überbewässerung verhindern soll. Quellen: [Q42 · Operational constraint](https://quality.arc42.org/qualities/operational-constraint), [ISO/IEC 25010:2023 · Abschnitte 3.9 und 3.9.1](https://gso-sims-preview-doc-aws.s3-eu-west-1.amazonaws.com/gso-iso-iec-25010-2025-en.html).
-->

---

# arc42

<div style="display: grid; grid-template-columns: minmax(0, 3fr) minmax(0, 1fr); align-items: center; gap: 1.5rem">
  <img src="./assets/arc42-abschnitte.png" alt="Übersicht der zwölf arc42-Abschnitte mit einer Kurzbeschreibung pro Abschnitt" style="display: block; width: 100%; height: auto" />
  <div>
    <p>12 Abschnitte – flexibel anpassbar</p>
    <p>Die wichtigsten Qualitätsziele stehen in <strong>Abschnitt 1</strong>. In <strong>Abschnitt 10</strong> werden die Qualitätsanforderungen konkretisiert.</p>
  </div>
</div>

<style scoped>
h1:first-child {
  text-transform: none;
}
</style>

---

# arc42 hilft bei zwei Fragen

## Was sollten wir festhalten?

Das Entwicklungsteam möchte wissen, wo es eine neue Sensorart anbinden kann.

## Wie können wir es verständlich kommunizieren?

Eine kleine Bausteinsicht zeigt die zuständige Komponente. Ein Link führt zur Beschreibung der Sensorschnittstelle.

Die Abschnitte geben Orientierung. Der Umfang folgt Stakeholdern, Fragen und Risiken.

<!--
Zeitanker: ca. 12:45 Uhr.
Moderation: arc42 ist ein Template, kein Dokumentationsprojekt mit Vollständigkeitszwang. Zeige, dass Abschnitte leer, knapp, verlinkt oder vertieft sein können.
-->

---
layout: two-cols-header
class: gepardec-text-sm
---

# Übung: Was gehört wohin?

::left::

**15 Minuten** · Wählt für jedes Beispiel einen arc42-Abschnitt als Ablageort und markiert sinnvolle Querverweise.

- Der Bewässerungsdienst läuft auf einem Rechner im Gebäude.
- Neue Geräte dürfen ausschließlich das von der Gebäude-IT freigegebene WLAN nutzen.
- Das Modul „Bewässerungsregeln“ vergleicht die Messwerte mit den eingestellten Grenzwerten.
- Nach einem Bewässerungsbefehl meldet die Pumpensteuerung zurück, ob sie ihn ausgeführt hat.
- Spätestens fünf Minuten nach dem dritten ausgebliebenen Messwert erscheint eine Warnung.

::right::

<img src="./assets/arc42-abschnitte.png" alt="Übersicht der zwölf arc42-Abschnitte mit einer Kurzbeschreibung pro Abschnitt" style="display: block; width: 100%; height: auto; margin-top: 0.9em" />

<ExerciseTimer
  :phases="[{ label: 'Zuordnung', minutes: 15 }]"
  show-overlay
  style="justify-content: center"
/>

<!--
Zeitanker: ca. 12:50 Uhr.
Moderation: Die Gruppen arbeiten mit den fünf Beispielen auf der Folie. Eine Information bekommt einen führenden Ablageort. Andere Stellen können darauf verweisen. Diskutiert strittige Zuordnungen anhand des Leserbedarfs.
-->

---
class: gepardec-text-sm
---

# Mögliche Zuordnung

| Beispiel | Ablageort | Möglicher Querverweis |
|---|---|---|
| Rechnerstandort des Bewässerungsdienstes | **7 · Verteilungssicht** | — |
| Vorgabe zum Gebäude-WLAN | **2 · Randbedingungen** | Abschnitt 7 zeigt, welche Geräte darüber verbunden sind. |
| Aufgabe des Moduls „Bewässerungsregeln“ | **5 · Bausteinsicht** | Abschnitt 6 zeigt, wann das Modul aufgerufen wird. |
| Rückmeldung nach einem Bewässerungsbefehl | **6 · Laufzeitsicht** | Abschnitt 3 beschreibt den Austausch mit der externen Pumpensteuerung. |
| Warnung nach ausgebliebenen Messwerten | **10 · Qualitäts-anforderungen** | Abschnitt 6 zeigt den Ablauf, der die Frist einhalten muss. |

<!--
Zeitanker: ca. 13:05 Uhr.
Moderation: Die Pumpenrückmeldung als Diskussionsbeispiel aufgreifen. Wer wissen will, welche Daten die Systemgrenze überqueren, schaut in den Kontext. Wer wissen will, wann die Rückmeldung im Ablauf kommt, schaut in die Laufzeitsicht.

[Deutsche arc42-Übersicht](https://arc42.de/overview/)
-->

---
layout: two-cols-header
class: gepardec-text-sm
---

# Übung: Schlankes arc42-Gerüst

::left::

> **Der Betrieb fragt:** Was passiert, wenn keine aktuellen Messwerte verfügbar sind?

**5 Minuten in Kleingruppen**

1. Wählt drei arc42-Abschnitte, die ihr zuerst ausarbeiten würdet.
2. Notiert je Abschnitt, welche Information ihr dort festhaltet und wie sie dem Betrieb hilft.
3. Nennt einen Abschnitt, den ihr vorerst offenlasst.

::right::

<img src="./assets/arc42-abschnitte.png" alt="Übersicht der zwölf arc42-Abschnitte mit einer Kurzbeschreibung pro Abschnitt" style="display: block; width: 100%; height: auto; margin-top: 0.9em" />

<ExerciseTimer
  :phases="[{ label: 'Kleingruppen', minutes: 5 }]"
  show-overlay
  style="justify-content: center"
/>

<!--
Zeitanker: ca. 13:08 Uhr.
Übung 5 Minuten. Erwartbar: Kontext (Systemgrenze), Laufzeit (Fehlerpfad), Querschnittskonzept (Datenalter und Fehlerbehandlung), Qualitätsanforderungen, gegebenenfalls ADR oder Risiken. Mehrere Priorisierungen sind plausibel.

mehr Zeit
-->

---
layout: two-cols-header
class: gepardec-text-sm
---

# arc42 für den pragmatischen Start

## Pflicht für den Einstieg

::left::

**1 · Einführung und Ziele**<br />
Aufgabenstellung, wichtigste Qualitätsziele und Stakeholder.

**3 · Kontext und Abgrenzung**<br />
Systemgrenze, Nachbarsysteme und externe Schnittstellen.

**4 · Lösungsstrategie**<br />
Grundideen, Muster und Entscheidungen, die das System prägen.

::right::

**5 · Bausteinsicht (mindestens Ebene 1)**<br />
Statische Grundstruktur und wichtigste Module oder Komponenten.

**8 · Querschnittliche Konzepte**<br />
Vorgaben für mehrere Bausteine, etwa zu Sicherheit, Logging und Fehlerbehandlung.

**9 · Architekturentscheidungen**<br />
Wichtige Entscheidungen und ihre Begründung.

<!--
Zeitanker: ca. 13:13 Uhr.
Moderation: Den Kern als Empfehlung für einen pragmatischen Einstieg in die meisten Projekte vermitteln. Welche Kapitel zusätzlich früh gebraucht werden, ergibt sich aus den Fragen und Risiken des Projekts.
-->

---

# Welche Frage beantwortet diese Sicht?

Eine Sicht zeigt die Teile oder Abläufe eines Systems, die für eine konkrete Frage wichtig sind.

**Beispiel:** Es kommen keine aktuellen Messwerte an.

- **Bausteinsicht · Entwicklung** · Welcher Baustein erkennt, dass die Messwerte fehlen?
- **Laufzeitsicht · Betrieb** · Was passiert danach, und wann wird eine Warnung angezeigt?

---

# Vier Perspektiven auf fehlende Messwerte

| Perspektive | Welche Frage beantwortet sie? |
|---|---|
| **Kontextabgrenzung** | Von welchem externen Gerät erwarten wir Messwerte? |
| **Bausteinsicht** | Welcher Baustein erkennt, dass Messwerte fehlen? |
| **Laufzeitsicht** | Was passiert vom Ausbleiben der Messwerte bis zur Warnung? |
| **Verteilungssicht** | Auf welchem Rechner läuft der Dienst, und über welche Netzverbindung erreicht ihn der Sensor? |

---

# Welche Darstellung nehme ich?

> Entscheidend ist, welche Information eure Frage beantwortet. Wählt dafür die einfachste passende Darstellung.
<aside class="notation-note">

**Beispiele aus dem Bewässerungsfall**

| Frage | Passende Darstellung |
|---|---|
| Welche Geräte und Personen tauschen Informationen mit dem Bewässerungsdienst aus? | **C4-Systemkontextdiagramm** |
| In welcher Reihenfolge tauschen Dienst und Pumpensteuerung Nachrichten aus? | **UML-Sequenzdiagramm** |
| Wer reagiert auf eine Warnung, und wann wird der Betrieb hinzugezogen? | **BPMN-Prozessdiagramm** |
| Ab wann gilt ein Messwert als veraltet, und was passiert dann? | **Kurzer Text oder Regeltabelle** |

</aside>

<style scoped>
.notation-note {
  inset-inline: var(--gepardec-margin-x);
  bottom: var(--gepardec-margin-bottom);
  font-size: var(--gepardec-text-xs);
  line-height: 1.3;
}

.notation-note :is(th, td) {
  padding: 0.25em 0.6em;
}
</style>

---

# ISO/IEC/IEEE 42010:2022

Die Norm beschreibt Anforderungen an Architekturbeschreibungen.

- **Viewpoint** · Er legt fest, welche Anliegen eine Sicht behandelt und nach welchen Regeln sie aufgebaut ist. Für eine Laufzeitsicht könnten wir festlegen, dass sie Beteiligte, Nachrichten und deren Reihenfolge zeigt.
- **Sicht** · Sie zeigt das konkrete System nach diesen Regeln. Im Bewässerungsfall zeigt die Laufzeitsicht, wie aus einem Messwert ein Pumpenbefehl und eine Rückmeldung werden.

**Notation und Werkzeug wählen wir passend zur Aufgabe. Die Norm gibt keine Vorgaben!**

<!--
Zeitanker: ca. 13:45 Uhr.
Moderation: Am Beispiel verdeutlichen, wie die Regeln des Viewpoints die konkrete Laufzeitsicht leiten.

[ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74393.html)
-->

---

# Ein Diagramm braucht einen Zweck

Vor dem Zeichnen klären:

1. Für wen ist die Sicht?
2. Welche Frage beantwortet sie?
3. Was lassen wir bewusst weg?
4. Wie genau muss sie für diese Entscheidung sein?

> **Beispiel** · Für neue Teammitglieder zeigen wir, welche Personen und Geräte Informationen mit dem Bewässerungsdienst austauschen. So können sie erkennen, wo die Systemgrenze verläuft.

---

# Übung 1: Systemkontext

**10 Minuten in Kleingruppen**

1. Zeichnet die Systemgrenze des Bewässerungsdienstes.
2. Ergänzt Personen, Geräte und gegebenenfalls externe Dienste, die mit ihm Informationen austauschen.
3. Beschriftet jeden Pfeil mit der ausgetauschten Information. Markiert ergänzte Annahmen, etwa zu technischen Schnittstellen.

**Ergebnis** · Eine Skizze, an der ein neues Teammitglied erkennt, wer mit dem Dienst welche Informationen austauscht.

<ExerciseTimer
  :phases="[{ label: 'Kleingruppen', minutes: 10 }]"
  show-overlay
  style="position: fixed; inset-inline: var(--gepardec-margin-x); bottom: 1.5rem; justify-content: center"
/>

<!--
Zeitanker: ca. 13:55 Uhr.
Moderation: Keine Technologie vorgeben. Diagramm kann auf Papier entstehen. Achtet auf klare Grenze und verständliche Beziehungen.
-->

---

# Möglicher Systemkontext

<div class="centered-diagram">

```mermaid
flowchart LR
  Person["Pflanzenverantwortliche Person"]
  Sensor["Feuchtigkeitssensor"]
  Pumpe["Pumpensteuerung"]

  subgraph System["Systemgrenze"]
    Dienst["Bewässerungsdienst"]
  end

  Person -->|Grenzwerte| Dienst
  Dienst -->|Status und Warnungen| Person
  Sensor -->|Feuchtigkeitsmesswert| Dienst
  Dienst -->|Bewässerungsbefehl| Pumpe
  Pumpe -->|Ausführungsstatus| Dienst
```

</div>

<!--
Zeitanker: ca. 14:05 Uhr.
Moderation: Nach der Übung zeigen. Kann ein neues Teammitglied an jedem Pfeil erkennen, wer welche Information liefert?
-->

---

# Laufzeitsicht · Bewässerung

<div class="centered-diagram">

```mermaid {scale: 0.8}
%%{init: {"sequence": {"mirrorActors": false, "diagramMarginY": 8, "actorMargin": 30, "width": 135, "height": 32, "messageMargin": 20, "noteMargin": 6}}}%%
sequenceDiagram
  participant Sensor as Feuchtigkeitssensor
  participant Dienst as Bewässerungsdienst
  participant Pumpe as Pumpensteuerung
  participant Person as Pflanzenverantwortliche Person

  Sensor->>Dienst: Feuchtigkeitsmesswert
  Dienst->>Dienst: Grenzwerte prüfen
  Dienst->>Pumpe: Bewässerungsbefehl
  Pumpe-->>Dienst: Ausführungsstatus
  Dienst-->>Person: Status anzeigen
```

</div>

<!--
Zeitanker: ca. 14:10 Uhr.
Moderation: Diesen möglichen Ablauf für einen Messwert besprechen, der zur Bewässerung führt. Die Beteiligten und Nachrichten mit der Kontextsicht abgleichen.
-->

---

# Laufzeitsicht · Fehlende Messwerte

<div class="centered-diagram">

```mermaid {scale: 0.8}
%%{init: {"sequence": {"mirrorActors": false, "diagramMarginY": 8, "actorMargin": 30, "width": 135, "height": 32, "messageMargin": 20, "noteMargin": 6}}}%%
sequenceDiagram
  participant Sensor as Feuchtigkeitssensor
  participant Dienst as Bewässerungsdienst
  participant Person as Pflanzenverantwortliche Person

  Note over Sensor,Dienst: Drei Messintervalle ohne Messwert
  Note over Dienst: Automatik bis zum nächsten gültigen Messwert aussetzen
  Dienst-->>Person: Warnung anzeigen (spätestens nach 5 Min.)
```

</div>

<!--
Zeitanker: ca. 14:15 Uhr.
Moderation: Die Fünf-Minuten-Frist beginnt mit dem dritten ausgebliebenen Messwert. Im Anschluss beide Abläufe mit der Kontextsicht abgleichen.
-->

---

# Passen Kontext- und Laufzeitsicht zusammen?

Schauen wir gemeinsam auf die Systemgrenze, die Beteiligten und die Nachrichten in beiden Sichten.

<!--
Zeitanker: ca. 14:20 Uhr.
Moderation: Die gezeigte Kontextsicht im Plenum mit beiden Laufzeitdiagrammen vergleichen. Bei Bedarf mit Bewässerungsbefehl und Ausführungsstatus beginnen. Dann gemeinsam klären, ob erkennbar ist, wer über die Bewässerung entscheidet und wie der Dienst auf fehlende Messwerte reagiert.
-->

---

# Konsistenz zwischen Sichten

Begriffe und Verantwortlichkeiten sollten zusammenpassen.

- Kontext zeigt die richtigen Nachbarn
- Bausteine passen zur Systemgrenze
- Laufzeit nutzt existierende Verantwortlichkeiten
- Deployment ordnet die Bausteine einer Umgebung zu

**Änderungen an einer Sicht können andere Sichten betreffen.**

---

# Architekturentscheidungen: Warum festhalten?

> „Warum verschickt der Bewässerungsdienst Warnungen per E-Mail, wenn sie schon im Status stehen?“

Ein **Architecture Decision Record (ADR)** hält die Entscheidung und ihre Begründung fest.

- Welches Problem wollte das Team lösen?
- Welche Optionen hat es betrachtet?
- Was hat es entschieden und warum?
- Welche Folgen und Risiken erwartet es?

---
class: gepardec-text-sm
---

# ADR: ein schlankes Format

| Abschnitt | Was kommt hinein? |
|---|---|
| **Titel und Status** | Wie heißt die Entscheidung? Ist sie vorgeschlagen, beschlossen oder ersetzt? |
| **Kontext** | Welches Problem oder Qualitätsziel hat die Entscheidung ausgelöst? |
| **Entscheidung** | Was haben wir gewählt und warum? |
| **Alternativen** | Welche anderen Optionen haben wir geprüft? |
| **Konsequenzen** | Welche Vorteile, Nachteile und Risiken nehmen wir in Kauf? |
| **Bezüge** | Welche Qualitätsziele, Risiken oder anderen ADRs helfen beim Nachvollziehen? |

**Nutzt ein ADR für Entscheidungen mit spürbaren Folgen (nicht jede Entscheidung braucht einen ADR)**

---
layout: two-cols-header
class: gepardec-text-sm
---

# Übung: Schreibt ein ADR

::left::

**10 Minuten schreiben** · Wähle eine Frage und schreibe ein kurzes ADR.

- Bei Netzausfall lokal oder zentral entscheiden?
- Wie verhindern wir doppelte Pumpenbefehle?
- Wie integrieren wir eine neue Sensorart?

Begründe die Entscheidung mit einem Qualitätsziel. Nenne eine Alternative und eine Konsequenz.

**10 Minuten Austausch zu zweit** · Lest eure ADRs. Ist die Entscheidung nachvollziehbar? Welche Folge fehlt noch?

::right::

## ADR-Vorlage

- Titel und Status
- Kontext
- Entscheidung
- Alternativen
- Konsequenzen
- Bezüge

<ExerciseTimer
  :phases="[
    { label: 'Schreiben', minutes: 10 },
    { label: 'Austausch zu zweit', minutes: 10 },
  ]"
  show-overlay
  style="position: fixed; inset-inline: var(--gepardec-margin-x); bottom: 1.5rem; justify-content: center"
/>

<!--
Zeitanker: ca. 14:50 Uhr.
Moderation: Jede Person schreibt einen Entwurf. Beim anschließenden Austausch auf Nachvollziehbarkeit und erwartete Folgen achten.
-->

---
class: gepardec-text-sm
---

# Mögliches ADR

<div class="adr-example-table">

| Abschnitt | Beispiel |
|---|---|
| **Titel und Status** | Doppelte Ausführung von Pumpenbefehlen verhindern · Vorgeschlagen |
| **Kontext** | Eine Rückmeldung kann verloren gehen. Sendet der Bewässerungsdienst denselben Befehl erneut, könnte die Pumpe zweimal starten. |
| **Entscheidung** | Bei einer Wiederholung verwendet der Dienst dieselbe Befehls-ID. Die Pumpensteuerung speichert die ID vor dem Start dauerhaft und startet die Pumpe für diese ID höchstens einmal. |
| **Alternative** | Befehle bei fehlender Rückmeldung nie erneut senden. Dann können verlorene Befehle unerledigt bleiben. |
| **Konsequenzen** | Die Pumpensteuerung braucht dauerhaften Speicher. Nach einem Neustart kann bei bereits gespeicherten Befehlen unklar sein, ob die Pumpe tatsächlich lief. Dieser Fall muss geprüft werden. |
| **Bezug** | Das ADR unterstützt das Qualitätsziel **„Überbewässerung vermeiden“** aus Folie 22. |

</div>

<style scoped>
.adr-example-table :is(th, td) {
  padding: 0.25em 0.65em;
  line-height: 1.3;
}
</style>

<!--
Zeitanker: ca. 15:10 Uhr.
Moderation: Nach dem Austausch zu zweit zeigen. Das Risiko nach einem Neustart als Beispiel dafür aufgreifen, warum ein ADR auch die Folgen der Entscheidung festhält.
-->

---

# Verknüpft Entscheidung und Qualität

Das Beispiel-ADR zeigt, welchen Beitrag eine Entscheidung zum Qualitätsziel leistet.

- **Qualitätsziel** · Pro Pflanze höchstens 100 ml Wasser innerhalb von 60 Minuten.
- **Entscheidung** · Die Pumpensteuerung führt jede Befehls-ID höchstens einmal aus.
- **Beitrag** · Geht die Rückmeldung verloren, bleibt es bei höchstens einem Pumpenstart für denselben Befehl.
- **Zusätzlich nötig** · Eine Mengenbegrenzung über mehrere unterschiedliche Befehle hinweg.

<!--
Zeitanker: ca. 15:15 Uhr.
Moderation: Den Beitrag der Befehls-ID mit dem Qualitätsziel abgleichen. Herausarbeiten, dass sie doppelte Ausführung desselben Befehls verhindert, aber keine Mengenbegrenzung über verschiedene Befehle hinweg sicherstellt.
-->

---
class: gepardec-text-sm
---

# Querschnittliche Konzepte

Themen, die mehrere Bausteine betreffen:
- Fehlerbehandlung und Wiederholungen
- Logging und Beobachtbarkeit
- Sicherheit und Berechtigungen
- Teststrategie
- Technologie- und Schnittstellenregeln

Ein Konzept erklärt, **wie** wir solche Regeln im System anwenden.

> **Beispiel · Wiederholungen:** Der Bewässerungsdienst sendet bei keiner Rückmeldung denselben Befehl mit derselben Befehls-ID erneut. Die Pumpensteuerung erkennt die ID und führt den Befehl höchstens einmal aus.

<!--
Zeitanker: ca. 15:20 Uhr.
Moderation: Querschnittliche Konzepte gelten über mehrere Bausteine hinweg. Das Wiederholungsbeispiel mit dem ADR verbinden und besprechen, welche gemeinsame Regel Bewässerungsdienst und Pumpensteuerung anwenden.
-->

---

# Werkzeuge: Quelle und Ausgabe unterscheiden

| Zweck | Mögliche Mittel |
|---|---|
| Text und Review | Markdown, Confluence |
| Diagrammquellen | PlantUML, Draw.io |
| Schnittstellenvertrag | OpenAPI |
| Veröffentlichung / Prüfungen | CI/CD-Pipeline |

 **Das Werkzeug löst nicht von selbst Fragen zu Zuständigkeit und Aktualität.**

<!--
Zeitanker: ca. 16:10 Uhr.
Moderation: Die Werkzeuge als Beispiele einordnen. Entscheidend bleiben eine klare Quelle, Zuständigkeit und Aktualität der Information.
-->

---

# Was kann CI/CD unterstützen?

Bei jeder Änderung kann die Pipeline automatisch:

- Links und Format prüfen
- Diagrammquellen rendern
- OpenAPI-Dokumentation generieren
- Änderungen gemeinsam mit Code reviewen
- veröffentlichte Dokumentation bereitstellen

Automatisierung prüft Struktur. Menschen prüfen Bedeutung und Verständlichkeit.

<!--
Zeitanker: ca. 16:15 Uhr.
Moderation: An den Beispielen unterscheiden, was eine Pipeline zuverlässig prüfen kann und wo fachliche Beurteilung durch Menschen nötig bleibt.
-->

---

# Qualität und Zuständigkeit

Für jede Information sollte klar sein:

- wo die maßgebliche Fassung liegt
- wer Änderungen einpflegt
- welches Ereignis ein Review auslöst
- was automatisch prüfbar ist

**Beispiel:** Ändert sich eine Schnittstelle, wird auch die zugehörige Dokumentation geprüft.

Architekturänderung und Dokumentationsänderung gehören in denselben Arbeitsfluss.

<!--
Zeitanker: ca. 16:20 Uhr.
Moderation: Gemeinsam besprechen, wer eine Änderung einpflegt, was ein Review auslöst und wo die maßgebliche Information liegt.
-->

---

# Was heute entstanden ist

- Stakeholder-Fragen
- Qualitätsszenario
- zugeschnittenes arc42-Gerüst
- Kontext- und Laufzeitsicht
- ADR
- Konzeptbeispiel zu Wiederholungen

**Ein zusammenhängendes, kleines Architekturpaket.**

<!--
Zeitanker: ca. 16:40 Uhr.
Moderation: Die entstandenen Ergebnisse kurz durchgehen und die Gruppe ein hilfreiches Artefakt benennen lassen.
-->

---

# Transfer: Was nimmst du mit?

Beende den Satz:

> In meinem nächsten Projekt werde ich die Frage **…** für **…** mit **…** dokumentieren.

**Ein persönlicher nächster Schritt.**

<!--
Zeitanker: ca. 16:50 Uhr.
Moderation: Runde; Antworten kurz halten. Eine konkrete Frage und ein Artefakt nennen lassen, nicht nur „mehr dokumentieren“.
-->

---

# Drei Gedanken zum Mitnehmen

1. Dokumentation beginnt bei den Fragen der Menschen.
2. arc42 ist ein anpassbares Gerüst, kein Vollständigkeitswettbewerb.
3. Eine gute Doku wird mit der Architektur gepflegt und überprüft.

<!--
Zeitanker: ca. 16:58 Uhr.
Moderation: Die drei Gedanken als Abschluss bündeln und einen letzten nächsten Schritt aus der Runde hervorheben.
-->

---
layout: two-cols-header
class: gepardec-text-sm
---

# Quellen und weiterführende Links

::left::

## arc42 und Qualität

- [arc42 – Überblick und zwölf Abschnitte](https://arc42.org/overview/)
- [arc42-Dokumentation](https://docs.arc42.org/)
- [Q42-Qualitätsmodell](https://quality.arc42.org/articles/arc42-quality-model)
- [Q42 · Operational constraint (#safe)](https://quality.arc42.org/qualities/operational-constraint)
- [Q42 · ISO 25010:2023 mit Detailgrafik](https://quality.arc42.org/articles/iso-25010-update-2023)

::right::

## Normen und ergänzende Quellen

- [ISO/IEC 25010:2023 · Product quality model](https://www.iso.org/standard/78176.html)
- [Scottish Government · Influence and Interest Matrix](https://www.gov.scot/publications/project-initiation-business-cases-handbook/pages/6/)
- [ISO/IEC/IEEE 42010:2022](https://www.iso.org/standard/74393.html)
- [Stefan Zörner, Softwarearchitekturen dokumentieren und kommunizieren](https://api.pageplace.de/preview/DT0400.9783446472464_A42831971/preview-9783446472464_A42831971.pdf)
- [Gepardec: Hogarama](https://www.gepardec.com/blog/hogarama/)

<!--
Quellenhinweis: Hogarama ist Inspiration für den Anwendungsfall Pflanzenbewässerung. Systemmodell und Architekturentscheidungen in diesem Training sind fiktiv.
-->

---
layout: contact
name: Christian Salmhofer
role: Software Architekt
email: christian.salmhofer@gepardec.com
phone: +43 664 1630 198
photo: ./assets/csalmhofer.jpg
---

# Danke!
