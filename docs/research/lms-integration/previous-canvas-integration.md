# Previous Canvas integration

!!! info "Last checked: 2026-10-19"
    Update this date whenever you check the page against the current code or setup ([rules](../../process/documentation-rules.md#last-checked-note)).

## Summary

| Question | Answer |
| --- | --- |
| **Interface** | Canvas REST API (`/api/v1/…`) for the data, LTI 1.3 to enter the tool |
| **Authentication** | LTI 1.3 (who is the person?) and then OAuth2 (may Teamable fetch data?) |
| **Fields fetched** | Canvas ID, name and SIS ID of the students, answers from an opt-in quiz, scores from assignments |

## Starting point

Teamable and Canvas are two separate web applications. Canvas holds courses, participant lists and grades. Teamable needs this data to form teams. Two questions have to be answered for this:

1. **Who is the person** opening Teamable right now, and which course do they come from? → **LTI**
2. **Is Teamable allowed** to fetch data from this course? → **OAuth2**, then fetching via the **REST API**

## What is LTI?

**LTI (Learning Tools Interoperability)** is an open standard for integrating external tools into an LMS. It is not specific to Canvas (Moodle supports it too).

**In everyday use:** the Canvas course menu has an entry "Teamable". Clicking it opens Teamable, without a new password and without a second login.

**Technically:** on the click, Canvas sends a **digitally signed data record** (JWT) to Teamable. It contains:

- who the person is (Canvas ID, first and last name),
- which role they have (e.g. lecturer or student),
- which course they come from (Canvas course ID, course code).

Teamable checks the signature with a key that was exchanged between Canvas and Teamable beforehand. If it is valid, Teamable creates the person and the course on its side and logs the person in.

## OAuth2 and REST API

**REST API:** Canvas offers a programming interface through which other programs can query data. They get data back in JSON format, e.g.:

```text
GET https://canvas.ubc.ca/api/v1/courses/123/enrollments
→ list of all students in course 123
```

When the lecturer clicks "Import students" in Teamable, Teamable queries the participant list there with the token. For each person it stores the Canvas ID, the name and the student number.

Teamable talks to this interface through the Python library `canvasapi`.

**OAuth2** is the permission slip for these queries.

1. Teamable briefly redirects the lecturer to Canvas.
2. Canvas asks whether Teamable may access course data on their behalf.
3. The lecturer clicks "Authorize".
4. Canvas gives Teamable a **token** (access key), which Teamable stores per person and renews automatically when it expires.
5. Every API request contains this token. Teamable sees exactly what the lecturer is allowed to see in Canvas.

## Login, permissions and tokens

* Lecturers log in via LTI. Teamable creates an internal account for them, but the person has no password of their own.
* Students usually get into the system through the import. They then only exist as an entry in the participant list, without a login. If they open the tool themselves via LTI, they get the role "Student".
* Three things are stored, all in the Teamable database:
    * the Canvas token (one per person),
    * the Teamable token for the frontend,
    * the session (in the browser).
* Permissions: only lecturers of the course and admins may import, form teams and export.

## Flow from the lecturer's point of view

1. **The lecturer clicks "Teamable" in Canvas:** via LTI, Teamable learns who they are and which course they come from (no separate account, no second login).
2. **Ask for permission:** via OAuth2 they click "Authorize" once, and Teamable receives the token.
3. **Redirect** to the Teamable user interface.
4. **"Import students":** Teamable uses the token to fetch the participant list via the REST API and stores it.
5. **Optional:** answers from an opt-in quiz ("Do you want to take part? Yes/No").
6. **Form teams** and optionally write them back to Canvas as groups.

All fetches are triggered manually by lecturers with a click. There is no automatic synchronisation in the background.

```mermaid
sequenceDiagram
    actor L as Lecturer
    participant C as Canvas
    participant T as Teamable
    L->>C: Clicks Teamable in the course
    C->>T: LTI launch (who, which role, which course)
    T->>C: OAuth2 – ask for permission
    L->>C: Authorize
    C->>T: Token
    L->>T: Import students
    T->>C: REST API with token
    C->>T: Participant list, quiz answers, scores
    T->>C: Optional: write teams back as groups
```

## Fields fetched

### 1. When the tool is opened (via LTI)

| Data source in Canvas | Field | Use in Teamable |
| --- | --- | --- |
| LTI launch | Canvas user ID, first and last name, role | User account and course membership of the person opening the tool |
| LTI launch | Canvas course ID, course code | Create or find the course in Teamable |

### 2. When the lecturer clicks a button (via the REST API)

**a) Participant list ("Import students")**

In Canvas, every course enrolment is an *enrollment* ("person X is enrolled in course Y as a student"). Teamable loads all enrollments with the role "student" and takes over per person (`import_students.py`):

| Data source in Canvas | Field | Use in Teamable |
| --- | --- | --- |
| Participant list (enrollments) | Canvas user ID | Unique identification of the student |
| Participant list (enrollments) | Sortable name ("Last name, First name") | First and last name |
| Participant list (enrollments) | SIS ID (student number) | Optional, only if the lecturer may see it in Canvas |

**b) Opt-in quiz (optional)**

