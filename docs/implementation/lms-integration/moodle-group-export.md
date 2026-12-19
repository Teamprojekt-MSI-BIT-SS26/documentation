# Export teams to Moodle as groups

!!! info "Last checked: 2026-12-17"
    Update this date whenever you check the page against the current code or setup ([rules](../../process/documentation-rules.md#last-checked-note)).

**Epic:** Epic 1 – Import course data & criteria independently of the LMS  
**Technical Task 5.3:** Moodle group export via token: local proof of concept ([#82](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/82), subtasks [#87](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/87), [#88](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/88), [#89](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/89), [#90](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/90))  
**Builds on:** [Teams from Teamable as groups in Moodle](../../research/lms-integration/moodle-group-export-options.md), option A (web service + the lecturer's token)

The code is in two repositories:

| Repository | Content |
| --- | --- |
| [teamable-backend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-backend) | Store and check the token, export via the Moodle web services |
| [teamable-frontend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-frontend) | Export button for Moodle, dialog for the token |

## Result

Lecturers export a team set from Teamable to their Moodle course as groups with one click. To do
so, they enter their personal Moodle web service token in Teamable once. Teamable stores it
encrypted and uses it for all further exports.

For each team set, Moodle gets one **grouping** with **one group per team**. The students of the
team are members of the group.

| Moodle object | Name | Content |
| --- | --- | --- |
| Grouping | name of the team set, e.g. `Project teams` | description "Created by Teamable", contains all groups of the export |
| Group | `<team set>: <team>`, e.g. `Project teams: Team 1` | the students of the team |

The team name is combined with the name of the team set because group names must be unique within
the whole course. Otherwise two team sets with "Team 1" would collide.


## Setup

### 1. Setup in Moodle

As admin in Moodle 4.5. Set up locally; at HTWG, the computing centre has to do these steps.

1. **Enable web services:** *Site administration → General → Advanced features → Enable web
   services*.
2. **Enable REST:** *Site administration → Server → Web services → Manage protocols* → enable
   REST.
3. **Create the service:** *Site administration → Server → Web services → External services →
   Add*:

    | Field | Value |
    | --- | --- |
    | Name | `Teamable` |
    | Short name | `teamable` |
    | Enabled | yes |
    | Authorised users only | **no**, otherwise Moodle does not create the token automatically |

4. **Add functions:** On the service, click *Functions* → *Add functions*. The export needs exactly
   these seven:

    ```text
    core_webservice_get_site_info
    core_group_create_groupings
    core_group_create_groups
    core_group_assign_grouping
    core_group_add_group_members
    core_group_delete_groups
    core_group_delete_groupings
    ```

    `core_webservice_get_site_info` checks who the token belongs to when it is saved. The two
    `delete` functions clean up after an aborted export.

5. **Permissions for lecturers:** Moodle only creates the token on the *Security keys* page if the
   person has `moodle/webservice:createtoken` and `webservice/rest:use` at **system level**.


    !!! note "Local state"
        In the local Moodle, all logged-in users (role *Authenticated user*) also have both
        capabilities. Students can then create a token as well, but they cannot create groups
        with it because they lack `moodle/course:managegroups` (see
        [Students cannot create groups](../../research/lms-integration/moodle-token-problems.md#students-cannot-create-groups)).

6. **Role in the course:** The lecturer must be *Teacher* (`editingteacher`) in the course. The
   role has `moodle/course:managegroups` to create the groups and
   `moodle/course:manageactivities`, which Moodle uses to send the role `Instructor` in the LTI
   launch. With *Student*, Moodle sends `Learner`, and Teamable creates the person as a student.

!!! warning "Compared to the previous request to the computing centre"
    The [list in the Moodle API research](../../research/lms-integration/moodle-api.md#request-to-the-computing-centre)
    does not contain `core_group_delete_groupings` yet. It is needed to clean up after an aborted
    export. All functions of that list that are not part of the export (courses, participants,
    choices, feedback, grades) are not needed for this task.

### 2. Setup in Teamable

| What | Where | Note |
| --- | --- | --- |
| Migration `0010_moodle_token` | backend | Creates the table for the tokens. In the Docker container, `migrate` runs automatically on start (`scripts/runserver.sh`), otherwise `python manage.py migrate` in `src`. |
| `MOODLE_TOKEN_KEY` | backend `.env` | Fernet key used to encrypt the tokens. Required when `DEBUG` is not `TRUE`. With `DEBUG=TRUE`, it is derived from `SECRET_KEY`. |
| Organization of type `MOODLE` | backend | Created automatically on the first LTI launch from Moodle. `lms_api_url` is the Moodle address from the launch (`iss`), which the web service calls also go to. |
| `MOODLE_INTERNAL_URL` | backend `.env`, optional | Only if the backend reaches Moodle under a different address than the browser, e.g. locally in Docker. |

Generate a key:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

!!! danger "Do not change the key"
    With a different `MOODLE_TOKEN_KEY`, the stored tokens can no longer be decrypted. With
    `DEBUG=TRUE`, the same applies when `SECRET_KEY` changes. See
    [Limitations](#limitations-and-next-steps).

## Token

### How the lecturer gets the token

The dialog in Teamable explains it in three steps:

1. In Moodle, click the profile picture.
2. Open *Preferences → Security keys*.
3. Click *Reset* next to the service "Teamable". Moodle shows the new key only once, so copy it
   right away.

If the service is open to all users and the person has both system capabilities, Moodle creates
the token automatically when the page is opened. A token created this way does not expire.

### What Teamable does with the token

| Step | Implementation |
| --- | --- |
| Check | When saving, the backend calls `core_webservice_get_site_info`. The returned Moodle user ID must match the lecturer from the LTI launch (`CourseMember.lms_id` with role Instructor in this course). Otherwise: "This token belongs to a different Moodle user." |
| Store | Model `MoodleToken`, one per Teamable user and organization. The token is encrypted with Fernet (`encrypted_token`); the key is not in the database. A new token replaces the old one. |
| Transfer | Only in the request body, never in the URL. The frontend does not store it. |
| Use | Only for courses in which the person is Instructor in Teamable (`IsCourseInstructor`). The export always goes to the Moodle course the Teamable course was created from via LTI (`Course.lms_course_id`). |
| Delete | `DELETE /api/v1/courses/{id}/moodle-token/`. If Moodle rejects the token with `invalidtoken`, the backend deletes it itself. In Moodle, it can also be reset at any time (*Reset*). |

In Moodle, the token is valid for all courses of the lecturer. Moodle checks the person's
permissions in the respective course on every call.

## Interface

All endpoints require the person to be Instructor in the course.

**Store token:** `POST /api/v1/courses/{id}/moodle-token/`

```json
{ "token": "0123456789abcdef0123456789abcdef" }
```

**Delete token:** `DELETE /api/v1/courses/{id}/moodle-token/`

Both respond with `400 {"error": "Course is not a Moodle course"}` if the course's organization is
not of type `MOODLE`.

**Export team set:** `POST /api/v1/courses/{id}/export_team_to_lms/`. The endpoint already existed
for Canvas; it now picks the path by the organization's LMS type.

```json
{ "team_set": 3 }
```

Errors always have the form `{"error": "<text to display>", "code": "<code>"}`:

| `code` | Status | Meaning | Frontend |
| --- | --- | --- | --- |
| `moodle_token_missing` | 400 | No token stored for this person yet | opens the token dialog |
| `moodle_token_invalid` | 400 | Token belongs to another Moodle user, or Moodle no longer accepts it (then already deleted) | opens the token dialog with the reason |
| `invalidparameter` | 400 | Moodle rejects the export, usually because the names already exist or someone is no longer enrolled | toast with the message |
| `no_teams` | 400 | The team set has no teams | toast |
| `connection_failed` | 502 | Moodle is not reachable | toast |
| other Moodle codes, e.g. `nopermissions`, `accessexception` | 400 | Missing permission in the course, or function not in the service | toast with "Moodle error: …" |

Moodle reports errors with HTTP status 200 and an `errorcode` in the body. The client in
`app/moodle/web_service.py` detects this and raises `MoodleWebServiceError`.

## Edge cases

Behaviour according to the code. The cases have not been tested systematically yet ([#90](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/90)).

| Case | Behaviour |
| --- | --- |
| First export without a token | The dialog opens; after saving, the export starts automatically. |
| Token of another person entered | Not stored: "This token belongs to a different Moodle user. Please enter your own token." |
| Token reset in Moodle | Moodle responds with `invalidtoken`. The backend deletes the stored token, the dialog asks for a new one. |
| Same team set exported a second time | Moodle rejects the grouping ("Grouping with the same name already exists in the course", `invalidparameter`). Nothing is created. Message: "The team set may have been exported already …" |
| Group with the same name already exists | Moodle rejects the groups. The backend deletes the grouping it has just created. |
| Student no longer enrolled in the Moodle course | `core_group_add_group_members` rejects it ("Only enrolled users may be members of groups"). The backend deletes the groups and the grouping again. |
| Student without a Moodle ID (`lms_id` empty, e.g. created by hand) | Skipped; their group is created without them. No message. |
| Teamable launched from Moodle as a student | No access to the course (403), the frontend shows "Course not found". See [Troubleshooting](#troubleshooting). |
| Moodle not reachable | Status 502, nothing is created. |

**Cleanup:** Moodle has no transaction across several calls. If a step fails after the grouping
was created, the backend deletes the groups already created and the grouping
(`_remove_partial_export`). If that fails too, the leftovers stay in Moodle; the cleanup error is
not reported.

## Changes

### teamable-backend

| File | Change |
| --- | --- |
| `src/app/models/moodle_token.py` | new: model `MoodleToken`, token encrypted with Fernet |
| `src/app/migrations/0010_moodle_token.py` | new: table, unique per user and organization |
| `src/app/moodle/web_service.py` | new: client for `webservice/rest/server.php`, nested parameters, error detection |
| `src/app/moodle/export_team.py` | new: check and store the token, export, cleanup on errors |
| `src/app/views/course.py` | `export_team_to_lms` chooses Moodle or Canvas; new endpoint `moodle-token` (POST, DELETE) |
| `src/teamable/settings.py` | `MOODLE_TOKEN_KEY`, derived from `SECRET_KEY` with `DEBUG=TRUE` |
| `sample.env` | `MOODLE_TOKEN_KEY` with the command to generate it |

### teamable-frontend

| File | Change |
| --- | --- |
| `src/lib/lms.ts` | `exportTeams: true` for Moodle, the button "Export to Moodle" is enabled |
| `src/hooks/use-export-team-set-lms.ts` | detects `moodle_token_missing`/`moodle_token_invalid` and calls `onTokenRequired`; other errors show the backend's message |
| `src/hooks/use-save-moodle-token.ts` | new: send the token to the backend |
| `src/app/(app)/course/[courseId]/team-sets/[teamSetId]/(components)/MoodleTokenDialog.tsx` | new: dialog with instructions, input field and error display |
| `src/app/(app)/course/[courseId]/team-sets/[teamSetId]/page.tsx` | includes the dialog, exports again after saving |

## Try it locally

1. Rebuild the backend (`docker compose up -d --build`) so that migration `0010` runs.
2. Do the [setup in Moodle](#1-setup-in-moodle).
3. As a lecturer (*Teacher* in the course), launch Teamable from the Moodle course, import the
   students, form teams.
4. Open the team set → **Export to Moodle** → paste the token from *Security keys* → **Save and
   export**.
5. In Moodle, check the course under *Participants → Groups*: one grouping with the name of the
   team set, one group per team with the correct members.

## Troubleshooting

| Error | Cause and solution |
| --- | --- |
| "Course not found" right after the launch from Moodle | The person is only *Student* in the Moodle course. Moodle sends the role `Learner`, Teamable creates them as a student, and `GET /courses/{id}/` responds with 403. Enrol the person as *Teacher* in the course and launch again. The frontend shows "Course not found" for every error, not only for 404. |
| No token for "Teamable" under *Security keys* | Service disabled, restricted to authorised users, or the person lacks `createtoken`/`rest:use` at system level. |
| "Moodle does not accept this token" | Token copied incorrectly or reset in the meantime, or it belongs to another service (e.g. "Moodle mobile web service"). |
| "Moodle error: Access control exception" | One of the seven functions is missing in the service "Teamable". |
| "Moodle error: Sorry, but you do not currently have permissions to do that (Manage groups)" | The person lacks `moodle/course:managegroups` in the course. |
| "Moodle is not reachable" | The backend cannot reach `lms_api_url`. In Docker, set `MOODLE_INTERNAL_URL`. |
| 500 when saving the token | `MOODLE_TOKEN_KEY` is missing and `DEBUG` is not `TRUE`. |
| 500 on export although a token is stored | The key has changed and the token cannot be decrypted. Delete the token with `DELETE /api/v1/courses/{id}/moodle-token/` and enter it again. `MoodleToken` is not registered in the Django admin. |

## Limitations and next steps

- **No delete in the UI:** The endpoint `DELETE /moodle-token/` exists, but the frontend has no
  button for it yet.
- **No re-export:** A team set can only be exported once. If the teams change, the grouping has to
  be deleted in Moodle by hand or the team set renamed. Syncing existing groups is not
  implemented.
- **Key change:** A changed `MOODLE_TOKEN_KEY` leads to a 500 instead of a request to enter the
  token again (`cryptography.fernet.InvalidToken` is not caught).
- **Missing key is noticed late:** Without `MOODLE_TOKEN_KEY`, the backend starts normally; the
  error only appears when the first token is saved.
- **Vague message for `invalidparameter`:** Without debugging, Moodle returns no details. The
  message names the two known causes.
- **No automated tests:** There are no tests for the token or the export, neither in the backend
  nor in the frontend.
- **Permissions and edge cases** have not been checked systematically yet ([#90](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/90)).
- **HTWG:** The computing centre has to set up the service, the functions and the system
  capabilities. Storing the token has to be agreed with data protection (see
  [option A, problems](../../research/lms-integration/moodle-group-export-options.md#a-web-service-lecturers-token-recommended)).

## Message to the computing centre

Request for the setup at HTWG Moodle. The original message is in German; this is the English
translation. The menu paths are from the English Moodle interface.

**1. Register Teamable as an LTI 1.3 tool**

| Field | Value |
| --- | --- |
| Tool name | Teamable |
| Tool URL | `https://teamable-analytics.in.htwg-konstanz.de/lti/launch/` |
| LTI version | LTI 1.3 |
| Public key type | RSA key |
| Public key | see attachment `public.key` (complete, including the BEGIN/END lines) |
| Initiate login URL | `https://teamable-analytics.in.htwg-konstanz.de/lti/login/` |
| Redirection URI(s) | `https://teamable-analytics.in.htwg-konstanz.de/lti/launch/` |
| Tool configuration usage | Show in activity chooser and as a preconfigured tool |
| Default launch container | New window |
| Services > IMS LTI Names and Role Provisioning | Use this service to retrieve members' information as per privacy settings |
| Privacy > Share launcher's name with tool | Always |
| Privacy > Share launcher's email with tool | Always |

All other fields keep their default values; we do not need custom parameters. After saving, please
send us the values from "View configuration details": Platform ID, Client ID and Deployment ID.

**2. Web service for the group export**

Teamable creates the groups via the Moodle web services, using a personal token of the lecturer.
For this we need an external service:
*Site administration > Server > Web services > External services > Add*

| Field | Value |
| --- | --- |
| Name | Teamable |
| Short name | `teamable` |
| Enabled | yes |
| Authorised users only | no. Only then does Moodle create the token for lecturers automatically under *Preferences > Security keys*. |

Exactly these seven functions:

- `core_webservice_get_site_info`
- `core_group_create_groupings`
- `core_group_create_groups`
- `core_group_assign_grouping`
- `core_group_add_group_members`
- `core_group_delete_groups`
- `core_group_delete_groupings`
