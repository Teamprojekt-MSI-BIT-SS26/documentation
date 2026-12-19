# Setting Project Preferences and Friends/Conflicts for Team Formation

!!! info "Last checked: 2026-12-11"
    Update this date whenever you check the page against the current code or setup ([rules](../../process/documentation-rules.md#last-checked-note)).

**Epic:** Epic 2 – Generate teams automatically  
**User story 5.2:** As a lecturer, I want to decide in Teamable how project preferences and friend/conflict information are considered, so that the teams fit my course.  
**Builds on:** [Team size and criteria](team-formation-settings.md) (US 4.2) and the fixes of bugs 5, 6 and 8 from TT 5.1 ([Open bugs](../../research/algorithms/bugs.md))

The code is in three repositories, each on its own branch:

| Repository | Branch | Content |
| --- | --- | --- |
| [teamable-frontend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-frontend) | `80-us-52-configure-project-preferences-and-friendconflict-behaviour-in-the-ui` | Settings dialog |
| [teamable-backend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-backend) | `80-us-52-configure-project-preferences-and-friendconflict-behaviour-in-the-ui` | Translation into priorities, projects, test data |
| [algorithms](https://github.com/Teamprojekt-MSI-BIT-SS26/algorithms) | `75-technical-task-51-fix-algorithm-bugs-5-6-and-8` | Bug fixes this story needs (TT 5.1) |

!!! warning "Dependency"
    The friend/conflict switches only take effect with the fix of bug 6 in the `algorithms`
    repository. Without it, the algorithms API accepts `invert` and `ignore` but does not evaluate them.

## Result

The "Team formation settings" dialog has two new criteria. Like the existing criteria, they can be
added to the prioritized list and sorted.

| Acceptance criterion | Implementation |
| --- | --- |
| Usable | **Project preferences:** students are put into a team whose project is high on their list. **Friends & conflicts:** *enforce*, *invert* or *ignore* can be chosen separately for friends and for conflicts. The weighting is the position in the list. |
| Passed on | The backend translates both criteria into priorities and options of the priority algorithm (see [Translation](#translation)). Covered by backend tests with a mocked API. |
| Effective | Test run with the test data through the real algorithm: with *enforce*, every friend pair ends up in the same team, with *invert* none does (see [Test run](#test-run)). |
| Understandable | Every criterion and every choice has a short explanation in the dialog. |
| Fallback | Without projects, project preferences or friend/conflict information, the button is disabled and a message explains why. Team generation still works with the other settings. |

## Guiding questions

### Which settings existed, which were missing?

| Setting | Before | Now |
| --- | --- | --- |
| Team size, *Distribute*, *Cluster*, *Tokenism protection* | in the dialog (US 4.2) | unchanged |
| Project preferences | missing everywhere: no project model in the backend, `max_project_preferences` fixed to 0 | criterion *Project preferences* |
| Friends/conflicts | only indirectly: without criteria the backend added relationships as a priority automatically, with criteria only to the initial solution | criterion *Friends & conflicts* with the switches from Paper 1 |
| Weights (`preference_weight` etc.) | in the algorithm, not in the dialog | deliberately not as numbers (see [D2](#d2-weighting-by-position-not-by-numbers)) |

The Paper 1 dashboard had weights for social preferences, project preferences, requirements and
diversity, plus the friend/enemy switches. The switches now exist; the weights are expressed by
the order.

### How do we explain the options?

The options are named after what they do. The technical term is in parentheses, so the link to
Paper 1 and the API stays visible. Below each choice, one sentence says what happens:

| Choice | Friends | Conflicts |
| --- | --- | --- |
| *enforce* (default) | **Keep together:** Friends are put into the same team. | **Keep apart:** Students in conflict are put into different teams. |
| *invert* | **Separate:** Friends are put into different teams, e.g. so that students meet new people. | **Put together:** Students in conflict are put into the same team, e.g. to practise resolving conflicts. |
| *ignore* | Friendships do not count. | Conflicts do not count. |

For project preferences, the dialog shows how many students chose projects, the projects with
their number of teams and first choices, and whether every project place gets a team.

### What happens without data?

- The buttons "+ Project preferences" and "+ Friends & conflicts" are disabled.
- Below the buttons, the dialog says what is missing, e.g. "This course has no projects yet, so
  project preferences cannot be used.", and that team generation still works with the other settings.
- If the criteria are sent anyway, the backend rejects them with status 400 and a readable message.

## Decisions

### D1: Where do projects and project preferences come from?

**Decision:** From the existing models of the original Teamable design, without a migration.

- The backend had no project model. How project preferences and relationships will be collected
  is decided in [Spike 5](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/81).
- Until then, the unused models are used: a `TeamSetTemplate` is the set of projects, each
  `TeamTemplate` a project (`number_of_teams` = how many teams can work on it). An attribute of type
  `TeamTemplateSlug` with `team_set_template` holds the preferences: option = project (value = slug,
  label = project name), `max_selections` = number of choices, order of a student's responses = ranking.
- If Spike 5 changes the data source, only `app/services/project_preferences.py` has to change.

### D2: Weighting by position, not by numbers

**Decision:** Project preferences and friends/conflicts are criteria in the same sortable list. The
position is the weighting.

- As in US 4.2 ([Q4](team-formation-settings.md)): the priority algorithm works with a ranking.
  Numeric weights would suggest a precision it does not have.
- The explanation says so directly: "The higher this criterion is in the list, the more the
  preferences count."
- Internally, the backend also sets `preference_weight` or `social_weight` to 1, so the initial
  solution and, since the fix of bug 8, ties during hill climbing take the preferences into account.

### D3: Which projects get a team?

| Case | Behaviour |
| --- | --- |
| Project places = teams | Every project gets as many teams as it has places. |
| More project places than teams | The most wanted projects get the teams. Every further team of a project counts only half, a third, … of its demand (as in the D'Hondt method). The dialog points this out. Preferences for projects without a team are dropped. |
| Fewer project places than teams | Invalid, in the dialog and in the backend: "The projects offer only 8 team places, but 12 teams are formed. Choose a larger team size." |

Demand: a first choice counts as many points as projects can be chosen, a second choice one less,
and so on. This is how the algorithm scores them as well.

### D4: Friends and conflicts can be set separately

Paper 1 has two switches, and so does the API (`friend_behaviour`, `enemy_behaviour`). One
criterion for both keeps the list short; two select fields still allow e.g. "separate friends, keep
conflicts apart". If both are *ignore*, the backend adds no priority, and the dialog says that the
criterion then has no effect.

## Translation

| Criterion | Priority | Further options |
| --- | --- | --- |
| `{"type": "project_preferences"}` | `project_preference`, `direction: include`, `max_project_preferences` = number of choices | `preference_weight: 1`, `initial_teams` with `project_id` and project names, `project_preferences` per student |
| `{"type": "social", "friend_behaviour": …, "enemy_behaviour": …}` | `social_preference`; `max_num_friends`/`max_num_enemies` counted as the algorithm sees the relationships after the switches | `friend_behaviour`, `enemy_behaviour` |

Without the criterion *Friends & conflicts*, everything stays as in US 4.2: existing relationships
are used with *enforce* for the initial solution.

## Interface

`GET /api/v1/courses/{id}/team-generation-options/` additionally returns:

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

`project_preferences` is `null` if the course has no projects. In `relationships`, a mutual
friendship counts twice (each student names the other).

`POST /api/v1/courses/{id}/generate_teams/` accepts the new criteria, without `attribute`:

```json
"criteria": [
  { "type": "social", "friend_behaviour": "enforce", "enemy_behaviour": "invert" },
  { "type": "project_preferences" },
  { "type": "distribute", "attribute": 1 }
]
```

New checks (frontend and backend): each of the two criteria at most once, no attribute for them,
data available, enough project places for the teams.

## Changes

### teamable-backend

| File | Change |
| --- | --- |
| `src/app/services/project_preferences.py` | new: reads the projects and preferences of a course (D1), assigns projects to the teams (D3) |
| `src/app/services/team_generation.py` | new criterion types, translation, project teams and preferences in the payload |
| `src/app/serializers/team_generation.py` | criteria without attribute, switches, checks, new fields in the options endpoint |
| `src/app/management/commands/create_team_formation_test_course.py` | test course with projects, preferences, friend and conflict pairs |
| `src/app/tests/test_project_and_social_criteria.py` | new: 24 tests |
| `src/app/tests/test_team_formation_settings.py` | adjusted to the new test data attribute |
| `docs/team_generation.md` | section on the new criteria |

### teamable-frontend

| File | Change |
| --- | --- |
| `src/_temp_types/teamGeneration.ts` | new criterion types, switches, fields of the options endpoint |
| `src/lib/team-formation.ts` | checks, request, notes on project places and missing data |
| `src/app/(app)/course/[courseId]/components/TeamFormationSettingsDialog.tsx` | new criteria with explanations, selects for friends and conflicts, project overview, notes on missing data |
| `test/team-formation.test.ts` | 7 new tests |

## Test data

The test course from US 4.2 now also contains projects and relationships:

```bash
# in teamable-backend/src
python manage.py create_team_formation_test_course --instructor-email <email>
```

| Content (24 students) | Values |
| --- | --- |
| Projects | Web app (2 teams), Data analysis (2), Mobile app (1), Game (1), Chatbot (2), i.e. 8 team places |
| Project preferences | Every student chose 3 different projects, popular projects more often first |
| Friends | 6 mutual pairs |
| Conflicts | 3 mutual pairs |

With team size 4 (6 teams), 2 project places stay free; with team size 3 (8 teams), all are used;
with team size 2 (12 teams), the dialog shows the error about too few project places. The existing
attributes are unchanged, because projects and relationships have their own seeds.

## Test run

The backend built the requests from the test course (24 students, team size 4, 6 teams). The real
priority algorithm processed them via `algorithms/local_run` on the TT 5.1 branch, with three seeds.

| Setting | Friend pairs in the same team | Conflict pairs in the same team |
| --- | --- | --- |
| Friends *enforce*, Conflicts *enforce* | 6, 6, 6 of 6 | 0, 0, 0 of 3 |
| Friends *invert*, Conflicts *invert* | 0, 0, 0 of 6 | 3, 3, 3 of 3 |
| both *ignore* | 1, 0, 0 of 6 | 0, 0, 1 of 3 |

| Order | First choice met | One of the 3 choices met |
| --- | --- | --- |
| 1. Project preferences, 2. Cluster time slot, 3. Distribute experience | 20, 21, 22 of 24 | 24, 23, 24 of 24 |
| 1. Cluster time slot, 2. Distribute experience, 3. Project preferences | 14, 14, 18 of 24 | 21, 20, 24 of 24 |

The switches change the result as expected. The position in the list acts as the weighting.

| Repository | Command | Result |
| --- | --- | --- |
| teamable-backend | `python manage.py test app.tests app.test_course_views` (in `src`) | 56 tests, all passed (integration test skipped without a running API) |
| teamable-backend | `black . --check` | no differences |
| teamable-frontend | `yarn test` | 28 tests passed (7 new) |
| teamable-frontend | `npx tsc --noEmit`, `npx eslint` (changed files), `next build` | no errors |

!!! warning "Still open"
    A manual click test of the dialog in the browser against a running backend with the test
    course is still missing.

## Limitations and next steps

- **Data source:** projects, preferences and relationships only exist in the test data so far. How
  they are collected in real use is decided in Spike 5.
- **Ranking:** the order of the responses (by `id`) is the ranking. A separate rank field would be
  more robust but needs a migration.
- **Project sizes:** `min_people`/`max_people` of a `TeamTemplate` are not used; the team size from
  the dialog applies.
- **Priority algorithm only:** with criteria, the priority algorithm is always used. The weight
  algorithm does not reliably put friends together (see the note on bug 6 in
  [Open bugs](../../research/algorithms/bugs.md)).
- **No guarantee:** the algorithm optimizes heuristically. Lower-priority criteria can be violated;
  see the project preferences in third place in the test run.