Per person the answer "Yes" or "No" to the question "Do you want to take part in team formation?". Only students who answered "Yes" are then imported.

**c) Scores from assignments (optional)**

Per person and assignment the points achieved. Teamable does not store the points themselves, only whether someone is in the upper or lower half of the course (`import_attribute.py`).

**Not fetched** are, among other things, email addresses, login names and sections.

**Also written to Canvas:** Teamable creates the opt-in quiz in Canvas (`opt_in_quiz.py`) and exports finished teams as Canvas groups (`export_team.py`).

**Details: all Canvas API endpoints used**

| Method | Path relative to `/api/v1` | Purpose |
|---------|----------------------------|-------|
| `GET` | `/courses/:id` | Load course |
| `GET` | `/courses/:course_id/enrollments?type[]=StudentEnrollment` | Load participant list |
| `GET` | `/courses/:course_id/quizzes/:id` | Load opt-in quiz |
| `GET` | `/courses/:course_id/quizzes/:quiz_id/questions` | Determine the correct answer ("Yes") |
| `GET` | `/courses/:course_id/quizzes/:quiz_id/submissions` | Load quiz submissions |
| `GET` | `/quiz_submissions/:quiz_submission_id/questions` | Load the answer per submission |
| `GET` | `/courses/:course_id/assignments` | Load assignments |
| `GET` | `/courses/:course_id/assignments/:assignment_id/submissions` | Load scores |
| `POST` | `/courses/:course_id/quizzes` | Create opt-in quiz |
| `POST` | `/courses/:course_id/quizzes/:quiz_id/questions` | Create yes/no question |
| `POST` | `/courses/:course_id/group_categories` | Create group category for the team export |
| `POST` | `/group_categories/:group_category_id/groups` | Create one group per team |
| `POST` | `/groups/:group_id/memberships` | Add members to groups |

These 13 endpoints correspond exactly to the OAuth2 scopes that Teamable requests from Canvas.

## What this means for a Moodle integration

- **LTI is a standard.** Entering via LTI could in principle be built in a similar way for Moodle. However, Teamable expects two Canvas-specific extra fields (`canvas_course_id`, `canvas_user_id`) instead of the LTI standard fields.
- **The REST API and the OAuth2 flow are Canvas-specific.** Moodle has its own interface (web services). This part would have to be rebuilt or hidden behind a common interface.
- **Canvas is hard-wired.** There is no abstraction layer. The Canvas logic lives in `src/app/canvas/`, but also in the LTI launch, the data models and team formation.
- **The opt-in depends on Canvas quizzes.** This feature would have to be solved differently for Moodle.
