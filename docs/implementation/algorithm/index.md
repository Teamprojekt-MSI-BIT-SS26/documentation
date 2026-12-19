# Algorithm: what we did in which sprint

**In short:** we first understood Teamable's team formation algorithm, then fixed it and got it running
locally, then connected it to the backend, and now made it configurable in the user interface.

```
Sprint 1          Sprint 2              Sprint 3              Sprint 4–5
Understand   →    Fix and run      →    Connect to the   →    Configure in the
                  locally               backend               user interface
```

## Starting point

- **What existed:** Teamable comes from UBC (University of British Columbia). The algorithm is based
  on two papers by Hui et al. (2022, 2025) and forms teams according to a **ranked list of criteria**,
  e.g. "first avoid tokenism, then mix prior knowledge".
- **Problem:** the code was tied to Canvas, but we use Moodle. It was unclear whether the algorithm
  worked at all.
- **What the research showed** ([comparison with the paper](../../research/algorithms/paper-implementation.md)):
  the core is implemented correctly. Through the interface, however, only **one** criterion worked
  (tokenism). We found [9 bugs](../../research/algorithms/bugs.md).
- **Decision:** keep using and fix the existing algorithm instead of writing a new one.

## Sprints

| Sprint | What we did | Why | Docs |
| --- | --- | --- | --- |
| **1** · until 22 Oct | Read the code and compared it with the papers. Collected bugs. | We had to know what the algorithm can do and whether it works before building on it. | [Paper comparison](../../research/algorithms/paper-implementation.md), [Bugs](../../research/algorithms/bugs.md) |
| **2** · until 5 Nov | Decoupled the algorithm from Canvas, ran it locally, fixed bugs 1–4, test run with 15 students. | Running without Canvas and with working criteria, it is the basis for everything else. | [Running locally](local-run.md), [Test run](test-run.md), [Handover](handover.md) |
| **3** · until 18 Nov | Connected the algorithm to the backend. The backend checks the results and stores the teams. | Only then can Teamable itself create teams, not just a script. | [Backend integration](../backend-integration/integration.md), [Tests](../backend-integration/tests.md) |
| **4** | The lecturer sets the team size and criteria in the user interface and sorts them by importance. | Lecturers should decide themselves how teams are formed. | [Team size and criteria](team-formation-settings.md), [Demo](demo.md) |
| **5** | Fixed bugs 5, 6 and 8 (TT 5.1). The lecturer sets project preferences and how friends and conflicts are handled in the user interface (US 5.2). | Project preferences and social information should work the way the lecturer wants for their course. | [Project preferences and friends/conflicts](project-preferences-and-friends.md), [Bugs](../../research/algorithms/bugs.md) |

## Next steps

- Start team formation with a button, with a loading indicator and feedback (user story 4.3).
- Decide on the data source for project preferences and relationships (see
  [Spike 5](../../research/student-data/index.md)); until then they only exist in the test data.
