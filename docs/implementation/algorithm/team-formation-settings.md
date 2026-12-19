# Setting Team Size and Criteria for Team Formation

!!! info "Last checked: 2026-12-02"
    Checked against: branch `feature/team-formation-settings`. Update this date whenever you check the page against the current code or setup ([rules](../../process/documentation-rules.md#last-checked-note)).

**Epic:** Epic 2 – Automate Team Generation  
**User story:** As an instructor, I want to set the team size and the criteria for team formation so that the teams fit my course and my teaching goals.

The code is on the branch `feature/team-formation-settings` in two repositories:

- [teamable-frontend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-frontend): settings dialog, for `main` (the current `main` with the LMS-neutral frontend is merged in)
- [teamable-backend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-backend): translation into priorities, for `master` (builds on the [backend integration](../backend-integration/integration.md), which is already merged)

!!! warning "As of 2026-12-02: pull requests open"
    Frontend: [teamable-frontend#2](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-frontend/pull/2) into `main`,
    backend: [teamable-backend#5](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-backend/pull/5) into `master`.
    **Still open:** a manual click test in the browser with the [test data](#test-data).

## Result

Until now, clicking "Generate teams" only selected **one** attribute (a grade from the gradebook).
Team size, type of distribution and order were fixed in the backend. Now the instructor sets the
team size, any number of criteria and their order in the "Team formation settings" dialog. The
backend translates the criteria into priorities of the priority algorithm.

| Acceptance criterion | Implementation |
| --- | --- |
| Settings form | Team size, *Distribute*, *Cluster* and *Tokenism protection* can be set in the "Team formation settings" dialog. |
| Prioritization | The order can be set via drag & drop or arrow buttons. It is sent as the order of `criteria` and passed on 1:1 by the backend as the order of `priorities` to the algorithm. |
| Validation | Invalid input is highlighted and prevents submission, e.g. a team size that does not fit the number of students, or no criterion. The backend checks again (see [Validation](#validation)). |
| Test data | The command `create_team_formation_test_course` creates a test course with attributes for all three criteria (see [Test data](#test-data)). |
| Handover | The settings are sent to the backend via `POST generate_teams`, translated into priorities and taken into account during team formation. Verified with the real algorithm (see [Tests](#tests)). |

## Terms

| Term | Meaning | Example |
| --- | --- | --- |
| **Distribute** (heterogeneous teams) | The values of an attribute are spread across the teams as evenly as possible. | Every team has beginners **and** experts. |
| **Cluster** (homogeneous teams) | Students with the same value are put in the same team. | Students available on Monday mornings work together. |
| **Tokenism protection** | Nobody from a (minority) group is the only person of that group in a team. A team therefore has 0 or at least N members of the group (default N = 2). | No woman is the only woman in an otherwise all-male team. |
| **Priority** | Criteria can conflict, e.g. "cluster time slots" and "mix prior knowledge". The order of the list determines which one is more important. Position 1 is the most important. | |

## Decisions

### Q1: What does the interface to the backend look like?

**Decision:** The frontend sends **domain** criteria (`criteria`), not the technical priorities of
the algorithm. The backend translates them.

- The algorithm does not work with the option IDs from the database but with integers that the
  backend derives from the options (`get_attribute_values`). Tokenism protection needs exactly such
  an internal value, and only the backend knows it.
- For *Cluster*, the algorithm also requires `max_num_choices`. The instructor should not have to
  care about this technical detail.
- The frontend stays independent of the algorithm. If the algorithm changes, only the backend has
  to be adapted.
- The `priorities` field from the [backend integration](../backend-integration/integration.md)
  remains available for experts and tests, but cannot be mixed with `criteria`.

### Q2: Fixed team size or min/max? What happens to leftover students?

**Decision:** The instructor enters **one** desired team size. If the numbers do not add up, some
teams become exactly one person smaller (preferred) or, if that is not possible, exactly one person
larger. The split is shown live, e.g. "26 students → 7 teams: 5 × 4 students, 2 × 3 students".

- Instructors think in "teams of 4", not in min/max values and number of teams.
- Teams never differ by more than one person. This is fair.
- Smaller teams are preferred, because the desired size is usually meant as an upper limit
  (division of work, room size).
- There are never teams with only one person (minimum size 2).
- From this, the frontend calculates `min_team_size`, `max_team_size` and `total_teams`. The backend
  checks exactly these values after team formation (`validate_teams`), so both sides match.
- If no such split exists (e.g. 7 students, team size 5), the input is invalid. This is what the
  acceptance criterion "team size does not fit the number of students" requires.

### Q3: Tokenism for a whole attribute or a specific value?

**Decision:** For a specific value ("group"), e.g. gender = female, plus a minimum number per team
(default 2, adjustable).

- In practice, you always protect a specific group. Protecting a whole attribute such as "gender"
  makes no sense, because the majority group does not need protection.
- This is exactly how the `tokenization` priority is built in the algorithm (`attribute_id` +
  `value` + `threshold`, direction `min_of`).
- To protect several groups, you add several criteria.

### Q4: Is an order enough, or are weights needed?

**Decision:** A plain order, via drag & drop or arrow buttons.

- The priority algorithm itself works with an ordered list, not with weights. Weights would suggest
  a precision that the algorithm does not provide.
- An order is easier for instructors to understand than numbers.
- The arrow buttons make sorting possible with the keyboard and on touch devices. Drag & drop also
  works with the keyboard.

### Q5: Where do the attributes come from?

**Decision:** New endpoint `GET /courses/{id}/team-generation-options/`.

- The existing endpoint `grade-attributes` only returns grade attributes with `id` and `name`,
  without options and without the number of students.
- The form, however, needs all usable attributes, their values (for tokenism protection), how many
  students have each value (for validation) and the total number of students (for the team size).
  A single call returns all of this.

### Further decisions

| Topic | Decision |
| --- | --- |
| Algorithm | With criteria, the priority algorithm is always used. Criteria are not allowed with `random`, because they would be ignored there. |
| Friendships/conflicts | With criteria, the backend creates **only** the priorities for these criteria, so the instructor gets exactly what they configured. The initial solution still takes existing relationships into account via `social_weight`. |
| UI language | English, like the rest of the frontend. |
| Last settings | Kept as long as the page is open, so the instructor can adjust them after generating. |
| Errors | The dialog stays open, and the backend's message is shown in the toast instead of the generic Canvas message. |

## Flow

```
Instructor clicks "Generate teams" (team sets page or setup wizard)
  │  GET /api/v1/courses/{id}/team-generation-options/
  │  → number of students, attributes, values, count per value
  ▼
"Team formation settings" dialog
  │  set and sort team size and criteria
  │  frontend validation (visible immediately, prevents submission)
  │  POST /api/v1/courses/{id}/generate_teams/
  │  { min_team_size, max_team_size, total_teams, criteria[...] }
  ▼
Backend (teamable-backend)
  │  1. serializer checks again
  │  2. translates criteria → priorities
  │  3. POST /api/generate/teams/
  ▼
Algorithms API (algorithms, priority)
  ▼
Backend
  │  4. checks the result, stores a TeamSet
  ▼
{"team_set_id": 12} → toast "Teams generated successfully" with a "View" button
```

## Changes

### Repository `teamable-frontend`

| File | Type | Change |
| --- | --- | --- |
| `src/app/(app)/course/[courseId]/components/TeamFormationSettingsDialog.tsx` | new | The settings dialog, see below |
| `src/lib/team-formation.ts` | new | All logic without React, see below |
| `src/_temp_types/teamGeneration.ts` | new | TypeScript types for the request and the options endpoint (stored like the other backend types) |
| `src/hooks/use-team-generation-options.ts` | new | React Query hook for `GET team-generation-options`. Only loads once the dialog is open (`enabled`). |
| `src/hooks/use-generate-teams.tsx` | changed | Takes the new `GenerateTeamsRequest` instead of `{ attribute }`. The error toast shows the backend's specific message, e.g. "24 students cannot be split …". |
| `src/app/(app)/course/[courseId]/team-sets/page.tsx` | changed | Uses the new dialog |
| `src/app/(app)/course/[courseId]/setup/(hooks)/useSetupSteps.tsx` | changed | Uses the new dialog. The text of the "Generate teams" step was updated (previously "A pre-configuration we have set up …", which is no longer true). |
| `src/app/(app)/course/[courseId]/components/GenerateTeamsAttributeSelector.tsx` | deleted | The old dialog with only one attribute |
| `test/team-formation.test.ts` | new | 17 Jest tests for splitting, validation, request and error messages |

**The dialog** consists of:

- **Team size:** number field with a live preview of the split.
- **Criteria list:** each row shows the priority (1., 2., …), the type as a badge with a short
  explanation, and the attribute selection. For tokenism protection, the group (value, with number
  of students) and "At least per team" are added.
- **Sorting:** via drag & drop (`@dnd-kit`, already in the project, see
  `profiles/CategoricalMulti.tsx`) or the arrow buttons. The trash icon deletes a criterion.
- **Adding:** "+ Distribute attribute", "+ Cluster attribute", "+ Tokenism protection".

The form uses **Formik**, because the project already uses it for login and signup. It handles
`submitCount`, `touched` and `isSubmitting`. Errors only appear once a field has been edited or
"Generate teams" has been clicked, so an empty form is not red right away. Submission is always
blocked while there are errors.

**`src/lib/team-formation.ts`** separates the rules from the UI. This makes them quick to test with
Jest and reusable later, e.g. for a dedicated settings page:

| Function | Purpose |
| --- | --- |
| `computeTeamDistribution()` | Splits the students into teams (see [Q2](#q2-fixed-team-size-or-minmax-what-happens-to-leftover-students)) |
| `describeTeamDistribution()` | Text for the preview |
| `validateTeamFormationSettings()` | All checks (see [Validation](#validation)). Returns the errors in the shape Formik expects. |
| `buildGenerateTeamsRequest()` | Builds the request. The order of the criteria is preserved, since it is the priority. |
| `formatBackendError()` | Turns `{"error": ...}` or serializer field errors into a readable message |

!!! note "Unused files"
    `src/components/GradeSourceAttributeSelector.tsx` and `src/hooks/use-grade-attributes.ts` are no
    longer used. They were deliberately **not** deleted, because they may be needed again for
    importing grades. The team can decide separately whether to clean them up.

### Repository `teamable-backend`

| File | Type | Change |
| --- | --- | --- |
| `src/app/services/team_generation.py` | changed | New dataclass `TeamFormationCriterion` (`type`, `attribute`, `option`, `min_count`), new field `criteria` in `TeamGenerationParameters`, new function `build_criteria_priorities()` (see [Translation](#translation-of-the-criteria)) |
| `src/app/serializers/team_generation.py` | changed | `TeamFormationCriterionSerializer` checks a single criterion. `GenerateTeamsSerializer` has the field `criteria` and additional checks. `get_team_generation_options()` provides the data for the new endpoint. |
| `src/app/views/course.py` | changed | New action `GET courses/{id}/team-generation-options/`, instructors only (`IsCourseInstructor`) |
| `docs/team_generation.md` | changed | Short note on the new fields |
| `src/app/management/commands/create_team_formation_test_course.py` | new | Creates the [test data](#test-data) |
| `src/app/tests/test_team_formation_settings.py` | new | 16 tests: translation of the criteria, validation, endpoint, test data |

Further points in `team_generation.py`:

- With criteria, only the attributes of the criteria are sent to the API. For the initial solution,
  `attributes_to_diversify` contains the *Distribute* attributes and `attributes_to_concentrate` the
  *Cluster* attributes.
- **Fixed bug from the backend integration:** `social_weight` was always 1 and the
  `social_preference` priority was always active, even without friendships or conflicts. The
  relationships dictionary has an (empty) entry for every person and is therefore never empty. Now
  the check looks for actual relationships (`any(relationships.values())`).
- **New for all calls:** The serializer checks whether the team sizes fit the number of students.
  Previously this was only noticed after calling the algorithms API.

## Interface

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

`value_type` is `"String"` or `"Number"`, `manage_type` is `"UserManaged"` or `"Grade"`. Only
attributes with answer options are returned. Attributes of type `TeamTemplateSlug` are excluded, as
in team formation itself.

### `POST /api/v1/courses/{id}/generate_teams/`

The field `criteria` is new. The order is the priority, the first entry is the most important:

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

| Field | Required | Meaning |
| --- | --- | --- |
| `type` | yes | `"distribute"`, `"cluster"` or `"tokenism"` |
| `attribute` | yes | Attribute ID of the course |
| `option` | for `tokenism` | Option ID of the group to protect |
| `min_count` | for `tokenism` | Minimum number of group members per team, ≥ 2 |

The response is still `{"team_set_id": 12}`. On errors, the response is `400` with serializer field
errors or `{"error": "..."}`.

The existing fields (`attribute`, `attributes`, `priorities`, `algorithm_type`) keep working.
However, `criteria` cannot be combined with `attribute`, `attributes` or `priorities`, so it is
always clear which one applies.

## Translation of the criteria

The backend builds one priority of the priority algorithm from each criterion
(`algorithms/ai/priority_algorithm/priority/priority.py` in the `algorithms` repository):

| Criterion | Priority in the algorithm |
| --- | --- |
| `distribute` | `{ "priority_type": "diversity", "attribute_id": A, "strategy": "diversify" }` |
| `cluster` | `{ "priority_type": "diversity", "attribute_id": A, "strategy": "concentrate", "max_num_choices": <max_selections of the attribute> }` |
| `tokenism` | `{ "priority_type": "tokenization", "attribute_id": A, "strategy": "diversify", "direction": "min_of", "threshold": <min_count>, "value": <internal value of the option> }` |

The priorities are in exactly the instructor's order. The algorithm improves the initial solution
so that higher priorities are met before lower ones.

- **Why `max_num_choices` = `max_selections`?** When clustering, the algorithm normalizes the match
  between two people by the maximum number of values a person can have for this attribute. That is
  exactly `max_selections`.
- **Why `min_of` + `diversify` for tokenism?** In the algorithm, this combination means "0 or at
  least k people with value x per team". That is exactly tokenism protection.

## Validation

The checks run twice: in the frontend for immediate feedback and in the backend for safety, because
the client must never be trusted.

| Check | Frontend | Backend |
| --- | :---: | :---: |
| Course has students | ✅ | ✅ ¹ |
| Team size is an integer ≥ 2 | ✅ | ✅ |
| Team size ≤ number of students | ✅ | ✅ |
| Students can be split into matching teams | ✅ | ✅ |
| At least one criterion | ✅ | ✅ |
| Every criterion has an attribute of the course | ✅ | ✅ |
| Same criterion not added twice | ✅ | ✅ |
| Attribute not both *Distribute* and *Cluster* | ✅ | ✅ |
| Tokenism: group selected and belongs to the attribute | ✅ | ✅ |
| Tokenism: `min_count` ≥ 2 | ✅ | ✅ |
| Tokenism: `min_count` ≤ smallest team size | ✅ | ✅ ² |
| Tokenism: group has enough people (protection is impossible with only one person) | ✅ | – |
| `criteria` not combined with `random`, `priorities` or `attribute(s)` | – | ✅ |

¹ With 0 students, team formation itself reports the error.  
² The backend checks against `max_team_size`.

In the frontend, invalid fields get a red border and a message below them, and the whole criterion
row is outlined in red. After clicking "Generate teams" with errors, all messages appear together
with the hint "Please fix the highlighted settings.". Nothing is submitted.

## Test data

A management command creates a test course in which every criterion can be tried out. Thanks to a
fixed random seed, the data is the same on every run.

```bash
# in the teamable-backend/src folder, the database must be migrated
python manage.py create_team_formation_test_course --instructor-email <email>
```

| Option | Meaning |
| --- | --- |
| `--students N` | Number of students (default 24) |
| `--instructor-email X` | This user becomes the instructor of the course |
| `--instructor-password P` | Creates the user if it does not exist yet |

Then log in to the frontend with this user, open the course and click "Generate teams" under
"Team sets".

Content with 24 students:

| Attribute | Values (count) | Intended for |
| --- | --- | --- |
| Programming experience (number 1–3) | Beginner 9, Intermediate 9, Expert 6 | Distribute |
| Time slot | Monday morning 8, Wednesday afternoon 8, Friday morning 8 | Cluster |
| Gender | female 6, male 16, diverse 2 | Tokenism |
| Study program | MSI 12, BIT 6, WIN 6 | Distribute |

The names are in English, like the rest of the UI.

- Every criterion has a matching attribute.
- "female" (6) and "diverse" (2) are minorities. In teams of 4, without protection they often end up
  alone in a team; with protection they do not.
- "diverse" has exactly 2 people, the minimum for protection. With "At least per team = 3", the form
  shows an error. This makes it possible to demonstrate this validation as well.
- The test data is deliberately in the backend and not a mock in the frontend. This way, the real
  path frontend → backend → algorithm is tested.

## Tests

| Repository | Command | Result |
| --- | --- | --- |
| `teamable-frontend` | `yarn test` | 19 tests passed (17 new, 2 existing) |
| `teamable-frontend` | `npx tsc --noEmit` | no type errors |
| `teamable-frontend` | `npx eslint ...` | no lint errors in the changed files |
| `teamable-frontend` | `yarn build` | production build successful |
| `teamable-backend` | `python manage.py test app` (in `src`) | 36 tests passed, including the integration tests with a running algorithms API. Without the API, the integration tests are skipped (see [Local backend tests](../backend-integration/tests.md)). |

**Check with the real algorithm** (without a server, via `algorithms/local_run`, see
[Running locally](local-run.md)): test course with 24 students, team size 4.

| Priority | Criterion | Result |
| --- | --- | --- |
| 1 | Tokenism protection: gender = female (at least 2) | ✅ Every team has 0 or 2 women, no woman is alone. |
| 2 | Cluster: time slot | ⚠️ Largely: 4 of 6 teams share a single time slot, the other 2 are 3/4 one time slot. |
| 3 | Distribute: programming experience | ✅ Experience is mixed in every team. |

This shows that the algorithm accepts the generated priorities and that the order takes effect.

!!! warning "Not done yet"
    A manual click test of the UI in the browser against a running backend is missing, because the
    local backend database was not migrated. Before merging, someone should click through the dialog
    once with the [test data](#test-data).

## Limitations and next steps

- **No persistent storage:** The settings are only kept as long as the page is open. A next step
  would be a dedicated `TeamFormationSettings` model per course, or storing the settings on the
  `TeamSet` (traceability).
- **TeamSet name:** It only contains the algorithm ("Team Set 3 (priority)"), not the criteria.
- **Friendships/conflicts** are not yet a separate criterion in the form. A fourth type `social`
  could be added; the translation to `social_preference` already exists in the backend.
- **No guarantee:** The algorithm optimizes heuristically and does not always meet the priorities
  100 %. Lower-priority criteria can be partly violated (see cluster in the [test](#tests)). This is
  the intended behavior of prioritization.
- **No free min/max values** in the form. Anyone who needs them can still call the backend directly
  with `min_team_size`, `max_team_size` and `total_teams`.
- **Unused files:** `GradeSourceAttributeSelector` and `use-grade-attributes` (see
  [Changes](#repository-teamable-frontend)).
