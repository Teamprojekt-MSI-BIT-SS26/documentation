# CI and branch protection

Every pull request in `teamable-backend`, `teamable-frontend`, `algorithms` and `teamable-dev-stack` runs a CI job named **`ci`**. The main branch (`master` in the backend, `main` in the other three) only accepts a merge through a pull request whose `ci` is green. This also applies to admins. The [deployment to the VM](vm-deployment.md) takes what is on the main branch, so only checked code reaches the VM.

!!! tip "In short"
    1. Open a pull request. The check **`ci`** starts by itself.
    2. Red? Open **Details** next to the check, look for the red step, and fix it [as below](#if-the-ci-fails).
    3. Merge only when `ci` is green and the branch is up to date with the main branch (button **Update branch**).

## What `ci` checks

| Repository | Workflow | Runs in | Steps |
|---|---|---|---|
| `teamable-backend` | [`run_tests.yml`](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-backend/blob/master/.github/workflows/run_tests.yml) | image `python:3.10.12` (as the Dockerfile) | Black, Pyright 1.1.414, missing migrations, Django tests |
| `teamable-frontend` | [`check.yml`](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-frontend/blob/main/.github/workflows/check.yml) | Node from `.nvmrc` (20.16.0, as the Dockerfile) | ESLint, TypeScript, Jest, `next build` |
| `algorithms` | [`run_tests.yml`](https://github.com/Teamprojekt-MSI-BIT-SS26/algorithms/blob/main/.github/workflows/run_tests.yml) | image `python:3.9.20` (as the Dockerfile) | Black (incl. notebooks), unit tests |
| `teamable-dev-stack` | [`ci.yml`](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack/blob/main/.github/workflows/ci.yml) | Ubuntu 24.04 | `docker compose config` with `.env.example`, ShellCheck for `deploy.sh`, syntax of `seed_attributes.py` |

All four run on pull requests, on pushes to the main branch and by hand (**Actions → CI → Run workflow**). They run on GitHub-hosted runners, never on the self-hosted runner of the VM.

The Python jobs run in the same image as the Dockerfile and not with `setup-python` on the runner: `ubuntu-latest` became Ubuntu 26.04, which has no builds of Python 3.9 and 3.10 any more. That was one of the reasons why the CI was red.

## Branch protection

Set by an admin in each repository under **Settings → Branches → Add branch protection rule**:

| Setting | Value |
|---|---|
| Branch name pattern | `master` (backend), `main` (the other three) |
| Require a pull request before merging | on; required approvals: 0 (see [below](#deliberately-relaxed-checks)) |
| Require status checks to pass before merging | on, check **`ci`** |
| Require branches to be up to date before merging | on |
| Do not allow bypassing the above settings | on (applies to admins too) |
| Allow force pushes / Allow deletions | off |

The check `ci` can only be selected after it has run once in the repository. So the pull request with the new workflow comes first, then the rule.

**Check:** a direct push to the main branch is rejected with `GH006: Protected branch update failed`, and the **Merge** button of a pull request with a red `ci` stays grey.

## If the CI fails

Open the run (**Details** next to the check), find the red step and run the same command locally:

| Repository | Red step | Locally |
|---|---|---|
| backend | Format (Black) | `black .` and commit the result |
| backend | Type check (Pyright) | `pip install pyright==1.1.414 && pyright` in the repository |
| backend | Missing migrations | `python manage.py makemigrations` in `src`, commit the new migration |
| backend | Tests | `DEBUG=TRUE LOCAL_DB=TRUE python manage.py test` in `src` |
| frontend | Lint / Type check / Unit tests / Build | `yarn lint`, `yarn tsc --noEmit`, `yarn test`, `yarn build` |
| algorithms | Format (Black) | `black .` with the version from `requirements.txt` (23.7.0) |
| algorithms | Tests | `python -m unittest discover tests` (needs a Git checkout, some tests read the commit) |
| dev-stack | Compose file | `cp .env.example .env && docker compose config --quiet`; usually a new variable is used in `docker-compose.yml` but missing in `.env.example` |
| dev-stack | ShellCheck | `shellcheck --severity=warning deploy.sh` |

- **Fix it on the branch** and push. The check runs again by itself.
- **Red although the code did not change** (runner image, a download failed): **Re-run failed jobs**. If it stays red, the workflow itself needs a fix. That is a normal pull request; it runs with the fixed workflow.
- **The main branch is red** after a merge: fix it right away in a pull request and do not deploy until it is green. The deployment does not check the CI by itself.
- **Do not switch off the protection** to get a merge through. If it is really necessary, write down the reason in the issue and switch it back on right after.

## Deliberately relaxed checks

| What | Why |
|---|---|
| Only Linux, no Windows/macOS jobs | The old Windows and macOS jobs only installed the requirements and tested nothing. Teamable runs in Linux containers. |
| Backend tests use SQLite, not PostgreSQL | `settings.py` switches to SQLite with `LOCAL_DB=TRUE`, no database service needed. Differences specific to PostgreSQL are not tested. |
| Backend integration tests of the team generation are skipped | They need a running algorithms API ([Local backend tests](../Backend-Integration/TESTS.md)). |
| Pyright: `reportIncompatibleMethodOverride` and `reportIncompatibleVariableOverride` off | In `pyrightconfig.json` since the original Teamable project; the reason is not documented. 26 lines in the backend skip the check with `# type: ignore`. |
| No type check in `algorithms` | It never had one. |
| No Cypress tests in the frontend | They need a running stack; the only spec is an example. |
| ShellCheck only from level "warning" | The two "info" notes in `deploy.sh` (SC2012, SC2013) are fine for its fixed file names and keys. |
| The Docker images are not built in the CI | Built only when deploying. If the build fails, `deploy.sh` changes nothing on the VM ([VM: Deployment](vm-deployment.md#if-a-deployment-fails)). |
| No required approval | The team is small, and the PO accepts the items. The [Definition of Done](../../prozess/definition-of-done.md) still asks for a second person (review or proofreading). |

## Before this change

Until December 2026, the CI was red in all three code repositories, and `teamable-dev-stack` had none ([TT 6.5](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/101)):

- **frontend:** `tsc` instead of `yarn tsc`, the command was not found.
- **backend:** 11 Pyright errors. The build job ran no tests at all, and `app/tests.py` was hidden by the package `app/tests/`, so its tests never ran.
- **algorithms:** Python 3.9 does not exist on `ubuntu-latest` (26.04) any more; 4 files were not formatted with Black.
- The workflows only ran on `push`, and no main branch was protected.
