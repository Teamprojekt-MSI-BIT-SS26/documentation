# Data transfer options

## Goal

Find and compare ways for course and student data to get from an LMS into Teamable without tying the system to one LMS.

## Criteria

| Criterion | Guiding question |
| --- | --- |
| Usability | How easy is it for lecturers? How many manual steps? |
| Freshness | Is the data automatically up to date (e.g. for late enrolments)? |
| Implementation effort | Feasible within the project period? |
| Flexibility | Does it work with several LMS? |
| Dependencies | Does it need admin approval, tokens or an installation in the LMS? |

## Options

### API integration

The system fetches the data with a token directly from the LMS interface (Moodle web services, Canvas REST API).

- **Pros:**
    - Good usability: after a one-time setup there are no manual steps, lecturers only pick the course
    - Data is always up to date
- **Cons:**
    - A separate connector per LMS (Moodle API ≠ Canvas API) → adapter pattern?
    - Token or approval of the web services by admins needed
    - Depends on API changes in the LMS

### CSV export/import

Lecturers export the participant list from the LMS (e.g. Moodle: Participants → "Download as CSV") and upload it to the system.

- **Pros:**
    - Little effort, no approvals needed
    - Works with every LMS
- **Cons:**
    - Poor usability: lecturers have to find the export, save the file and upload it, again after every change, and then create the teams by hand
    - The list is outdated as soon as course participation changes
    - Column formats differ per LMS → this does not really save us the customisation per LMS

### LMS plugin

An extension installed in the LMS that passes the data to the system.

- **Pros:**
    - Very good usability: everything directly in Moodle, no switching to another system
    - Full access to Moodle data (participants, groups, activities)
- **Cons:**
    - Only for Moodle, a separate plugin for every other LMS
    - High effort: PHP and the Moodle plugin framework; the existing tool would have to be rebuilt or connected
    - Only the computing centre can install it, and it needs adjustments with every Moodle update

### LTI (Learning Tools Interoperability)

Integration as an external tool via the LTI standard, which several LMS support.

- **Pros:**
    - Good usability: lecturers and students only click an activity in the course, no separate login
    - The participant list is always up to date (via NRPS)
    - One standard for Moodle, Canvas, ILIAS etc.
    - The existing tool already speaks LTI (Canvas), so probably only adjustments are needed
- **Cons:**
    - The tool has to be registered in the LMS (admin or computing centre)
    - Only provides login, course and participants; the questionnaire has to run in Teamable
    - Differences between LMS have to be tested, Canvas-specific parts have to be replaced

## Desired workflow (LTI)

**Lecturers:**

1. Add "Team formation" as an activity in the Moodle course.
2. Open it and create the questionnaire in Teamable.
3. Start team formation once the students have answered.

**Students:**

1. Open "Team formation" in the Moodle course.
2. Fill in the questionnaire and return to Moodle.

Login, course and participant list come automatically via LTI. Nobody needs a separate account.

## Comparison table

| Option | Usability | Freshness | Effort | Flexibility | Dependencies |
| --- | --- | --- | --- | --- | --- |
| API integration | good | good | medium | medium | admin approval, token |
| CSV export/import | poor | poor | low | high | none |
| LMS plugin | very good | good | high | low | installation by the computing centre |
| LTI | good | good | low–medium | high | tool registration in the LMS |

## Conclusion and recommendation

**LTI is the recommended route.** The tool already uses LTI in Canvas (for authentication). Instead of a new integration, it mainly has to be adapted for Moodle. LTI offers the best combination of usability (no separate login), up-to-date data and independence from the LMS.

- **CSV** is easy to build but shifts the work to lecturers.
- **Moodle API** as a supplement for what LTI does not cover (e.g. creating teams as Moodle groups).
- **Moodle plugin** is ruled out: very costly and only for Moodle; we would have to rebuild almost everything.

## Sources

- [LTI 1.3 Core Specification (1EdTech)](https://www.imsglobal.org/spec/lti/v1p3/)
- [LTI Names and Role Provisioning Services (NRPS)](https://www.imsglobal.org/spec/lti-nrps/v2p0)
- [LTI Assignment and Grade Services (AGS)](https://www.imsglobal.org/spec/lti-ags/v2p0)
- [Moodle Docs: LTI and Moodle](https://docs.moodle.org/en/LTI_and_Moodle)
- [Moodle Docs: External tool](https://docs.moodle.org/en/External_tool)
- [Moodle Docs: Using web services](https://docs.moodle.org/en/Using_web_services)
- [Moodle Developer Docs: Plugin types](https://moodledev.io/docs/apis/plugintypes)
- [Canvas REST API](https://canvas.instructure.com/doc/api/)
