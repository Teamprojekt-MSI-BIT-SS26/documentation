# Teamgröße und Kriterien für die Teambildung festlegen

**Epic:** Epic 2 – Automate Team Generation  
**User Story:** Als Lehrkraft möchte ich die Teamgröße und die Kriterien für die Teambildung festlegen, damit die Teams zu meinem Kurs und meinen didaktischen Zielen passen.

Der Code liegt auf dem Branch `feature/team-formation-settings` in zwei Repositories:

- [teamable-frontend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-frontend): Einstellungsdialog, Ziel `main` (der aktuelle `main` mit dem LMS-neutralen Frontend ist eingemergt)
- [teamable-backend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-backend): Übersetzung in Prioritäten, Ziel `master` (baut auf der [Backend-Integration](../Backend-Integration/INTEGRATION.md) auf, die schon gemergt ist)

!!! warning "Stand 02.12.2026: Pull Requests offen"
    Frontend: [teamable-frontend#2](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-frontend/pull/2) nach `main`,
    Backend: [teamable-backend#5](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-backend/pull/5) nach `master`.
    **Offen** ist ein manueller Klicktest im Browser mit den [Testdaten](#testdaten).

## Ergebnis

Bisher wurde beim Klick auf „Generate teams“ nur **ein** Attribut (eine Note aus dem Gradebook)
ausgewählt. Teamgröße, Art der Verteilung und Reihenfolge waren fest im Backend hinterlegt. Jetzt
legt die Lehrkraft im Dialog „Team formation settings“ die Teamgröße, beliebig viele Kriterien und
deren Reihenfolge fest. Das Backend übersetzt die Kriterien in Prioritäten des Priority-Algorithmus.

| Akzeptanzkriterium | Umsetzung |
| --- | --- |
| Settings form | Teamgröße, *Distribute*, *Cluster* und *Tokenism protection* sind im Dialog „Team formation settings“ einstellbar. |
| Prioritization | Die Reihenfolge ist per Drag & Drop oder Pfeil-Buttons einstellbar. Sie wird als Reihenfolge der `criteria` gesendet und vom Backend 1:1 als Reihenfolge der `priorities` an den Algorithmus übergeben. |
| Validation | Ungültige Eingaben werden markiert und verhindern das Absenden, z. B. eine Teamgröße, die nicht zur Anzahl der Studierenden passt, oder kein Kriterium. Das Backend prüft zusätzlich (siehe [Validierung](#validierung)). |
| Test data | Der Command `create_team_formation_test_course` legt einen Testkurs mit Attributen für alle drei Kriterien an (siehe [Testdaten](#testdaten)). |
| Handover | Die Einstellungen gehen per `POST generate_teams` ans Backend, werden in Prioritäten übersetzt und bei der Teambildung berücksichtigt. Mit dem echten Algorithmus geprüft (siehe [Tests](#tests)). |

## Begriffe

| Begriff | Bedeutung | Beispiel |
| --- | --- | --- |
| **Distribute** (heterogene Teams) | Die Werte eines Attributs werden möglichst gemischt auf die Teams verteilt. | In jedem Team sind Anfänger **und** Experten. |
| **Cluster** (homogene Teams) | Studierende mit dem gleichen Wert kommen ins gleiche Team. | Wer montags vormittags Zeit hat, arbeitet zusammen. |
| **Tokenism protection** | Niemand aus einer (Minderheiten-)Gruppe sitzt als einzige Person dieser Gruppe in einem Team. Ein Team hat also 0 oder mindestens N Personen der Gruppe (Standard N = 2). | Keine Frau als einzige Frau in einem sonst männlichen Team. |
| **Priorität** | Kriterien können sich widersprechen, z. B. „Zeitfenster bündeln“ und „Vorwissen mischen“. Die Reihenfolge der Liste legt fest, welches wichtiger ist. Platz 1 ist am wichtigsten. | |

## Entscheidungen

### F1: Wie sieht die Schnittstelle zum Backend aus?

**Entscheidung:** Das Frontend schickt **fachliche** Kriterien (`criteria`), nicht die technischen
Prioritäten des Algorithmus. Das Backend übersetzt sie.

- Der Algorithmus arbeitet nicht mit den Options-IDs der Datenbank, sondern mit Ganzzahlen, die das
  Backend aus den Optionen erzeugt (`get_attribute_values`). Der Tokenismus-Schutz braucht genau so
  einen internen Wert, und den kennt nur das Backend.
- Für *Cluster* verlangt der Algorithmus zusätzlich `max_num_choices`. Dieses technische Detail soll
  die Lehrkraft nicht interessieren.
- Das Frontend bleibt unabhängig vom Algorithmus. Ändert sich der Algorithmus, muss nur das Backend
  angepasst werden.
- Das Feld `priorities` aus der [Backend-Integration](../Backend-Integration/INTEGRATION.md) bleibt
  für Experten und Tests erhalten, lässt sich aber nicht mit `criteria` mischen.

### F2: Feste Teamgröße oder Min/Max? Was passiert mit übrigen Studierenden?

**Entscheidung:** Die Lehrkraft gibt **eine** Wunsch-Teamgröße ein. Geht die Rechnung nicht auf,
werden einige Teams um genau eine Person kleiner (bevorzugt) oder, falls das nicht geht, um genau
eine Person größer. Die Aufteilung wird live angezeigt, z. B.
„26 students → 7 teams: 5 × 4 students, 2 × 3 students“.

- Lehrkräfte denken in „4er-Teams“, nicht in Min/Max-Werten und Teamanzahl.
- Teams unterscheiden sich nie um mehr als eine Person. Das ist fair.
- Kleinere Teams werden vorgezogen, weil die Wunschgröße meist als Obergrenze gemeint ist
  (Arbeitsaufteilung, Raumgröße).
- Teams mit nur einer Person gibt es nie (Mindestgröße 2).
- Das Frontend rechnet daraus `min_team_size`, `max_team_size` und `total_teams`. Genau diese Werte
  prüft das Backend nach der Teambildung (`validate_teams`), beide Seiten passen also zusammen.
- Lässt sich keine solche Aufteilung finden (z. B. 7 Studierende, Teamgröße 5), ist die Eingabe
  ungültig. Das verlangt das Akzeptanzkriterium „Teamgröße passt nicht zur Anzahl der Studierenden“.

### F3: Tokenismus für ein ganzes Attribut oder einen bestimmten Wert?

**Entscheidung:** Für einen bestimmten Wert („Gruppe“), z. B. Geschlecht = weiblich, plus eine
Mindestanzahl pro Team (Standard 2, änderbar).

- Fachlich schützt man immer eine konkrete Gruppe. Ein ganzes Attribut wie „Geschlecht“ zu schützen
  ergibt keinen Sinn, weil die Mehrheitsgruppe keinen Schutz braucht.
- Genau so ist die `tokenization`-Priorität im Algorithmus aufgebaut (`attribute_id` + `value` +
  `threshold`, Richtung `min_of`).
- Sollen mehrere Gruppen geschützt werden, legt man mehrere Kriterien an.

### F4: Reicht eine Reihenfolge oder braucht es Gewichte?

**Entscheidung:** Eine reine Reihenfolge, per Drag & Drop oder mit Pfeil-Buttons.

- Der Priority-Algorithmus arbeitet selbst mit einer geordneten Liste und nicht mit Gewichten.
  Gewichte würden eine Genauigkeit vortäuschen, die der Algorithmus nicht umsetzt.
- Eine Reihenfolge ist für Lehrkräfte leichter zu verstehen als Zahlen.
- Die Pfeil-Buttons machen das Sortieren auch per Tastatur und auf Touch-Geräten möglich.
  Drag & Drop funktioniert ebenfalls per Tastatur.

### F5: Woher kommen die Attribute?

**Entscheidung:** Neuer Endpunkt `GET /courses/{id}/team-generation-options/`.

- Der bisherige Endpunkt `grade-attributes` liefert nur Noten-Attribute mit `id` und `name`, ohne
  Optionen und ohne Anzahl der Studierenden.
- Das Formular braucht aber alle nutzbaren Attribute, ihre Werte (für den Tokenismus-Schutz), wie
  viele Studierende jeden Wert haben (für die Validierung) und die Gesamtzahl der Studierenden (für
  die Teamgröße). Ein einziger Aufruf liefert alles.

### Weitere Entscheidungen

| Thema | Entscheidung |
| --- | --- |
| Algorithmus | Mit Kriterien wird immer der Priority-Algorithmus verwendet. Mit `random` sind Kriterien verboten, weil sie dort ignoriert würden. |
| Freundschaften/Konflikte | Mit Kriterien erzeugt das Backend **nur** die Prioritäten zu diesen Kriterien, damit die Lehrkraft genau das bekommt, was sie eingestellt hat. Die Startlösung berücksichtigt vorhandene Beziehungen trotzdem über `social_weight`. |
| Sprache der Oberfläche | Englisch, wie im restlichen Frontend. |
| Letzte Einstellungen | Bleiben erhalten, solange die Seite offen ist. So kann man nach dem Generieren nachjustieren. |
| Fehler | Der Dialog bleibt offen, und die Meldung des Backends erscheint im Toast statt der allgemeinen Canvas-Meldung. |

## Ablauf

```
Lehrkraft klickt „Generate teams“ (Team-Sets-Seite oder Setup-Assistent)
  │  GET /api/v1/courses/{id}/team-generation-options/
  │  → Anzahl Studierende, Attribute, Werte, Anzahl pro Wert
  ▼
Dialog „Team formation settings“
  │  Teamgröße und Kriterien einstellen und sortieren
  │  Frontend-Validierung (sofort sichtbar, verhindert das Absenden)
  │  POST /api/v1/courses/{id}/generate_teams/
  │  { min_team_size, max_team_size, total_teams, criteria[...] }
  ▼
Backend (teamable-backend)
  │  1. Serializer prüft erneut
  │  2. übersetzt criteria → priorities
  │  3. POST /api/generate/teams/
  ▼
Algorithmen-API (algorithms, priority)
  ▼
Backend
  │  4. prüft das Ergebnis, speichert ein TeamSet
  ▼
{"team_set_id": 12} → Toast „Teams generated successfully“ mit Button „View“
```

## Änderungen

### Repository `teamable-frontend`

| Datei | Art | Änderung |
| --- | --- | --- |
| `src/app/(app)/course/[courseId]/components/TeamFormationSettingsDialog.tsx` | neu | Der Einstellungsdialog, siehe unten |
| `src/lib/team-formation.ts` | neu | Die gesamte Logik ohne React, siehe unten |
| `src/_temp_types/teamGeneration.ts` | neu | TypeScript-Typen für Request und Options-Endpunkt (abgelegt wie die übrigen Backend-Typen) |
| `src/hooks/use-team-generation-options.ts` | neu | React-Query-Hook für `GET team-generation-options`. Lädt erst, wenn der Dialog offen ist (`enabled`). |
| `src/hooks/use-generate-teams.tsx` | geändert | Nimmt den neuen `GenerateTeamsRequest` statt `{ attribute }`. Der Fehler-Toast zeigt die konkrete Meldung des Backends, z. B. „24 students cannot be split …“. |
| `src/app/(app)/course/[courseId]/team-sets/page.tsx` | geändert | Verwendet den neuen Dialog |
| `src/app/(app)/course/[courseId]/setup/(hooks)/useSetupSteps.tsx` | geändert | Verwendet den neuen Dialog. Der Text des Schritts „Generate teams“ ist angepasst (vorher „A pre-configuration we have set up …“, das stimmt nicht mehr). |
| `src/app/(app)/course/[courseId]/components/GenerateTeamsAttributeSelector.tsx` | gelöscht | Der alte Dialog mit nur einem Attribut |
| `test/team-formation.test.ts` | neu | 17 Jest-Tests für Aufteilung, Validierung, Request und Fehlertexte |

**Der Dialog** besteht aus:

- **Teamgröße:** Zahlenfeld mit Live-Vorschau der Aufteilung.
- **Kriterienliste:** Jede Zeile zeigt die Priorität (1., 2., …), den Typ als Badge mit kurzer
  Erklärung und die Attribut-Auswahl. Beim Tokenismus-Schutz kommen die Gruppe (Wert, mit Anzahl
  Studierender) und „At least per team“ dazu.
- **Sortieren:** per Drag & Drop (`@dnd-kit`, war schon im Projekt, siehe
  `profiles/CategoricalMulti.tsx`) oder über die Pfeil-Buttons. Der Papierkorb löscht ein Kriterium.
- **Hinzufügen:** „+ Distribute attribute“, „+ Cluster attribute“, „+ Tokenism protection“.

Für das Formular wird **Formik** verwendet, weil es im Projekt schon für Login und Signup genutzt
wird. Es übernimmt `submitCount`, `touched` und `isSubmitting`. Fehler erscheinen erst, wenn ein
Feld bearbeitet oder auf „Generate teams“ geklickt wurde, damit ein leeres Formular nicht sofort rot
ist. Das Absenden wird bei Fehlern immer verhindert.

**`src/lib/team-formation.ts`** trennt die Regeln von der Oberfläche. So lassen sie sich schnell mit
Jest testen und später wiederverwenden, z. B. für eine eigene Einstellungsseite:

| Funktion | Aufgabe |
| --- | --- |
| `computeTeamDistribution()` | Aufteilung der Studierenden in Teams (siehe [F2](#f2-feste-teamgroe-oder-minmax-was-passiert-mit-ubrigen-studierenden)) |
| `describeTeamDistribution()` | Text für die Vorschau |
| `validateTeamFormationSettings()` | Alle Prüfungen (siehe [Validierung](#validierung)). Gibt die Fehler in der Form zurück, die Formik erwartet. |
| `buildGenerateTeamsRequest()` | Baut den Request. Die Reihenfolge der Kriterien bleibt erhalten, sie ist die Priorität. |
| `formatBackendError()` | Macht aus `{"error": ...}` oder Serializer-Feldfehlern eine lesbare Meldung |

!!! note "Ungenutzte Dateien"
    `src/components/GradeSourceAttributeSelector.tsx` und `src/hooks/use-grade-attributes.ts` werden
    nicht mehr verwendet. Sie wurden bewusst **nicht** gelöscht, weil sie für den Noten-Import wieder
    gebraucht werden könnten. Ob aufgeräumt wird, kann das Team separat entscheiden.

### Repository `teamable-backend`

| Datei | Art | Änderung |
| --- | --- | --- |
| `src/app/services/team_generation.py` | geändert | Neue Dataclass `TeamFormationCriterion` (`type`, `attribute`, `option`, `min_count`), neues Feld `criteria` in `TeamGenerationParameters`, neue Funktion `build_criteria_priorities()` (siehe [Übersetzung](#ubersetzung-der-kriterien)) |
| `src/app/serializers/team_generation.py` | geändert | `TeamFormationCriterionSerializer` prüft ein einzelnes Kriterium. `GenerateTeamsSerializer` hat das Feld `criteria` und zusätzliche Prüfungen. `get_team_generation_options()` liefert die Daten für den neuen Endpunkt. |
| `src/app/views/course.py` | geändert | Neue Action `GET courses/{id}/team-generation-options/`, nur für Lehrende (`IsCourseInstructor`) |
| `docs/team_generation.md` | geändert | Kurzer Hinweis auf die neuen Felder |
| `src/app/management/commands/create_team_formation_test_course.py` | neu | Erzeugt die [Testdaten](#testdaten) |
| `src/app/tests/test_team_formation_settings.py` | neu | 16 Tests: Übersetzung der Kriterien, Validierung, Endpunkt, Testdaten |

Weitere Punkte in `team_generation.py`:

- Mit Kriterien gehen nur die Attribute der Kriterien an die API. Für die Startlösung enthält
  `attributes_to_diversify` die *Distribute*-Attribute und `attributes_to_concentrate` die
  *Cluster*-Attribute.
- **Behobener Fehler aus der Backend-Integration:** `social_weight` war immer 1 und die
  `social_preference`-Priorität immer aktiv, auch ohne Freundschaften oder Konflikte. Das
  Dictionary der Beziehungen hat für jede Person einen (leeren) Eintrag und ist daher nie leer.
  Jetzt wird auf tatsächliche Beziehungen geprüft (`any(relationships.values())`).
- **Neu für alle Aufrufe:** Der Serializer prüft, ob die Teamgrößen zur Anzahl der Studierenden
  passen. Vorher fiel das erst nach dem Aufruf der Algorithmen-API auf.

## Schnittstelle

### `GET /api/v1/courses/{id}/team-generation-options/`

```json
{
  "num_students": 24,
  "attributes": [
    {
      "id": 3,
      "name": "Geschlecht",
      "question": "",
      "value_type": "String",
      "manage_type": "UserManaged",
      "max_selections": 1,
      "options": [
        { "id": 7, "label": "weiblich", "value": "w", "num_students": 6 }
      ]
    }
  ]
}
```

`value_type` ist `"String"` oder `"Number"`, `manage_type` ist `"UserManaged"` oder `"Grade"`.
Geliefert werden nur Attribute mit Antwortoptionen. Attribute vom Typ `TeamTemplateSlug` sind wie bei
der Teambildung selbst ausgeschlossen.

### `POST /api/v1/courses/{id}/generate_teams/`

Neu ist das Feld `criteria`. Die Reihenfolge ist die Priorität, der erste Eintrag ist am wichtigsten:

```json
{
  "min_team_size": 3,
  "max_team_size": 4,
  "total_teams": 7,
  "criteria": [
    { "type": "cluster",    "attribute": 2 },
    { "type": "distribute", "attribute": 1 },
    { "type": "tokenism",   "attribute": 3, "option": 7, "min_count": 2 }
  ]
}
```

| Feld | Pflicht | Bedeutung |
| --- | --- | --- |
| `type` | ja | `"distribute"`, `"cluster"` oder `"tokenism"` |
| `attribute` | ja | Attribut-ID des Kurses |
| `option` | bei `tokenism` | Options-ID der zu schützenden Gruppe |
| `min_count` | bei `tokenism` | Mindestanzahl der Gruppe pro Team, ≥ 2 |

Die Antwort bleibt `{"team_set_id": 12}`. Bei Fehlern kommt `400` mit Serializer-Feldfehlern oder
`{"error": "..."}`.

Die bisherigen Felder (`attribute`, `attributes`, `priorities`, `algorithm_type`) funktionieren
weiter. `criteria` lässt sich aber nicht mit `attribute`, `attributes` oder `priorities` kombinieren,
damit eindeutig ist, was gilt.

## Übersetzung der Kriterien

Das Backend baut aus jedem Kriterium eine Priorität des Priority-Algorithmus
(`algorithms/ai/priority_algorithm/priority/priority.py` im Repository `algorithms`):

| Kriterium | Priorität im Algorithmus |
| --- | --- |
| `distribute` | `{ "priority_type": "diversity", "attribute_id": A, "strategy": "diversify" }` |
| `cluster` | `{ "priority_type": "diversity", "attribute_id": A, "strategy": "concentrate", "max_num_choices": <max_selections des Attributs> }` |
| `tokenism` | `{ "priority_type": "tokenization", "attribute_id": A, "strategy": "diversify", "direction": "min_of", "threshold": <min_count>, "value": <interner Wert der Option> }` |

Die Prioritäten haben genau die Reihenfolge der Lehrkraft. Der Algorithmus verbessert die
Startlösung so, dass höhere Prioritäten vor niedrigeren erfüllt werden.

- **Warum `max_num_choices` = `max_selections`?** Beim Bündeln normiert der Algorithmus die
  Übereinstimmung zweier Personen durch die maximale Anzahl Werte, die eine Person bei diesem
  Attribut haben kann. Das ist genau `max_selections`.
- **Warum `min_of` + `diversify` für Tokenismus?** Diese Kombination bedeutet im Algorithmus
  „0 oder mindestens k Personen mit dem Wert x pro Team“. Das ist genau der Tokenismus-Schutz.

## Validierung

Die Prüfungen laufen zweimal: im Frontend für die direkte Rückmeldung und im Backend zur
Sicherheit, weil man dem Client nie vertrauen darf.

| Prüfung | Frontend | Backend |
| --- | :---: | :---: |
| Kurs hat Studierende | ✅ | ✅ ¹ |
| Teamgröße ist eine ganze Zahl ≥ 2 | ✅ | ✅ |
| Teamgröße ≤ Anzahl der Studierenden | ✅ | ✅ |
| Studierende lassen sich in passende Teams aufteilen | ✅ | ✅ |
| Mindestens ein Kriterium | ✅ | ✅ |
| Jedes Kriterium hat ein Attribut des Kurses | ✅ | ✅ |
| Gleiches Kriterium nicht doppelt | ✅ | ✅ |
| Attribut nicht gleichzeitig *Distribute* und *Cluster* | ✅ | ✅ |
| Tokenismus: Gruppe gewählt und gehört zum Attribut | ✅ | ✅ |
| Tokenismus: `min_count` ≥ 2 | ✅ | ✅ |
| Tokenismus: `min_count` ≤ kleinste Teamgröße | ✅ | ✅ ² |
| Tokenismus: Gruppe hat genug Personen (bei nur einer Person ist Schutz unmöglich) | ✅ | – |
| `criteria` nicht mit `random`, `priorities` oder `attribute(s)` kombiniert | – | ✅ |

¹ Bei 0 Studierenden meldet die Teambildung selbst den Fehler.  
² Das Backend prüft gegen `max_team_size`.

Im Frontend bekommen fehlerhafte Felder einen roten Rahmen und eine Meldung darunter, die ganze
Kriterien-Zeile wird rot umrandet. Nach einem Klick auf „Generate teams“ mit Fehlern erscheinen alle
Meldungen und der Hinweis „Please fix the highlighted settings.“. Es wird nichts abgeschickt.

## Testdaten

Ein Management-Command erzeugt einen Testkurs, mit dem sich jedes Kriterium ausprobieren lässt. Durch
einen festen Zufalls-Seed sind die Daten bei jedem Lauf gleich.

```bash
# im Ordner teamable-backend/src, die Datenbank muss migriert sein
python manage.py create_team_formation_test_course --instructor-email <E-Mail>
```

| Option | Bedeutung |
| --- | --- |
| `--students N` | Anzahl der Studierenden (Standard 24) |
| `--instructor-email X` | Dieser Benutzer wird Lehrkraft im Kurs |
| `--instructor-password P` | Legt den Benutzer an, falls es ihn noch nicht gibt |

Danach im Frontend mit diesem Benutzer anmelden, den Kurs öffnen und unter „Team sets“ auf
„Generate teams“ klicken.

Inhalt bei 24 Studierenden:

| Attribut | Werte (Anzahl) | Gedacht für |
| --- | --- | --- |
| Programming experience (Vorkenntnisse, Number 1–3) | Beginner 9, Intermediate 9, Expert 6 | Distribute |
| Time slot (Zeitfenster) | Monday morning 8, Wednesday afternoon 8, Friday morning 8 | Cluster |
| Gender (Geschlecht) | female 6, male 16, diverse 2 | Tokenism |
| Study program (Studiengang) | MSI 12, BIT 6, WIN 6 | Distribute |

Die Namen sind englisch, wie die übrige Oberfläche.

- Jedes Kriterium hat ein passendes Attribut.
- „weiblich“ (6) und „divers“ (2) sind Minderheiten. In 4er-Teams landen sie ohne Schutz oft allein
  in einem Team, mit Schutz nicht.
- „divers“ hat genau 2 Personen, die Mindestgröße für den Schutz. Mit „At least per team = 3“ zeigt
  das Formular einen Fehler. So lässt sich auch diese Validierung vorführen.
- Die Testdaten liegen bewusst im Backend und nicht als Mock im Frontend. So wird die echte Strecke
  Frontend → Backend → Algorithmus getestet.

## Tests

| Repository | Befehl | Ergebnis |
| --- | --- | --- |
| `teamable-frontend` | `yarn test` | 19 Tests erfolgreich (17 neu, 2 bestehende) |
| `teamable-frontend` | `npx tsc --noEmit` | keine Typfehler |
| `teamable-frontend` | `npx eslint ...` | keine Lint-Fehler in den geänderten Dateien |
| `teamable-frontend` | `yarn build` | Produktions-Build erfolgreich |
| `teamable-backend` | `python manage.py test app` (in `src`) | 36 Tests erfolgreich, mit laufender Algorithmen-API inklusive Integrationstests. Ohne API werden die Integrationstests übersprungen (siehe [Lokale Backend-Tests](../Backend-Integration/TESTS.md)). |

**Prüfung mit dem echten Algorithmus** (ohne Server, über `algorithms/local_run`, siehe
[Lokale Ausführung](LOKALE_AUSFUEHRUNG.md)): Testkurs mit 24 Studierenden, Teamgröße 4.

| Priorität | Kriterium | Ergebnis |
| --- | --- | --- |
| 1 | Tokenism protection: Geschlecht = weiblich (mind. 2) | ✅ Jedes Team hat 0 oder 2 Frauen, keine Frau ist allein. |
| 2 | Cluster: Zeitfenster | ⚠️ Weitgehend: 4 von 6 Teams haben ein einheitliches Zeitfenster, die übrigen 2 bestehen zu 3/4 aus einem Zeitfenster. |
| 3 | Distribute: Vorkenntnisse Programmierung | ✅ Vorkenntnisse sind in jedem Team gemischt. |

Damit ist gezeigt, dass der Algorithmus die erzeugten Prioritäten akzeptiert und die Reihenfolge wirkt.

!!! warning "Noch nicht gemacht"
    Ein manueller Klicktest der Oberfläche im Browser gegen ein laufendes Backend fehlt, weil die
    lokale Backend-Datenbank nicht migriert war. Vor dem Merge sollte jemand den Dialog einmal mit den
    [Testdaten](#testdaten) durchklicken.

## Einschränkungen und nächste Schritte

- **Keine dauerhafte Speicherung:** Die Einstellungen bleiben nur erhalten, solange die Seite offen
  ist. Ein nächster Schritt wäre ein eigenes Modell `TeamFormationSettings` pro Kurs oder das
  Speichern der Einstellungen am `TeamSet` (Nachvollziehbarkeit).
- **Name des TeamSets:** Er enthält nur den Algorithmus („Team Set 3 (priority)“), nicht die Kriterien.
- **Freundschaften/Konflikte** sind noch kein eigenes Kriterium im Formular. Ein vierter Typ
  `social` ließe sich ergänzen, die Übersetzung nach `social_preference` gibt es im Backend bereits.
- **Keine Garantie:** Der Algorithmus optimiert heuristisch und erfüllt die Prioritäten nicht immer
  zu 100 %. Niedrig priorisierte Kriterien können teilweise verletzt werden (siehe Cluster im
  [Test](#tests)). Das ist gewolltes Verhalten der Priorisierung.
- **Keine freien Min/Max-Werte** im Formular. Wer das braucht, kann das Backend weiterhin direkt mit
  `min_team_size`, `max_team_size` und `total_teams` aufrufen.
- **Ungenutzte Dateien:** `GradeSourceAttributeSelector` und `use-grade-attributes` (siehe
  [Änderungen](#repository-teamable-frontend)).
