# Spike 5: Datenquelle für die Angaben der Studierenden

**Typ:** Spike · [documentation#81](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/81)  
**Epic:** Epic 1 – Import course data & criteria independently of the LMS  
**Stand:** 16.12.2026, Grundlage ist `master`/`main` mit US 4.2, US 5.2, TT 5.1 und TT 5.3 · [English](index_EN.md)

## Kurzfassung und Empfehlung

- **Problem:** Seit US 4.2 und US 5.2 kann die Lehrkraft Attribute, Projektwünsche und
  Freunde/Konflikte als Kriterien einstellen. Die Daten dafür gibt es aber nur im Testkurs. Moodle
  liefert nur die Teilnehmerliste. Auf der VM sind die Teams deshalb praktisch zufällig.
- **Geprüft:** sechs Wege. Eine eigene Umfrage in Teamable, Moodle-Feedback über die Web Services,
  das Plugin „Fair Allocation“, CSV-Import, Daten aus Moodle (Noten) und Eingabe durch die Lehrkraft
  ([Optionen](#optionen)).
- **Empfehlung: Option A.** Studierende öffnen Teamable über die vorhandene Moodle-Aktivität (LTI).
  Dort beantworten sie die Fragen der Lehrkraft, sortieren die Projekte und nennen Freunde/Konflikte.
- **Warum:**
    - Nur dieser Weg liefert alle drei Angaben ohne Abstriche: echte Rangfolge, und Lehrende sehen
      nur Anzahlen.
    - Er braucht vom RZ nichts über LTI hinaus und funktioniert auch mit Canvas, wie Epic 1 es
      verlangt.
    - Datenmodell, Login für Studierende, Auswertung (US 4.2/5.2) und Algorithmus gibt es schon. Es
      fehlt nur die Erhebung.
    - Der Datenschutz lässt sich an einer Stelle umsetzen.
- **Und eine Umfrage direkt in Moodle?** Am 16.12. [getestet](#test-der-moodle-wege): Ein nicht
  anonymes Moodle-Feedback mit Fragen, die Teamable erzeugt, liefert alle drei Angaben, und Teamable
  kann sie mit dem Token aus TT 5.3 auslesen (Option B). Die Nachteile:
    - Die Lehrkraft sieht jede Antwort einzeln mit Namen, auch Geschlecht und Konflikte. Das lässt
      sich in Moodle nicht abschalten.
    - Keine echte Rangfolge der Projekte.
    - Handarbeit für Lehrende.
    - Das RZ muss eine weitere Funktion freigeben.
    - Nur Moodle.

    B ist deshalb die Alternative, falls Studierende unbedingt in Moodle bleiben sollen, dann ohne
    Geschlecht und Konflikte.
- **Kombinierbar** ([Kombinationen](#kombinationen)): Alle Wege schreiben in dieselben Daten. A ist
  der Kern. Die Lehrkraft kann Lücken füllen (F, ohne Geschlecht und Konflikte), ein CSV-Import (D)
  dient nur als Übergang, ein Import aus Moodle (E) kann später dazukommen.
- **Nicht empfohlen:** das Plugin „Fair Allocation“ (nur Projekte, verteilt selbst) und die
  Datenbank-Aktivität in Moodle.
- **Datenschutz** ([Datenschutz](#datenschutz)):
    - Alle Angaben sind freiwillig, jede Frage hat „keine Angabe“.
    - Für den Tokenismus-Schutz nur Geschlecht, keine Angaben nach Art. 9 DSGVO.
    - Vor echten Daten mit dem Datenschutzbeauftragten abstimmen.

## Ausgangslage

- Der Moodle-Import (LTI/NRPS) liefert nur Vorname, Nachname, Moodle-User-ID und Rolle.
- Seit [US 4.2](../../umsetzung/Algorithmus/TEAMBILDUNG_EINSTELLUNGEN.md) und
  [US 5.2](../../umsetzung/Algorithmus/PROJEKTWUENSCHE_FREUNDE.md) kann die Lehrkraft Attribute
  (*Distribute*, *Cluster*, *Tokenism protection*), *Project preferences* und *Friends & conflicts*
  als Kriterien wählen. Das Backend gibt sie an den Algorithmus weiter. **Die Daten gibt es aber nur
  im Testkurs** (`create_team_formation_test_course`). In echten Kursen und auf der VM sind die neuen
  Kriterien deaktiviert, die Teams sind praktisch zufällig.
- **Schon vorhanden:**
    - Attribute: `Attribute`, `AttributeOption`, `AttributeResponse`.
    - Freunde/Konflikte: `Relationship` (`Friend`/`Enemy`).
    - Projekte: `TeamSetTemplate`/`TeamTemplate` und ein Attribut vom Typ `TeamTemplateSlug`. Die
      Rangfolge ist die Reihenfolge der Antworten nach `id`, gelesen in
      `services/project_preferences.py`.
    - Login von Studierenden: Ein LTI-Launch als Studierende legt schon ein `CourseMember` mit Rolle
      `Student` an, endet danach aber mit 403 / „Course not found“.
    - Moodle: der Web-Service-Token der Lehrkraft und ein REST-Client aus
      [TT 5.3](../../umsetzung/LMS-Anbindung/MOODLE_GRUPPENEXPORT.md).
    - Ein Prototyp für einen Fragen-Editor („Profiles“), ohne Backend.
- **Es fehlt** jede Oberfläche und jeder Endpunkt, über die Daten echter Studierender hereinkommen.
  `AttributeViewSet` und `RelationshipViewSet` sind nicht geroutet, und `/api/v1/teamset-templates`
  (aufgerufen von „Project Sets“) gibt es nicht.

## Optionen

| Option | Beschreibung | Vorteile | Nachteile |
| --- | --- | --- | --- |
| **A: Umfrage in Teamable** | Studierende öffnen die vorhandene Teamable-Aktivität in Moodle (LTI), beantworten die Fragen der Lehrkraft, sortieren die Projekte und wählen Freunde/Konflikte aus der Teilnehmerliste | Einzige Option, die alle drei Angaben ohne Abstriche liefert: echte Rangfolge, Lehrende sehen nur Anzahlen. Braucht vom RZ nichts über LTI hinaus. LMS-unabhängig (auch Canvas). Auswertung (US 4.2/5.2) und Algorithmus sind fertig, nur die Erhebung fehlt. Daten bleiben auf dem HTWG-Server | Größter Aufwand: Studierendenansicht, Endpunkte mit eigenen Berechtigungen, Editoren für Fragen und Projekte. Teamable ist allein zuständig für Datenschutzhinweis, Löschung und Zugriffsschutz. Lehrende müssen an die Umfrage erinnern |
| **B: Moodle-Feedback über Web Services** | Die Lehrkraft legt in Moodle ein nicht anonymes Feedback an und importiert Fragen, die Teamable als XML-Datei erzeugt: Attribute als Auswahlfragen, Freunde/Konflikte als Dropdown aus der Teilnehmerliste, Projekte als „1./2./3. Wahl“. Teamable liest die Antworten mit dem Token der Lehrkraft (`mod_feedback_get_responses_analysis`) | Studierende bleiben in Moodle. Liefert alle drei Angaben pro Person mit Moodle-User-ID ([getestet](#test-der-moodle-wege)). Token und REST-Client gibt es seit TT 5.3. Keine Studierendenansicht in Teamable nötig | **Die Lehrkraft sieht jede Antwort einzeln mit Namen**, auch Geschlecht und Konflikte. Das lässt sich in Moodle nicht abschalten. Keine echte Rangfolge (doppelte Wahlen möglich). Handarbeit: Feedback anlegen, Datei importieren, bei neuen Teilnehmenden erneut importieren. Das RZ muss `mod_feedback_get_responses_analysis` freigeben, der Token liest dann auch Antworten der Studierenden. Nur Moodle |
| **C: Plugin „Fair Allocation“ (`mod_ratingallocate`)** | Studierende bewerten Projekte in Moodle | Erprobte Oberfläche für Projektwünsche | Nur Projekte. Verteilt selbst und konkurriert so mit unserem Algorithmus. Unklar, ob an der HTWG installiert. Keine dokumentierten Web Services, nur Datei-Export |
| **D: CSV-Import durch die Lehrkraft** | Die Lehrkraft erhebt die Daten mit einem beliebigen Werkzeug und lädt eine Datei hoch | Wenig Aufwand, jedes Werkzeug, jedes LMS | Manuell, Daten veralten. Zuordnung der Zeilen zu Personen unsicher: Teamable kennt nur Name und Moodle-ID, keine Matrikelnummer und keine E-Mail. Freunde/Konflikte als Namen. Dateien mit personenbezogenen Daten auf Rechnern der Lehrenden |
| **E: Daten, die schon in Moodle liegen** | Noten, Profilfelder | Für Studierende kein Aufwand. Mit dem Token aus TT 5.3 machbar | Nur wenige Attribute, keine Wünsche, keine Beziehungen. Braucht weitere Funktionen vom RZ. Noten zu nutzen ist eine Zweckänderung |
| **F: Eingabe durch die Lehrkraft** | Die Lehrkraft trägt die Daten in Teamable ein | Kein neuer Weg für Studierende | Daten stammen nicht von den Studierenden. Für große Kurse nicht machbar. Nur zum Füllen von Lücken sinnvoll |

Ein eigenes Moodle-Plugin wurde schon in [Spike 1](../LMS-Anbindung/ergebnis-spike-1.md) verworfen
und ist hier nicht weiter betrachtet.

## Welche Option liefert was?

✅ vollständig · ⚠️ eingeschränkt · ❌ nicht

| Option | Attribute | Projektwünsche | Freunde/Konflikte | Braucht vom RZ | LMS-unabhängig |
| --- | --- | --- | --- | --- | --- |
| A | ✅ | ✅ mit Rangfolge | ✅ Auswahl aus der Liste | nichts über LTI hinaus | ja |
| B | ✅ | ⚠️ „1./2./3. Wahl“, doppelte möglich | ✅ Dropdown aus der Liste, Lehrkraft sieht alles einzeln | eine Web-Service-Funktion zum Lesen | nein |
| C | ❌ | ✅ | ❌ | Installation des Plugins | nein |
| D | ✅ | ⚠️ | ⚠️ Namen | nichts | ja |
| E | ⚠️ Noten | ❌ | ❌ | Web-Service-Funktionen | nein |
| F | ⚠️ | ⚠️ | ⚠️ | nichts | ja |

## Test der Moodle-Wege

**Aufbau (16.12.2026):**

- Ein eigenes Moodle 4.5.4 (dasselbe Image wie im Dev-Stack) mit einem Kurs, einer Lehrkraft und
  vier Studierenden.
- Ein eigener Web-Service-Dienst, nachgebildet nach der Freigabe durch das RZ.
- Studierende antworten mit eigenen Tokens, die Lehrkraft liest mit ihrem Token, wie Teamable mit
  dem Token aus TT 5.3.

| Weg | Ergebnis |
| --- | --- |
| **Feedback, nicht anonym** | Liefert der Lehrkraft jede Antwort mit Moodle-User-ID. [MDL-80887](https://tracker-old.moodle.org/browse/MDL-80887) tritt in 4.5.4 nicht auf. Studierende sehen keine fremden Antworten |
| **Feedback-Fragen aus einer XML-Datei** | Der Import über „Fragen importieren“ funktioniert. Dropdowns mit Teilnehmerliste und Projekten liefern Freunde, Konflikte und Wahlen pro Person. Doppelte Wahlen nimmt Moodle an |
| **Abstimmung** | Liefert Namen nur bei „Ergebnisse veröffentlichen: mit Namen“. Zusammen mit „Ergebnisse nicht anzeigen“ sehen Studierende nichts. Ändert die Lehrkraft das später, sehen alle die Namen |
| **Datenbank-Aktivität** | Scheidet aus. Standardmäßig sieht jede Person alle Einträge, auch Konflikte. Entzieht die Lehrkraft Studierenden das Recht `mod/data:viewentry`, kommen sie nicht mehr an die Aktivität und können über die App nicht speichern |
| **Lehrkraft sieht einzelne Antworten** | Bei allen Wegen. Die Lehrkraft kann das nicht abschalten: `mod/feedback:viewreports` ist als datenschutzrelevant markiert (`RISK_PERSONAL`), und für die eigene Rolle darf sie Rechte ohnehin nicht ändern |

Nicht geprüft: das echte RZ-Setup der HTWG, ein erneuter XML-Import, wenn schon Antworten vorliegen,
und große Kurse.

**Weitere Varianten von B:**

| Variante | Bewertung |
| --- | --- |
| Teamable liest mit einem technischen Konto, die Lehrkraft verliert den Einblick | nicht realistisch: Das ginge nur durch einen Admin, pro Aktivität |
| Echte Rangfolge über ein Quiz mit dem Fragetyp [„Ordering“](https://docs.moodle.org/403/en/Ordering_question_type) (Standard seit Moodle 4.4) | möglich, aber zweckentfremdet: Ein Quiz bewertet gegen eine „richtige“ Reihenfolge und legt eine Note an. Nicht bis zum Auslesen getestet |
| Plugin „Questionnaire“ (Rangfolge ohne doppelte Wahlen) | kein Web Service zum Lesen, nur CSV. Das RZ müsste es installieren |
| Teamable legt die Aktivität in Moodle selbst an | nicht möglich: Dafür gibt es keinen Web Service, nur ein eigenes Plugin (in Spike 1 verworfen) |

## Kombinationen

Die Optionen schließen sich nicht aus. Alle schreiben in dieselben Modelle (`AttributeResponse`,
`Relationship`). Auswertung (US 4.2/5.2) und Algorithmus merken nicht, woher eine Angabe stammt.

| Kombination | Wofür | Bewertung |
| --- | --- | --- |
| **A + F** (Umfrage + Lehrkraft) | Nachzügler und Studierende ohne Antwort. Keine Konflikte: Einschätzungen der Lehrkraft über Studierende ohne deren Wissen wären der heikelste Fall | **ja**, geringer Aufwand |
| **A + D** (Umfrage + CSV) | Übergang, bis A fertig ist, oder Kurse mit schon erhobenen Daten | **nur bei Bedarf**, die Zuordnung über Namen bleibt unsicher |
| **A + E** (Umfrage + Moodle-Daten) | Attribute wie Studiengang aus Moodle, Wünsche und Beziehungen aus der Umfrage | **später**, abhängig vom RZ. Noten sind eine Zweckänderung |
| **A + B** (Umfrage + Moodle-Feedback) | Unkritische Angaben (Vorwissen, Zeitfenster, Projektwünsche) per Moodle-Feedback, Geschlecht und Konflikte nur in Teamable | **möglich**: Die Lehrkraft sieht dann nur unkritische Angaben einzeln. Studierende antworten aber an zwei Orten |
| **A + C** (Umfrage + Fair Allocation) | Projektwünsche über das Moodle-Plugin | **nein**, das Plugin verteilt selbst |

Damit sich Quellen kombinieren lassen:

- **Herkunft:** ein Feld `source` an `AttributeResponse` und `Relationship` (`survey`, `instructor`,
  `import`). Gespeichert wird nur die geltende Angabe, die Auswertung bleibt unverändert.
- **Vorrang beim Schreiben:** eigene Angabe der Studierenden vor Eingabe der Lehrkraft vor Import.
  Die Lehrkraft füllt also nur Lücken. „Keine Angabe“ zählt als eigene Angabe und wird nicht
  ersetzt. Geschlecht und Konflikte trägt die Lehrkraft nicht ein. Dürfte sie Angaben überschreiben,
  müsste sie einzelne Antworten sehen, entgegen dem Grundsatz „Lehrende sehen nur Anzahlen“.
- **Schmale Import-Schnittstelle:** eine Funktion pro Quelle, die in diese Modelle schreibt. Neue
  Quellen kommen ohne Änderung an Umfrage und Auswertung hinzu.
- **Datenschutz:** Jede genutzte Quelle gehört in den Hinweistext. Angaben der Lehrkraft und
  Importe stammen nicht von den Studierenden selbst, sie müssen davon erfahren (Art. 14 DSGVO).

## Datenschutz

!!! note "Vom Datenschutzbeauftragten der HTWG zu bestätigen"
    Dieser Abschnitt ordnet die Angaben fachlich ein und ist keine Rechtsberatung. Rechtsgrundlage
    (Einwilligung oder Aufgabe der Hochschule), Verzeichnis von Verarbeitungstätigkeiten und
    Löschfristen klärt der Datenschutzbeauftragte, am besten zusammen mit der Speicherung des
    Moodle-Tokens aus TT 5.3 (siehe [Produktionsplan](../../umsetzung/Deployment/production-plan.md)).

- **Freiwillig:** Jede Frage bietet „keine Angabe“. Wer nichts angibt, bekommt trotzdem ein Team.
- **Zweck:** nur die Teambildung in diesem Kurs. Nach Moodle gehen nur die Teams.
- **Sichtbarkeit:** Lehrende sehen nur Anzahlen, nie einzelne Antworten (in `team-generation-options`
  schon so). Die Teamansicht zeigt nur Namen. **Bei allen Moodle-Wegen (B) gilt das nicht**: Dort
  sieht die Lehrkraft jede Antwort mit Namen. Geschlecht und Konflikte deshalb nicht über Moodle
  erheben.
- **Löschung:** Antworten und Beziehungen werden nach der Teambildung bzw. zum Kursende gelöscht,
  bei B auch in Moodle.

| Angabe | Einordnung | Vorschlag |
| --- | --- | --- |
| Vorwissen (Selbsteinschätzung), Zeitfenster, Studiengang, Semester, Projektwünsche | normale personenbezogene Daten | erheben, optional |
| Freunde | normal, betrifft Dritte | erheben, höchstens 3 |
| Konflikte | normal, aber sozial heikel | nur wenn die Lehrkraft sie einschaltet, höchstens 1–2. Der Hinweis muss sagen, dass Lehrende *invert* nutzen können (US 5.2) |
| Noten | Zweckänderung | lieber Selbsteinschätzung |
| **Geschlecht** (Tokenismus-Schutz) | nicht in Art. 9 DSGVO genannt, kann aber indirekt Art.-9-Daten verraten (EuGH) | einziges Merkmal für den Tokenismus-Schutz, mit „divers“ und „keine Angabe“. Wer „keine Angabe“ wählt, wird nicht geschützt, das muss der Hinweis sagen |
| Ethnische Herkunft, Gesundheit/Behinderung, Religion, sexuelle Orientierung | besondere Kategorien, Art. 9 DSGVO | **nicht erheben** |
| Staatsangehörigkeit, Herkunftsland | lässt auf ethnische Herkunft schließen | vermeiden, stattdessen nach der Arbeitssprache fragen |

**Im Code vor echten Daten noch offen:**

- `/privacy` zeigt noch den Text von „Study Buddy“ der UBC (Recht von British Columbia).
- `IsCourseInstructor.has_permission` gibt immer `True` zurück. Endpunkte für Studierende brauchen
  deshalb eine eigene Berechtigungsklasse.
- Das Backend schickt die Namen der Studierenden an die Algorithmen-API, obwohl der Algorithmus nur
  IDs braucht.
- Antworten werden nicht gelöscht.

**Laufender Aufwand:** Das meiste ist einmalig (Freigabe, Hinweistext, Berechtigungen,
Löschfunktion). Danach bleiben ein Löschjob per Cron, das Aufräumen alter Moodle-Tokens, Updates der
Abhängigkeiten und Anfragen auf Auskunft oder Löschung (Art. 15/17 DSGVO). Bei jeder neuen
Datenquelle oder jedem neuen Merkmal müssen Hinweistext und Verzeichnis nachgezogen werden.

## Machbarkeit

| Option | Aufwand | Blocker | Realistisch? |
| --- | --- | --- | --- |
| A | mittel bis hoch, gut teilbar | keiner | **ja** |
| B | mittel: XML erzeugen, Import, Zuordnung, Bereinigung doppelter Wahlen | Freigabe durch das RZ | technisch ja (getestet), an der HTWG abhängig vom RZ. Lehrkraft sieht alles einzeln |
| C | mittel | Installation des Plugins | nein |
| D | niedrig | keiner | ja, aber unsichere Zuordnung |
| E | niedrig bis mittel | Freigabe durch das RZ | nur als Ergänzung |
| F | niedrig | keiner | nur als Ergänzung |

## Hinweise zur Umsetzung

Für Option A:

- **Eigenes Backend-Modul** (z. B. `app/survey/` mit einem Modell `Survey` für Status und Frist)
  statt neuer Felder an `Course` und neuer Actions in `CourseViewSet`. In diesen Dateien arbeiten
  mehrere Teams parallel.
- **Vorhandene Modelle weiterverwenden** (`Attribute`, `AttributeResponse`, `Relationship`,
  `TeamSetTemplate`), damit US 4.2 und US 5.2 unverändert weiterlaufen.
- **Rangfolge ausdrücklich speichern:** ein Feld `rank` an `AttributeResponse` (eine Migration,
  angepasst wird nur `services/project_preferences.py`), statt sich auf die Reihenfolge der `id` zu
  verlassen.
- **Herkunft von Anfang an speichern:** Das Feld `source` (Standard `survey`) gleich mit der Umfrage
  anlegen. Später nachgerüstet müssten vorhandene Daten zugeordnet werden.
- **Berechtigungen:** eine eigene Klasse für Studierende (z. B. `IsCourseStudent`, nur eigene Daten).
- **Weiterleitung:** Studierende müssen nach dem LTI-Launch auf der Umfrage landen statt auf der
  403-Seite.
- **Projekte:** `TeamSetTemplate` hängt heute an keinem Kurs, nur über das Attribut vom Typ
  `TeamTemplateSlug`.

## Quellen

- [Moodle-API](../LMS-Anbindung/moodle-api.md) und [Ergebnis Spike 1](../LMS-Anbindung/ergebnis-spike-1.md)
- [Teamgröße und Kriterien (US 4.2)](../../umsetzung/Algorithmus/TEAMBILDUNG_EINSTELLUNGEN.md)
- [Projektwünsche und Freunde/Konflikte (US 5.2)](../../umsetzung/Algorithmus/PROJEKTWUENSCHE_FREUNDE.md)
- [Teams als Gruppen nach Moodle exportieren (TT 5.3)](../../umsetzung/LMS-Anbindung/MOODLE_GRUPPENEXPORT.md)
- [Moodle Docs: Viewing Feedback responses](https://docs.moodle.org/404/en/mod/feedback/analysis)
- Moodle Tracker: [MDL-57821](https://tracker-old.moodle.org/browse/MDL-57821) (User-IDs nur bei nicht anonymem Feedback), [MDL-80887](https://tracker-old.moodle.org/browse/MDL-80887)
- [Moodle Docs: Ratingallocate](https://docs.moodle.org/405/en/Ratingallocate)
- [Moodle Docs: Ordering question type](https://docs.moodle.org/403/en/Ordering_question_type)
- [Universität Bamberg: Besondere Kategorien personenbezogener Daten](https://www.uni-bamberg.de/datenschutz/datenschutz-erlaeuterungen/elementaria/besondere-kategorien-personenbezogener-daten/)
- [Universität Regensburg: EuGH zu indirekten Angaben nach Art. 9 DSGVO](https://www.uni-regensburg.de/universitaet/aktuelles/nachrichten/nachricht/12-06-2023_eugh-entscheidet-auch-indirekte-angaben-koennen-unter-besondere-kategorien-personenbezogener-daten-fallen)
