# Projektwünsche und Freunde/Konflikte in der Teambildung einstellen

**Epic:** Epic 2 – Teams automatisch bilden  
**User Story 5.2:** Als Lehrkraft möchte ich in Teamable festlegen, wie Projektwünsche und Angaben zu Freunden und Konflikten berücksichtigt werden, damit die Teams zu meinem Kurs passen.  
**Baut auf:** [Teamgröße und Kriterien](TEAMBILDUNG_EINSTELLUNGEN.md) (US 4.2) und den Bugfixes 5, 6 und 8 aus TT 5.1 ([Offene Bugs](../../recherche/Algorithmen/BUGS.md))

Der Code liegt in drei Repositories, jeweils auf eigenem Branch:

| Repository | Branch | Inhalt |
| --- | --- | --- |
| [teamable-frontend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-frontend) | `80-us-52-configure-project-preferences-and-friendconflict-behaviour-in-the-ui` | Einstellungsdialog |
| [teamable-backend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-backend) | `80-us-52-configure-project-preferences-and-friendconflict-behaviour-in-the-ui` | Übersetzung in Prioritäten, Projekte, Testdaten |
| [algorithms](https://github.com/Teamprojekt-MSI-BIT-SS26/algorithms) | `75-technical-task-51-fix-algorithm-bugs-5-6-and-8` | Bugfixes, die diese Story braucht (TT 5.1) |

!!! warning "Abhängigkeit"
    Die Freund/Konflikt-Schalter wirken erst mit dem Fix von Bug 6 im Repository `algorithms`.
    Ohne ihn nimmt die Algorithmen-API `invert` und `ignore` zwar an, wertet sie aber nicht aus.

## Ergebnis

Im Dialog „Team formation settings“ gibt es zwei neue Kriterien. Sie lassen sich wie die
bisherigen Kriterien in die priorisierte Liste aufnehmen und sortieren.

| Akzeptanzkriterium | Umsetzung |
| --- | --- |
| Bedienbar | **Project preferences:** Studierende kommen in ein Team mit einem Projekt, das weit oben auf ihrer Liste steht. **Friends & conflicts:** Für Freunde und Konflikte lässt sich getrennt *enforce*, *invert* oder *ignore* wählen. Die Gewichtung ergibt sich aus der Position in der Liste. |
| Weitergegeben | Das Backend übersetzt beide Kriterien in Prioritäten und Optionen des Priority-Algorithmus (siehe [Übersetzung](#ubersetzung)). Abgesichert durch Backend-Tests mit gemockter API. |
| Wirksam | Testlauf mit den Testdaten über den echten Algorithmus: Mit *enforce* landen alle Freundespaare im selben Team, mit *invert* keines (siehe [Testlauf](#testlauf)). |
| Verständlich | Jedes Kriterium und jede Auswahl hat einen kurzen Erklärtext im Dialog. |
| Fallback | Fehlen Projekte, Projektwünsche oder Angaben zu Freunden und Konflikten, ist der Button deaktiviert und eine Meldung erklärt, warum. Die Teambildung funktioniert mit den übrigen Einstellungen weiter. |

## Leitfragen

### Welche Einstellungen gab es schon, welche fehlten?

| Einstellung | Vorher | Jetzt |
| --- | --- | --- |
| Teamgröße, *Distribute*, *Cluster*, *Tokenism protection* | im Dialog (US 4.2) | unverändert |
| Projektwünsche | fehlte überall: kein Projektmodell im Backend, `max_project_preferences` fest auf 0 | Kriterium *Project preferences* |
| Freunde/Konflikte | nur indirekt: Das Backend nahm Beziehungen ohne Kriterien automatisch als Priorität, mit Kriterien nur in die Startlösung | Kriterium *Friends & conflicts* mit den Schaltern aus Paper 1 |
| Gewichte (`preference_weight` usw.) | im Algorithmus vorhanden, nicht im Dialog | bewusst nicht als Zahl (siehe [E2](#e2-gewichtung-uber-die-position-nicht-uber-zahlen)) |

Das Dashboard aus Paper 1 hatte Gewichte für soziale Präferenzen, Projektwünsche, Anforderungen
und Diversität sowie die Freund/Feind-Schalter. Die Schalter sind jetzt vorhanden, die Gewichte
werden über die Reihenfolge abgebildet.

### Wie erklären wir die Optionen?

Die Optionen heißen nach ihrer Wirkung. Der Fachbegriff steht in Klammern, damit die Verbindung
zu Paper 1 und zur API erkennbar bleibt. Unter jeder Auswahl steht ein Satz, was passiert:

| Auswahl | Freunde | Konflikte |
| --- | --- | --- |
| *enforce* (Standard) | **Keep together:** Friends are put into the same team. | **Keep apart:** Students in conflict are put into different teams. |
| *invert* | **Separate:** Friends are put into different teams, e.g. so that students meet new people. | **Put together:** Students in conflict are put into the same team, e.g. to practise resolving conflicts. |
| *ignore* | Friendships do not count. | Conflicts do not count. |

Zu den Projektwünschen zeigt der Dialog, wie viele Studierende gewählt haben, die Projekte mit
Teamzahl und Anzahl Erstwünsche und ob alle Projektplätze ein Team bekommen.

### Was passiert ohne Daten?

- Die Buttons „+ Project preferences“ und „+ Friends & conflicts“ sind deaktiviert.
- Unter den Buttons steht, was fehlt, z. B. „This course has no projects yet, so project
  preferences cannot be used.“, und dass die Teambildung mit den übrigen Einstellungen weiter
  funktioniert.
- Das Backend lehnt die Kriterien ohne Daten mit Status 400 und einer verständlichen Meldung ab,
  falls sie trotzdem gesendet werden.

## Entscheidungen

### E1: Woher kommen Projekte und Projektwünsche?

**Entscheidung:** Aus den vorhandenen Modellen des ursprünglichen Teamable-Designs, ohne Migration.

- Das Backend hatte bisher kein Projektmodell. Wie Projektwünsche und Beziehungen künftig erhoben
  werden, entscheidet [Spike 5](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/81).
- Bis dahin werden die ungenutzten Modelle verwendet: Ein `TeamSetTemplate` ist die Menge der
  Projekte, jedes `TeamTemplate` ein Projekt (`number_of_teams` = wie viele Teams es bearbeiten
  können). Ein Attribut vom Typ `TeamTemplateSlug` mit `team_set_template` enthält die Wünsche:
  Antwortoption = Projekt (Wert = Slug, Label = Projektname), `max_selections` = Anzahl Wünsche,
  Reihenfolge der Antworten einer Person = Rangfolge.
- Ändert Spike 5 die Datenquelle, muss nur `app/services/project_preferences.py` angepasst werden.

### E2: Gewichtung über die Position, nicht über Zahlen

**Entscheidung:** Projektwünsche und Freunde/Konflikte sind Kriterien in derselben sortierbaren
Liste. Die Position ist die Gewichtung.

- Wie in US 4.2 ([Q4](TEAMBILDUNG_EINSTELLUNGEN.md)): Der Priority-Algorithmus arbeitet mit einer
  Rangfolge. Zahlengewichte würden eine Genauigkeit vorgeben, die er nicht hat.
- Der Erklärtext sagt es direkt: „The higher this criterion is in the list, the more the
  preferences count.“
- Intern setzt das Backend zusätzlich `preference_weight` bzw. `social_weight` auf 1, damit die
  Startlösung und seit dem Fix von Bug 8 auch Gleichstände beim Hill Climbing die Wünsche
  berücksichtigen.

### E3: Welche Projekte bekommen ein Team?

| Fall | Verhalten |
| --- | --- |
| Projektplätze = Teams | Jedes Projekt bekommt so viele Teams, wie es Plätze hat. |
| Mehr Projektplätze als Teams | Die gefragtesten Projekte bekommen die Teams. Jedes weitere Team eines Projekts zählt nur die Hälfte, ein Drittel usw. seiner Nachfrage (wie beim D'Hondt-Verfahren). Der Dialog weist darauf hin. Wünsche für Projekte ohne Team fallen weg. |
| Weniger Projektplätze als Teams | Ungültig, im Dialog und im Backend: „The projects offer only 8 team places, but 12 teams are formed. Choose a larger team size.“ |

Nachfrage: Ein Erstwunsch zählt so viele Punkte, wie man Projekte wählen kann, ein Zweitwunsch
einen weniger usw. So bewertet auch der Algorithmus.

### E4: Freunde und Konflikte getrennt einstellbar

Paper 1 hat zwei Schalter, die API auch (`friend_behaviour`, `enemy_behaviour`). Beides in einem
Kriterium zu bündeln hält die Liste kurz, getrennte Auswahlfelder erlauben trotzdem z. B.
„Freunde trennen, Konflikte weiterhin auseinander“. Sind beide auf *ignore*, fügt das Backend
keine Priorität hinzu. Der Dialog weist darauf hin, dass das Kriterium dann keine Wirkung hat.

## Übersetzung

| Kriterium | Priorität | Weitere Optionen |
| --- | --- | --- |
| `{"type": "project_preferences"}` | `project_preference`, `direction: include`, `max_project_preferences` = Anzahl Wünsche | `preference_weight: 1`, `initial_teams` mit `project_id` und Projektnamen, `project_preferences` je Person |
| `{"type": "social", "friend_behaviour": …, "enemy_behaviour": …}` | `social_preference`; `max_num_friends`/`max_num_enemies` so gezählt, wie der Algorithmus die Beziehungen nach den Schaltern sieht | `friend_behaviour`, `enemy_behaviour` |

Ohne das Kriterium *Friends & conflicts* bleibt alles wie in US 4.2: Vorhandene Beziehungen
fließen mit *enforce* in die Startlösung ein.

## Schnittstelle

`GET /api/v1/courses/{id}/team-generation-options/` liefert zusätzlich:

```json
{
  "project_preferences": {
    "max_choices": 3,
    "num_students": 24,
    "num_team_slots": 8,
    "projects": [
      { "id": 5, "name": "Web app", "number_of_teams": 2, "num_first_choices": 9 }
    ]
  },
  "relationships": { "num_friends": 12, "num_conflicts": 6, "num_students": 18 }
}
```

`project_preferences` ist `null`, wenn der Kurs keine Projekte hat. In `relationships` zählt eine
gegenseitige Freundschaft doppelt (jede Person nennt die andere).

`POST /api/v1/courses/{id}/generate_teams/` nimmt die neuen Kriterien an, ohne `attribute`:

```json
"criteria": [
  { "type": "social", "friend_behaviour": "enforce", "enemy_behaviour": "invert" },
  { "type": "project_preferences" },
  { "type": "distribute", "attribute": 1 }
]
```

Neue Prüfungen (Frontend und Backend): jedes der beiden Kriterien höchstens einmal, keine
Attribut-Angabe bei ihnen, Daten vorhanden, genug Projektplätze für die Teams.

## Änderungen

### teamable-backend

| Datei | Änderung |
| --- | --- |
| `src/app/services/project_preferences.py` | neu: Projekte und Wünsche eines Kurses lesen (E1), Projekte den Teams zuordnen (E3) |
| `src/app/services/team_generation.py` | neue Kriterientypen, Übersetzung, Projektteams und Wünsche im Payload |
| `src/app/serializers/team_generation.py` | Kriterien ohne Attribut, Schalter, Prüfungen, neue Felder im Options-Endpunkt |
| `src/app/management/commands/create_team_formation_test_course.py` | Testkurs mit Projekten, Wünschen, Freundes- und Konfliktpaaren |
| `src/app/tests/test_project_and_social_criteria.py` | neu: 24 Tests |
| `src/app/tests/test_team_formation_settings.py` | an das neue Testdaten-Attribut angepasst |
| `docs/team_generation.md` | Abschnitt zu den neuen Kriterien |

### teamable-frontend

| Datei | Änderung |
| --- | --- |
| `src/_temp_types/teamGeneration.ts` | neue Kriterientypen, Schalter, Felder des Options-Endpunkts |
| `src/lib/team-formation.ts` | Prüfungen, Request, Hinweise zu Projektplätzen und fehlenden Daten |
| `src/app/(app)/course/[courseId]/components/TeamFormationSettingsDialog.tsx` | neue Kriterien mit Erklärtexten, Auswahl für Freunde und Konflikte, Projektübersicht, Hinweise bei fehlenden Daten |
| `test/team-formation.test.ts` | 7 neue Tests |

## Testdaten

Der Testkurs aus US 4.2 enthält jetzt auch Projekte und Beziehungen:

```bash
# in teamable-backend/src
python manage.py create_team_formation_test_course --instructor-email <email>
```

| Inhalt (24 Studierende) | Werte |
| --- | --- |
| Projekte | Web app (2 Teams), Data analysis (2), Mobile app (1), Game (1), Chatbot (2), also 8 Teamplätze |
| Projektwünsche | Jede Person hat 3 verschiedene Projekte gewählt, beliebte Projekte häufiger zuerst |
| Freunde | 6 gegenseitige Paare |
| Konflikte | 3 gegenseitige Paare |

Mit Teamgröße 4 (6 Teams) bleiben 2 Projektplätze frei, mit Teamgröße 3 (8 Teams) sind alle
belegt, mit Teamgröße 2 (12 Teams) zeigt der Dialog den Fehler zu wenigen Projektplätzen. Die
bisherigen Attribute bleiben unverändert, weil Projekte und Beziehungen eigene Seeds haben.

## Testlauf

Das Backend hat die Anfragen aus dem Testkurs gebaut (24 Studierende, Teamgröße 4, 6 Teams). Der
echte Priority-Algorithmus hat sie über `algorithms/local_run` auf dem TT-5.1-Branch verarbeitet,
mit drei Seeds.

| Einstellung | Freundespaare im selben Team | Konfliktpaare im selben Team |
| --- | --- | --- |
| Friends *enforce*, Conflicts *enforce* | 6, 6, 6 von 6 | 0, 0, 0 von 3 |
| Friends *invert*, Conflicts *invert* | 0, 0, 0 von 6 | 3, 3, 3 von 3 |
| beide *ignore* | 1, 0, 0 von 6 | 0, 0, 1 von 3 |

| Reihenfolge | Erstwunsch erfüllt | einer der 3 Wünsche erfüllt |
| --- | --- | --- |
| 1. Project preferences, 2. Cluster time slot, 3. Distribute experience | 20, 21, 22 von 24 | 24, 23, 24 von 24 |
| 1. Cluster time slot, 2. Distribute experience, 3. Project preferences | 14, 14, 18 von 24 | 21, 20, 24 von 24 |

Die Schalter verändern das Ergebnis wie erwartet. Die Position in der Liste wirkt als Gewichtung.

| Repository | Befehl | Ergebnis |
| --- | --- | --- |
| teamable-backend | `python manage.py test app.tests app.test_course_views` (in `src`) | 56 Tests, alle bestanden (Integrationstest ohne laufende API übersprungen) |
| teamable-backend | `black . --check` | keine Abweichungen |
| teamable-frontend | `yarn test` | 28 Tests bestanden (7 neu) |
| teamable-frontend | `npx tsc --noEmit`, `npx eslint` (geänderte Dateien), `next build` | ohne Fehler |

!!! warning "Noch offen"
    Ein manueller Klicktest des Dialogs im Browser gegen ein laufendes Backend mit dem Testkurs
    steht noch aus.

## Grenzen und nächste Schritte

- **Datenquelle:** Projekte, Wünsche und Beziehungen gibt es bisher nur in den Testdaten. Wie sie
  im echten Betrieb erhoben werden, klärt Spike 5.
- **Rangfolge:** Die Reihenfolge der Antworten (nach `id`) ist die Rangfolge. Ein eigenes Feld für
  den Rang wäre robuster, braucht aber eine Migration.
- **Projektgrößen:** `min_people`/`max_people` eines `TeamTemplate` werden nicht beachtet, es gilt
  die Teamgröße aus dem Dialog.
- **Nur Priority-Algorithmus:** Mit Kriterien wird immer der Priority-Algorithmus verwendet. Der
  Weight-Algorithmus setzt Freunde nicht zuverlässig zusammen (siehe Hinweis zu Bug 6 in
  [Offene Bugs](../../recherche/Algorithmen/BUGS.md)).
- **Keine Garantie:** Der Algorithmus optimiert heuristisch. Niedriger priorisierte Kriterien
  können verletzt werden; siehe die Projektwünsche an dritter Stelle im Testlauf.
