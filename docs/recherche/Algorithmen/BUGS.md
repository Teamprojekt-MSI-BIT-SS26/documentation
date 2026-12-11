# Offene Bugs: Was behoben werden muss, damit alles aus den Papern funktioniert

!!! note "Code-Verweise"
    Pfadangaben wie `algorithms/ai/priority_algorithm/scoring.py:38-50` beziehen sich auf das Repo **Teamable-Analytics/algorithms** (Stand: Commit `e731bd7`).
    Ausnahme: Die Abschnitte **Status** beziehen sich auf unser Repo [Teamprojekt-MSI-BIT-SS26/algorithms](https://github.com/Teamprojekt-MSI-BIT-SS26/algorithms) (Branch `75-technical-task-51-fix-algorithm-bugs-5-6-and-8`).

Gefunden durch Lesen des Codes, nicht durch Ausführen. Stand: 20.10.2026.
Aktualisiert am 11.12.2026 (TT 5.1): Status-Spalte ergänzt; Bugs 5, 6 und 8 per Testlauf reproduziert und behoben.
Welche Paper-Vorgabe jeweils betroffen ist, steht in [PAPER_UMSETZUNG.md](PAPER_UMSETZUNG.md).

## Übersicht

| # | Bug | Folge | Dringlichkeit | Status |
|---|---|---|---|---|
| 1 | API und CLI lesen jede Priorität als Tokenism-Priorität ein | Diversitäts-, Projekt- und Social-Prioritäten führen zu einem Fehler | 🔴 hoch | ✅ behoben (algorithms PR #1) |
| 2 | Die Validierung löscht `priority_type` aus den Request-Daten | Verhindert, dass Bug 1 allein behoben werden kann; außerdem fehlt der Typ in den API-Logs | 🔴 hoch | ✅ behoben (algorithms PR #1) |
| 3 | Schema und Klasse von `RequirementPriority` passen nicht zusammen; `criteria` lässt sich über die API nirgends setzen | Projekt-Anforderungs-Prioritäten lassen sich nicht erzeugen; über die API gilt immer „eine Person reicht“ | 🔴 hoch | ✅ behoben (algorithms PR #1) |
| 4 | Das Schema von `DiversityPriority` erlaubt `max_num_choices` nicht | Merkmale konzentrieren (z. B. Zeitfenster) ist über die API unmöglich | 🔴 hoch | ✅ behoben (algorithms PR #1) |
| 5 | Enum-Werte werden beim Einlesen nicht umgewandelt | Projekt-Präferenzen verhalten sich falsch | 🟠 mittel | ✅ behoben (TT 5.1) |
| 6 | Freund/Feind-Schalter werden ignoriert | Die Dashboard-Option aus Paper 1 hat keine Wirkung | 🟠 mittel | ✅ behoben (TT 5.1) |
| 7 | Zwei Methoden im Validator sind doppelt definiert | Zwei Prüfungen finden nie statt | 🟠 mittel | offen (Backlog) |
| 8 | Die Gewichte wirken beim Priority-Algorithmus nur auf die Startlösung | Ohne passende Priorität gehen z. B. erfüllte Projektwünsche beim Hill Climbing wieder verloren | 🟠 mittel | ✅ behoben (TT 5.1) |
| 9 | Fehlende Antworten zählen als eigene Kategorie | Diversitätswerte sind leicht verfälscht | 🟡 niedrig | offen (Backlog) |

Die Bugs 1 bis 5 betreffen dasselbe Thema (Prioritäten einlesen) und sollten zusammen behoben werden.

**Betroffen ist nur `algorithm_type: "priority"`.** Bei `weight`, `social` und `random` laufen die Codestellen der Bugs 1 bis 5 nicht.

---

## 1. API und CLI lesen jede Priorität als Tokenism-Priorität ein 🔴

**Wo:** `algorithms/ai/interfaces/algorithm_options.py:166-175`

`PriorityAlgorithmOptions.parse_json` erzeugt für jede Priorität ein `TokenizationPriority`-Objekt, egal welcher `priority_type` gesendet wurde.

| Gesendeter Typ | Ergebnis |
|---|---|
| `tokenization` | ✅ funktioniert |
| `diversity` | `direction` fehlt → `TokenizationConstraintDirection(None)` → `ValueError` |
| `project_requirement`, `project_preference`, `social_preference` | `strategy` fehlt → `DiversifyType(None)` → `ValueError` |

Über die API ergibt das Status 500. Betroffen ist auch die CLI (`runs/cli.py:52`), weil sie dieselbe Methode aufruft.

## 2. Die Validierung löscht `priority_type` aus den Request-Daten 🔴

**Wo:** `algorithms/ai/interfaces/algorithm_options.py:224`

`validate_priority` ruft `priority_data.pop("priority_type")` auf und verändert dabei das Original-Dict. Der Data Loader kopiert die Daten nur flach (`algorithms/api/utils/generate_teams_data_loader.py:42`), die Prioritäts-Dicts sind also dieselben Objekte.

**Zusammenhang mit Bug 1:** Im Moment fällt das kaum auf, weil `parse_json` den Typ sowieso ignoriert. Wird aber nur Bug 1 behoben, findet `parse_json` keinen `priority_type` mehr und bricht bei **jeder** Priorität ab, auch bei `tokenization`. Beide Bugs müssen also zusammen behoben werden.

**Schon jetzt sichtbare Folge:** Die API protokolliert die Anfrage erst nach dem Einlesen (`algorithms/api/views/generate_teams.py:30-37`), und zwar mit denselben Dict-Objekten. In den gespeicherten Logs fehlt deshalb bei jeder Priorität der `priority_type`.

Die CLI ist nicht betroffen, weil sie den Validator nicht aufruft.

## 3. Schema und Klasse von `RequirementPriority` passen nicht zusammen 🔴

**Wo:** `algorithms/ai/priority_algorithm/priority/priority.py:197-222`

Das Schema verlangt ein **Pflichtfeld** `criteria`, die Klasse hat aber keine Felder und nur den leeren Konstruktor `RequirementPriority()`:

| Anfrage | Ergebnis |
|---|---|
| ohne `criteria` | ❌ Der Validator lehnt ab (Status 400) |
| mit `criteria` | ✅ Der Validator lässt sie durch, dann `TypeError: unexpected keyword argument 'criteria'` |

Keine Anfrage erfüllt beide Stellen gleichzeitig. Im Moment verdeckt Bug 1 dieses Problem.

**Zusätzlich lässt sich `criteria` über die API auch nicht pro Anforderung setzen:** `ProjectRequirement` hat zwar ein Feld `criteria` (`algorithms/dataclasses/project/dataclass.py:19`). Das Anforderungs-Schema im Validator kennt aber nur `attribute`, `operator` und `value` (`algorithms/api/validators/generate_teams_validator.py:281-289`), und der Serializer liest auch nur diese drei Felder (`algorithms/dataclasses/project/serializer.py:22-26`).

Über die API gilt deshalb immer `someone_meets_requirement` (eine Person im Team reicht). Für die Paper-Ergebnisse genügt das, weil *Project Coverage* in Paper 2 genau diese Regel verwendet. Die Varianten „alle“ (`everyone_meets_requirement`) und „n Personen“ (`some_number_of_members_meet_requirement`) sind aber nicht erreichbar.

## 4. Das Schema von `DiversityPriority` erlaubt `max_num_choices` nicht 🔴

**Wo:** Schema in `algorithms/ai/priority_algorithm/priority/priority.py:186-194`, Prüfung in `algorithms/ai/priority_algorithm/priority/priority.py:147-152`

Für `strategy: "concentrate"` verlangt die Klasse das Feld `max_num_choices` und bricht ohne dieses Feld mit einem `ValueError` ab. Das Schema kennt aber nur `attribute_id` und `strategy` und lehnt alle anderen Felder ab.

| Anfrage | Ergebnis |
|---|---|
| `concentrate` ohne `max_num_choices` | Validator ✅, dann `ValueError` in der Klasse |
| `concentrate` mit `max_num_choices` | ❌ Der Validator lehnt ab (Status 400) |

Merkmale konzentrieren, z. B. Studierende mit gemeinsamen Zeitfenstern zusammenlegen, ist über die API deshalb nicht möglich. Paper 2 verwendet genau das in Szenario 2 und 3 sowie bei beiden echten Kursen. `diversify` funktioniert, sobald Bug 1 behoben ist.

## 5. Enum-Werte werden beim Einlesen nicht umgewandelt 🟠

**Wo:** `algorithms/ai/priority_algorithm/priority/priority.py:141-145` und `algorithms/ai/priority_algorithm/priority/priority.py:226-245`

Die JSON-Daten enthalten Strings (`"diversify"`, `"exclude"`). Die Klassen vergleichen aber mit Enums. Ein Beispiel: `"exclude" == PreferenceDirection.EXCLUDE` ergibt `False` (`algorithms/ai/priority_algorithm/priority/priority.py:241`). Ein „Exclude“ würde deshalb stillschweigend wie „Include“ behandelt.

**Status: ✅ behoben (TT 5.1).** Über die API war der Fehler schon mit Bug 1 verschwunden, weil die neuen `parse_json`-Methoden die Strings in Enums umwandeln. Wer eine Priorität direkt im Code erzeugt (z. B. Benchmarks oder Skripte), konnte aber weiterhin Strings übergeben. Im Testlauf lieferte `ProjectPreferencePriority(direction="exclude")` für eine Person in ihrem Wunschprojekt die Zufriedenheit 1,0 statt 0,0.

- Die `validate()`-Methoden der Prioritäten wandeln `strategy` und `direction` jetzt selbst in Enums um (`_to_enum`, `algorithms/ai/priority_algorithm/priority/priority.py:28`). Unbekannte Werte führen zu einem `ValueError`. Dasselbe gilt für `friend_behaviour` und `enemy_behaviour` in `WeightAlgorithmOptions` (`algorithms/ai/interfaces/algorithm_options.py:75-76`).
- Beim Fix aufgefallen: Hatte eine Person mehr Wünsche als `max_project_preferences`, konnte die Zufriedenheit unter 0 fallen (bei „exclude“ über 1). Jetzt zählen nur die ersten `max_project_preferences` Wünsche. Außerdem muss `max_project_preferences` größer als 0 sein, sonst wird durch 0 geteilt; das Schema lehnt 0 ab (Status 400).
- Tests: `TestPriorityEnumConversion` in `tests/test_api/test_ai/test_priority_algorithm/test_priority/test_priority.py`

## 6. Freund/Feind-Schalter werden ignoriert 🟠

**Wo:** `algorithms/ai/interfaces/algorithm_options.py:69-70`, weitergereicht in `algorithms/ai/priority_algorithm/priority_algorithm.py:149-150` und `algorithms/ai/social_algorithm/social_algorithm.py:272-273`

`friend_behaviour` und `enemy_behaviour` (`enforce`, `invert`, `ignore`) werden eingelesen und weitergegeben, aber kein Algorithmus liest sie aus. Die Schalter aus dem Dashboard in Paper 1 haben daher keine Wirkung.

**Status: ✅ behoben (TT 5.1).** Im Testlauf bestätigt: Mit den Beispieldaten (`local_run/sample_data/payload_priority_15_students.json`) lieferten `enforce`, `invert` und `ignore` beim Social- und beim Priority-Algorithmus genau dieselben Teams.

Alle Algorithmen lesen die Beziehungen aus `Student.relationships`. Statt jeden Algorithmus einzeln anzupassen, gibt der `AlgorithmRunner` ihnen Studierende, deren Beziehungen die Schalter schon berücksichtigen (`algorithms/ai/relationship_behaviour.py`, aufgerufen in `algorithms/ai/algorithm_runner.py:59`). Laut Paper 1 (3.1.2) können die Wünsche beachtet, umgekehrt oder ignoriert werden:

| Schalter | Freund | Feind |
|---|---|---|
| `enforce` (Standard) | zählt als Freund (gleiches Team) | zählt als Feind (anderes Team) |
| `invert` | zählt als Feind | zählt als Freund |
| `ignore` | zählt nicht | zählt nicht |

- Die Studierenden aus dem Request bleiben unverändert. Der Algorithmus arbeitet auf Kopien, und das Ergebnis enthält wieder die Originale mit den gesendeten Beziehungen.
- Mit `enforce` für beide Schalter (Standard) wird nichts kopiert; das Verhalten ist wie vorher.
- Weil das im Runner passiert, gilt es für API, CLI und `local_run`.
- Ergebnis mit den Beispieldaten (Freundschaften, die im selben Team landen, von 8): Social-Algorithmus `enforce` 8, `invert` 0, `ignore` 0; Priority-Algorithmus 8, 0, 2.
- Tests: `tests/test_api/test_ai/test_relationship_behaviour.py`

**Einschränkung beim Weight-Algorithmus (kein Teil von Bug 6):** Der Weight-Algorithmus setzt Freunde auch mit `enforce` und `social_weight: 1` nicht zusammen (Beispieldaten: 0 von 8). Vermutliche Ursache: Er füllt die Teams reihum, und für ein leeres Team haben alle Studierenden denselben Nutzen. Er nimmt dann die nächste Person in der Liste, sodass befreundete Personen, die in der Liste aufeinander folgen, in verschiedenen Teams landen. Für Freund/Feind-Wünsche (US 5.2) sollte deshalb der Priority-Algorithmus verwendet werden; er ist im Backend der Standard.

## 7. Zwei Methoden im Validator sind doppelt definiert 🟠

**Wo:** `algorithms/api/validators/generate_teams_validator.py`

In Python ersetzt eine zweite Methode mit demselben Namen die erste. Die erste Definition wird nie ausgeführt.

| Methode | Erste Definition (wird nie ausgeführt) | Zweite Definition (gilt) | Fehlende Prüfung |
|---|---|---|---|
| `_validate_student_attributes` | `algorithms/api/validators/generate_teams_validator.py:100-130` | `algorithms/api/validators/generate_teams_validator.py:193-210` | Ob die Merkmals-Schlüssel Zahlen und eindeutig sind und ob die Merkmale existieren |
| `_validate_student_relationships` | `algorithms/api/validators/generate_teams_validator.py:132-152` | `algorithms/api/validators/generate_teams_validator.py:212-228` | Ob die Beziehungs-Schlüssel eindeutig sind |

`_validate_student_ids_unique`, `_validate_student_project_preferences_exist` und `_validate_student_project_preferences` sind ebenfalls doppelt vorhanden, aber beide Versionen sind identisch.

Ob die Prüfung „Merkmal existiert“ überhaupt gewollt ist, ist offen. Sie verlangt, dass jedes Merkmal einer Person auch in einer Projektanforderung vorkommt. Geschlecht ohne passende Anforderung wäre dann nicht erlaubt. Vermutlich wurde die Methode deshalb ersetzt.

## 8. Die Gewichte wirken beim Priority-Algorithmus nur auf die Startlösung 🟠

**Wo:** `algorithms/ai/priority_algorithm/priority_algorithm.py:50-56` (Startlösung), `algorithms/ai/priority_algorithm/priority_algorithm.py:85-93` (Auswahl), `algorithms/ai/priority_algorithm/custom_dataclasses.py:40-59` (Score)

`PriorityAlgorithmOptions` erbt alle Optionen von `WeightAlgorithmOptions`, z. B. `preference_weight`. Diese Gewichte werden aber nur einmal verwendet, um mit dem Weight-Algorithmus die Startlösung zu erzeugen. Beim Hill Climbing zählen **nur** die `priorities`.

- **Ohne Prioritäten** (`priorities: []`) hat jede Variante den Score 0. Beim Sortieren kommen die neuen Varianten bei gleichem Score vor die alten. Bis zu 1500 Runden lang wird also zufällig getauscht, und die gute Startlösung geht verloren.
- **Mit anderen Prioritäten** passiert dasselbe bei allen Tauschen, die diese Prioritäten nicht verändern. Projektwünsche können sich dabei unbemerkt verschlechtern.

Das ist aus dem Code abgeleitet und noch nicht durch einen Testlauf bestätigt.

**Status: ✅ behoben (TT 5.1).** Im Testlauf bestätigt: Beispieldaten mit `priorities: []` und `preference_weight: 1`. Die Startlösung erreicht einen Präferenzwert von 42 (Summe über alle Studierenden: 3 Punkte für den 1. Wunsch, 2 für den 2., 1 für den 3.), das Ergebnis nach dem Hill Climbing nur noch 21 bis 29 (drei Seeds).

Beim Sortieren zählen weiterhin zuerst die Prioritäten. Haben zwei Team-Sets denselben Prioritäten-Score, entscheidet jetzt ein zweiter Score aus den Gewichten (`PriorityAlgorithm._sort_key`, `algorithms/ai/priority_algorithm/priority_algorithm.py:109`). Dafür werden die Gewichte in die Prioritäten übersetzt, die dasselbe messen (`weighted_priorities_from_weights`, `algorithms/ai/priority_algorithm/priority_algorithm.py:182`):

| Gewicht | gemessen mit |
|---|---|
| `preference_weight` | `ProjectPreferencePriority` (`include`) |
| `requirement_weight` | `RequirementPriority` |
| `social_weight` | `SocialPreferencePriority`; die maximale Zahl an Freunden und Feinden wird aus den Daten bestimmt |
| `diversity_weight` | `DiversityPriority` für jedes Merkmal aus `attributes_to_diversify` (`diversify`) und `attributes_to_concentrate` (`concentrate`) |

- Die Prioritäten bleiben immer wichtiger als die Gewichte.
- Gewichte von 0 (Standard) fügen nichts hinzu; dann ist das Verhalten wie vorher.
- Ergebnis nach dem Fix: Präferenzwert 42 bei allen drei Seeds.
- Rechenzeit: Mit `social_weight` und `diversity_weight` (wie im Backend) bei 15 Studierenden und 1500 Runden etwa 20 % länger (3,6 s → 4,3 s). Die Grenze von 30 Sekunden (`MAX_TIME`) gilt weiterhin.
- Tests: `TestPriorityAlgorithmWeights` in `tests/test_api/test_ai/test_priority_algorithm/test_priority_algorithm.py`

## 9. Fehlende Antworten zählen als eigene Kategorie 🟡

**Wo:** `algorithms/ai/weight_algorithm/utility/diversity_utility.py:45` (laut Kommentar im Code so gewollt)

Studierende ohne Antwort (`-1`) werden wie eine eigene Merkmalsausprägung gezählt. Dadurch wirken Teams diverser, als sie sind.

---

## Kein Bug, aber auffällig

- **Robinhood-Mutation** (`algorithms/ai/priority_algorithm/mutations/robinhood.py:117-151`): Findet sie keine Verbesserung, gibt sie den zuletzt ausprobierten Zustand zurück statt des Ausgangszustands. Das Ergebnis wird dadurch nicht schlechter, weil das beste Team-Set ohnehin erhalten bleibt. Es kostet aber Rechenzeit. Diese Mutation steht nicht im Paper und ist standardmäßig nicht aktiv.
- **Score-Cache** (`algorithms/ai/priority_algorithm/custom_dataclasses.py:43`): `if self.score:` behandelt einen berechneten Score von 0 wie „noch nicht berechnet“. Ein Score von 0 wird deshalb jedes Mal neu berechnet. Das Ergebnis bleibt richtig, es kostet nur Rechenzeit. **Achtung:** Nicht einfach auf `is not None` umstellen. `LocalMaxMutation.mutate_one` ändert Team-Sets direkt, statt sie zu kopieren, und `test_local_max__improves_team_based_on_priority` verlässt sich darauf, dass ein Score von 0 neu berechnet wird (in TT 5.1 ausprobiert und zurückgenommen).
- **Wenige Tests:** Für `parse_json` gibt es seit TT 5.1 einen Test (Projekt-Präferenz mit `exclude`), für `validate_priority` weiterhin keinen.
