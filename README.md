# Documentation

Project documentation of the team project MSI-BIT SS26 (Teamable), built with
[MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and published on GitHub Pages:
https://teamprojekt-msi-bit-ss26.github.io/documentation/

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve                     # http://127.0.0.1:8000
mkdocs build --strict            # same check as the GitHub Action
```

## Rules

- All pages are in English.
- File and folder names: lowercase kebab-case (`moodle-group-export.md`), overview page per folder is `index.md`.
- Every page is in `nav:` in `mkdocs.yml` and linked from its folder's `index.md`.
- Pages about code or setup start with a "Last checked: YYYY-MM-DD" note.

Details: [docs/process/documentation-rules.md](docs/process/documentation-rules.md)

## Add a page

1. Create the Markdown file in the right folder under `docs/`.
2. Add it to `nav:` in `mkdocs.yml` and to the folder's `index.md`.
3. Run `mkdocs build --strict`.
4. Open a PR to `main`. After the merge, a GitHub Action builds and deploys automatically.
