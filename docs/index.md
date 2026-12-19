# Teamable – Team project MSI-BIT SS26

This is the documentation of the team project MSI-BIT in the summer semester 2026 at HTWG Konstanz.

## What is Teamable?

[Teamable](https://github.com/Teamable-Analytics) is an open-source tool from the University of
British Columbia (UBC) that forms student teams automatically. Lecturers rank criteria, for example
"no woman alone in a team" or "mix prior knowledge", and an algorithm forms the teams accordingly.

Teamable was originally built for **Canvas**. HTWG uses **Moodle**. Our goal: make Teamable usable
with Moodle at HTWG and independent of a specific LMS, and make team formation configurable for
lecturers.

## What we have done

| Area | Result | Details |
| --- | --- | --- |
| Analysis | Mapped the existing frontend and backend code and its Canvas integration. | [Current state](current-state/index.md) |
| LMS integration | Decision: LTI 1.3 for login and participant list, Moodle web services for everything else. Teams can be exported to Moodle as groups (local proof of concept). | [Research](research/lms-integration/index.md), [Implementation](implementation/lms-integration/index.md) |
| Algorithm | Compared the code with the papers, found 9 bugs and fixed the important ones, connected the algorithm to the backend. | [Algorithm overview](implementation/algorithm/index.md) |
| Team formation in the UI | Lecturers set team size, criteria and their priority, project preferences and friends/conflicts. | [Team formation settings](implementation/algorithm/team-formation-settings.md) |
| User interface | Consistent HTWG look, clear texts, error and empty states. | [UI consistency](implementation/frontend/ui-consistency.md) |
| Deployment | Full stack (Moodle, Teamable, algorithm service) locally with Docker and as a dev instance on the HTWG VM. | [Deployment](implementation/deployment/index.md) |
| Student input | Spike on where students' answers (preferences, friends/conflicts) should come from. | [Spike 5](research/student-data/index.md) |
| AI coding setup | Research on cheaper AI-assisted development for the team. | [AI coding setup](research/ai-coding-setup/index.md) |

## Where to start

- **New to the project?** Read [Algorithm: what we did in which sprint](implementation/algorithm/index.md)
  and [Spike 1: result](research/lms-integration/spike-1-result.md).
- **Want to run Teamable?** Start with [Local setup with Docker](implementation/deployment/local-docker-setup.md).
  For a quick demo of team formation, see [Demo](implementation/algorithm/demo.md).
- **Taking over the project?** See the open points in
  [Export teams to Moodle](implementation/lms-integration/moodle-group-export.md#limitations-and-next-steps)
  and the recommendation in [Spike 5](research/student-data/index.md).

## How this documentation is organised

| Section | Content |
| --- | --- |
| [Current state](current-state/index.md) | Analysis of the code we started with |
| [Research](research/index.md) | Spikes and research results: options, comparisons, decisions |
| [Implementation](implementation/index.md) | What we built, how to run it and how it works |
| [Process](process/index.md) | How we work: Definition of Done and the rules for this documentation |

Pages about code or setup show at the top when they were last checked. The rules for this
documentation are in [Documentation rules](process/documentation-rules.md).

## Code repositories

| Repository | Content |
| --- | --- |
| [teamable-backend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-backend) | Django backend, LTI, Moodle and Canvas integration |
| [teamable-frontend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-frontend) | Next.js frontend |
| [algorithms](https://github.com/Teamprojekt-MSI-BIT-SS26/algorithms) | Team formation algorithm as an API |
| [teamable-dev-stack](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack) | Docker setup for local development and the HTWG VM |
| [documentation](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation) | This documentation |
