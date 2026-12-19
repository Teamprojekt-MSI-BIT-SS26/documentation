# Documentation rules

Agreed rules for this documentation. They apply until the end of the project. Please check them
before you open a pull request.

## Language

- All pages are in **English**. There are no German copies of pages.
- Quotes, UI texts and error messages stay as they are (e.g. a German Moodle error message).

## Structure

The documentation has four sections. Each folder has an `index.md` with a short overview of its
pages.

| Folder | Content |
| --- | --- |
| `docs/current-state/` | Analysis of the code we started with |
| `docs/research/<topic>/` | Spikes and research: options, comparison, recommendation |
| `docs/implementation/<area>/` | What we built: setup, usage, interface, open points |
| `docs/process/` | How we work as a team |

- The **navigation is fixed** in `mkdocs.yml` (`nav:`). It is not sorted alphabetically.
- **Every page is in the navigation** and linked from the `index.md` of its folder. A page that is
  not in `nav:` makes the build fail.
- A research topic links to its implementation and the other way round.

## File names

- **Lowercase kebab-case** in English: `moodle-group-export.md`, `team-formation-settings.md`.
  No capital letters, umlauts, spaces or underscores.
- Folder names follow the same rule: `lms-integration/`, `backend-integration/`.
- No language suffixes such as `_EN` or `_DE`.
- A numeric prefix is only used for pages that are meant to be read in order
  (`research/ai-coding-setup/01-overview.md`).
- The overview page of a folder is always `index.md`.

## Page layout

1. `# Title` as the only first-level heading.
2. For pages about code or setup: the **last checked** note (see below).
3. If useful, a short metadata block: epic, user story or ticket, repositories and branches.
4. Content, ending with open points or next steps where there are any.

## Last checked note

Every page that describes **code or setup** (code analysis, setup guides, implementation pages,
deployment) shows at the top when it was last checked against the code or setup:

```markdown
# Page title

!!! info "Last checked: 2026-12-19"
    Checked against: `teamable-backend` @ `183a36c`. Update this date whenever you check the page against the current code or setup ([rules](../../process/documentation-rules.md#last-checked-note)).
```

- The date is in the format `YYYY-MM-DD`.
- "Checked against" names the repository and the commit or branch, or the system (e.g. HTWG Moodle
  4.5). Leave it out if it is not known.
- Update the date when you have **checked** the page against the current code or setup, not only
  when you fix a typo.
- Pages without code or setup (e.g. pure comparisons of options, the Definition of Done) do not need
  the note.

## Links and images

- Link to other pages with relative paths to the `.md` file: `[Demo](../algorithm/demo.md)`.
- Before opening a pull request, run `mkdocs build --strict` (see below). It fails on broken links,
  missing anchors and pages that are not in the navigation.

## Run the documentation locally

Requirements: Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve                     # http://127.0.0.1:8000, reloads on every change
mkdocs build --strict            # same check as the GitHub Action
```

## Add or change a page

1. Create the file in the right folder, following the rules for file names.
2. Add it to `nav:` in `mkdocs.yml` and to the `index.md` of its folder.
3. Add the last checked note if the page is about code or setup.
4. Run `mkdocs build --strict`.
5. Open a pull request to `main`. After the merge, a GitHub Action builds and publishes the site on
   [GitHub Pages](https://teamprojekt-msi-bit-ss26.github.io/documentation/).
