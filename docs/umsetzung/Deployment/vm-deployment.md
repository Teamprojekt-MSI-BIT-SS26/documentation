# VM: Deployment

One click in GitHub updates the [dev instance on the HTWG VM](vm-setup.md) to the latest commit of `teamable-backend`, `teamable-frontend`, `algorithms` and `teamable-dev-stack`. Nobody has to log in to the VM.

!!! tip "In short"
    1. Merge **all** pull requests that belong together.
    2. In the repository `teamable-dev-stack`: [Actions → Deploy to VM → Run workflow](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack/actions/workflows/deploy.yml), branch `main`.
    3. Check that the run is green. A failed run opens an issue there ([what to do](#if-a-deployment-fails)); for an email, set **Watch → Custom → Issues** once.

    **Team rule:** whoever merges to `master`/`main` deploys afterwards.

| Topic | Details |
|---|---|
| Code | `deploy.sh` and `.github/workflows/deploy.yml` in [`teamable-dev-stack`](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack) |
| Deployed branches | `master` (backend), `main` (the other three) |
| Running version | summary of the [latest successful run](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack/actions/workflows/deploy.yml?query=is%3Asuccess) ([details](#start-a-deployment)) |
| Failures | open issue with the label [`deployment-failed`](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack/issues?q=is%3Aissue+label%3Adeployment-failed) |
| Runner | self-hosted GitHub Actions runner `htwg-vm` on the VM, label `teamable-vm` |
| Database backups | `/opt/teamable/backups`, the last 10 |

---

## Operation

### Start a deployment

**Actions → Deploy to VM → Run workflow** in `teamable-dev-stack`, branch `main`. Everyone with write access can do it, so the whole team; no personal token is needed.

- **Changes in several repositories:** merge all pull requests first, then deploy **once**. Do not deploy while only a part is merged.
- ***force*** rebuilds and restarts even without new commits. Needed after a change to `.env` or a [branch test](#test-a-branch-on-the-vm).
- **On the VM**, with the same checks and rollback: `./deploy.sh` in `/opt/teamable/teamable-dev-stack`, or `FORCE=1 ./deploy.sh`. If another deployment is running, it waits up to 15 minutes and then fails.

**Which version runs on the VM:** the summary of the [latest successful run](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack/actions/workflows/deploy.yml?query=is%3Asuccess) lists the commit of each repository. Failed runs do not change it, unless the rollback failed too. It does not show deployments started on the VM and [branch tests](#test-a-branch-on-the-vm).

### Block deployments

In `teamable-dev-stack`: **Actions → Deploy to VM → ⋯ → Disable workflow**, e.g. during a branch test. **Enable workflow** turns it back on.

### Test a branch on the VM

[Block the deployments](#block-deployments) first; they would fail anyway while a checkout is on another branch.

```bash
cd /opt/teamable/teamable-dev-stack
# only if the branch has database migrations: backup first
docker compose exec -T db sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' \
  | gzip > /opt/teamable/backups/before-branch-test.sql.gz

git -C teamable-backend fetch
git -C teamable-backend switch my-branch
docker compose up -d --build web && docker compose restart gateway
# … test …
git -C teamable-backend switch master
```

Then enable the workflow and deploy with ***force***. Without it, the container of the tested branch can keep running, because the deployment only compares commits.

Migrations of the tested branch stay in the database after switching back. If `master` does not work with them, [restore the backup](#if-a-deployment-fails) from before the test.

### Changes that stay manual

| Change | What to do |
|---|---|
| Image of a database, Moodle or nginx | Can migrate data, so the deployment stops. Update by hand: [VM setup 15.4](vm-setup.md#154-stack-files), [15.5](vm-setup.md#155-another-moodle-version) |
| New variable in `.env` | Add it on the VM ([VM setup 15.4](vm-setup.md#154-stack-files)), then deploy with *force* |
| `host-nginx.conf`, `teamable-proxy.conf` | Copy them, needs `sudo`: [VM setup, section 6](vm-setup.md#6-host-nginx) |

---

## If a deployment fails

- **Issue:** opens in `teamable-dev-stack` with a link to the run and closes with the next successful deployment.
- **Run:** red, with the cause in the `::error::` lines at the top. The README shows the status of the last run as a badge.
- **Runner offline:** no issue opens. The job stays "Queued", and GitHub [cancels it after 24 hours](https://docs.github.com/en/actions/reference/limits). So check that your run really starts.
- **Run cancelled:** no issue opens either, and the VM may be between two versions. Deploy again with *force*.

Open the run (link in the issue). The `::error::` line at the top says what happened. Except for "Manual action needed", the VM still runs the previous version.

| Message | What to do |
|---|---|
| "failed before the running stack was touched" | Usually a build error: see the log of the step *Deploy*, fix it in a pull request, deploy again |
| "`<repo>` is on `<branch>`, not on …" | Someone [tests a branch](#test-a-branch-on-the-vm). Ask, switch back, deploy with *force* |
| "has local changes to tracked files" | Look at them on the VM (`git -C <repo> diff`). Put wanted changes in a pull request, discard the rest (`git -C <repo> checkout -- .`), deploy with *force* |
| "The image of a database, Moodle or nginx changed" | [Update by hand](#changes-that-stay-manual), then deploy |
| "required variable … is missing" | [Add it to `.env` on the VM](#changes-that-stay-manual), then deploy |
| "was rolled back" | The new version does not start: see the service logs in the run, fix it in a pull request. If migrations ran, check the database |
| "Manual action needed" | Old and new version are both unhealthy: see below |
| Run stays "Queued" | Runner offline. On the VM in `~/actions-runner`: `sudo ./svc.sh status`, `sudo ./svc.sh start`; log: `journalctl -u 'actions.runner.*' -n 100` |

??? note "Manual action needed: repair the stack on the VM"
    ```bash
    cd /opt/teamable/teamable-dev-stack
    docker compose ps
    docker compose logs --tail 100 web frontend algorithms
    ```

    Fix the cause ([troubleshooting of the VM setup](vm-setup.md#troubleshooting)), then start the stack with `docker compose up -d && docker compose restart gateway`, or deploy again.

??? note "Restore the database after a broken migration"
    Use the newest backup in `/opt/teamable/backups`. Its name contains the date and the backend commit that ran before. The backend checkout must be on this commit or an older one, otherwise `web` migrates the database again on start.

    ```bash
    cd /opt/teamable/teamable-dev-stack
    docker compose stop web
    docker compose exec -T db sh -c 'dropdb -U "$POSTGRES_USER" "$POSTGRES_DB" && createdb -U "$POSTGRES_USER" "$POSTGRES_DB"'
    gunzip -c /opt/teamable/backups/teamable-db-<date>-<commit>.sql.gz \
      | docker compose exec -T db sh -c 'psql -q -U "$POSTGRES_USER" "$POSTGRES_DB"'
    docker compose start web
    docker compose restart gateway
    ```

---

## How it works

```mermaid
flowchart LR
    subgraph GH["GitHub"]
        USR["Run workflow<br/>(by hand)"] --> WF
        WF["workflow Deploy to VM<br/>(teamable-dev-stack)"]
        WF -->|"on failure"| ISS["issue deployment-failed"]
    end

    subgraph VM["HTWG VM (only reachable via VPN)"]
        RUN["self-hosted runner<br/>label teamable-vm"] -->|"deploy.sh"| STACK["Compose project teamable-dev<br/>/opt/teamable/teamable-dev-stack"]
    end

    RUN -->|"HTTPS, outgoing only:<br/>polls for jobs"| WF
```

The click creates a job in GitHub. The runner on the VM picks it up and runs `deploy.sh`, which switches to the new version only if it builds and goes back if it does not become healthy ([details](#what-a-deployment-does)).

Only one deployment runs at a time. If several are waiting, GitHub keeps the newest and cancels the others; nothing is lost, because every run deploys the latest commit of all four repositories.

### What a deployment does

| Step | `deploy.sh` | If it fails |
|---|---|---|
| 1. Check | All four checkouts are on their default branch and have no changes to tracked files. Untracked files such as `.env` are not touched | Stops, nothing changed |
| 2. Update | Fast-forward to the latest commits. Nothing new: stops here, unless *force* is ticked | Checkouts go back |
| 3. Configuration | `docker compose config` works. Stops if an image of `db`, `moodle-db`, `moodle`, `moodle-cron` or `gateway` changed ([stays manual](#changes-that-stay-manual)). Warns about variables missing in `.env` and changed host nginx files | Checkouts go back |
| 4. Build | Keeps the running images as `:rollback`, then builds `web`, `frontend` and `algorithms` | Checkouts go back |
| 5. Backup | `pg_dump` of the Teamable database | Checkouts go back |
| 6. Switch | `docker compose up -d`, restart of the gateway. `web` runs its migrations on start | Rollback |
| 7. Health check | For up to 5 minutes: the four services run, `/admin/login/` and `/` answer, `web` reaches `algorithms`. Again after 20 seconds, to catch crashes after the start | Rollback |

Up to step 5, the old version keeps running, untouched. The **rollback** resets the checkouts, starts the `:rollback` images (a missing one is rebuilt) and checks the health again. The run is red in any case.

**Limits of the rollback:**

- **Database migrations are not undone.** The old version then runs on the migrated schema. That usually works for added tables and columns, not for removed or renamed ones; in that case, [restore the backup](#if-a-deployment-fails).
- If the VM was already broken before, the rollback is broken too ("Manual action needed").

### Why by hand

The runner only looks for **waiting jobs**, not for new commits. A merge or a schedule could create the job too; we decided against both:

- **Changes that belong together would go live one by one.** Many features need a pull request in the backend and one in the frontend. A deployment after the first merge would combine the new backend with the old frontend, or the other way round.
- **The rollback does not catch that.** The health check only tests whether the services start and answer, not whether they fit together. The run would be green.
- **A trigger on merge needs a token.** To start the workflow in `teamable-dev-stack`, the app repositories would need a personal access token, bound to one person and renewed regularly. A schedule works without a token, but still has the first two problems.

### Why a runner on the VM

The VM is only reachable via the HTWG VPN, but outgoing HTTPS is allowed ([VM setup, section 0](vm-setup.md#0-before-you-start)).

| Approach | Assessment |
|---|---|
| **Self-hosted runner on the VM** | **Chosen:** only outgoing HTTPS; runs, logs and failures are visible in GitHub |
| GitHub-hosted runner with SSH | VPN access and an SSH key would have to be stored in GitHub |
| Webhook to the VM | Needs a port reachable from the internet |
| Cron job with `git pull` on the VM | No log and no notification in GitHub: nobody sees a failure |

!!! warning "Public repository"
    GitHub [advises against self-hosted runners in public repositories](https://docs.github.com/en/actions/reference/security/secure-use#hardening-for-self-hosted-runners), because a pull request from a fork could run code on them. `teamable-dev-stack` is public. We cover the risk: workflows from forks need [approval](#repository-settings-of-teamable-dev-stack), and `deploy.yml` has no trigger for pull requests ([workflow](#workflow)). Members with write access could still run other code on the runner; we trust the team here.

---

## One-time setup

Already done. Needed again only for a new VM or runner, with admin rights on `teamable-dev-stack`, SSH access and a running stack ([VM setup](vm-setup.md)).

### Runner on the VM

Open `teamable-dev-stack` → **Settings → Actions → Runners → New self-hosted runner** (Linux, x64). The page shows the download commands and a registration token, valid for one hour. On the VM, as the user that owns `/opt/teamable` and is in the group `docker`:

```bash
mkdir ~/actions-runner && cd ~/actions-runner
# the "Download" commands from the GitHub page (curl … tar xzf …)

./config.sh --unattended \
  --url https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack \
  --token <token from the GitHub page> \
  --name htwg-vm --labels teamable-vm

sudo ./svc.sh install "$USER"     # systemd service, starts on boot
sudo ./svc.sh start
sudo ./svc.sh status              # active (running)
```

GitHub then lists the runner `htwg-vm` as **Idle**.

- **Requirements:** outgoing HTTPS to `github.com` and `*.actions.githubusercontent.com`; `python3`, `curl` and `git` on the VM.
- **Security:** the group `docker` means root rights on the VM, so register the runner only for `teamable-dev-stack`. It keeps its credentials in `~/actions-runner`; keep the folder private.

### Repository settings of `teamable-dev-stack`

- [x] **Settings → Actions → General → Approval for running fork pull request workflows from contributors:** *Require approval for all external contributors* (2026-12-16).
- [ ] **Settings → Branches:** protect `main` (pull request required). Open in all four repositories, planned in [TT 6.5](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/101).

### Workflow

`deploy.yml` only has the trigger `workflow_dispatch` (by hand) and skips the job on any branch other than `main`. Never add a `pull_request` trigger: the runner must only run code from `main`. The app repositories need no workflow and no secret.

### First run

**Run workflow** on `main` with *force*. It builds and restarts the stack once and must be green.
