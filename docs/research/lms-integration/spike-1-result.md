# Spike 1: result

## Starting point: Canvas

- **Login:** LTI 1.3. Lecturers open Teamable directly from the Canvas course.
- **Data access:** OAuth2. The lecturer allows Teamable once to access data on their behalf.
- **Read** (Canvas REST API): participant list, opt-in quiz, scores from assignments
- **Written** (Canvas REST API): opt-in quiz, teams as groups

→ [Previous Canvas integration](previous-canvas-integration.md)

## Moodle at HTWG

| | Can | Cannot |
| --- | --- | --- |
| **LTI 1.3** | Login from the course, course and role, participant list (NRPS) | Read grades or survey answers, create groups |
| **Moodle API (web services)** | Read participants, grades and survey answers, create groups. Already active at HTWG. | Create surveys |

**Gaps and solution:**

- **No OAuth2:** Teamable does not get the token for the Moodle API automatically as with Canvas.
    - → One token per lecturer (copied once) or a technical user, both via a service set up by the computing centre.
- **Surveys cannot be created via the API:** Teamable cannot create the opt-in itself.
    - → The lecturer creates the survey in Moodle, Teamable reads the answers.

→ [Moodle API](moodle-api.md)

## Options compared

How do course and student data get from an LMS into Teamable without tying it to one specific LMS? These are the basic routes:

| Option | Pros | Cons |
| --- | --- | --- |
| **LTI** | Standard in all LMS, login without a separate account, Teamable already uses it with Canvas | Only provides login and participant list. The tool has to be registered in the LMS. |
| **LMS API** (e.g. Moodle web services, Canvas REST API) | Automatic, all data, can also write groups back | Separate integration per LMS, token needed |
| **CSV export/import** | Simple, works with every LMS, no approvals needed | Manual work for lecturers, data gets outdated, groups only written back by hand |
| **LMS plugin** | Everything directly in the LMS, no token problems | Only for one LMS, high effort, the computing centre has to install and maintain it |

→ [Data transfer options](transfer-options.md)

## Decision

We combine two routes: **LTI** is the standard across all LMS and is already used for the login. Whatever LTI cannot do goes through the **Moodle API**.

| Purpose | Route |
| --- | --- |
| Login | LTI 1.3 |
| Student import | LTI 1.3 (NRPS) |
| Scores, survey results, group export | Moodle API (web services) |

!!! question "Open: token for the Moodle API"
    The LTI login does not provide a token, and Moodle 4.5 has no OAuth2. Realistic options are one token per lecturer (copied once) or a technical user. Both need a service set up by the computing centre.
