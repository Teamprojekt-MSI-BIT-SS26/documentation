# VM: Deployment

!!! info "What this is about"
    With one click in GitHub, the [dev instance on the HTWG VM](vm-setup.md) updates itself to the latest commit of `teamable-backend`, `teamable-frontend`, `algorithms` and `teamable-dev-stack`: no one has to log in, pull, rebuild and restart by hand any more. A merge alone does not deploy: whoever merges to `master`/`main` starts a deployment afterwards (section 5.1). This page explains how it works, how the team notices a failed deployment, how it is set up once and what to do if a deployment fails.

    **Code:** `deploy.sh` and `.github/workflows/deploy.yml` in [`teamable-dev-stack`](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack).

| | |
|---|---|
| Start and runs | [Actions → Deploy to VM → Run workflow](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack/actions/workflows/deploy.yml) in `teamable-dev-stack` |
| Failures | open issue with the label [`deployment-failed`](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack/issues?q=is%3Aissue+label%3Adeployment-failed) in `teamable-dev-stack` |
| Runner | self-hosted GitHub Actions runner `htwg-vm` on the VM, label `teamable-vm` |
| Deployed branches | `master` (backend), `main` (frontend, algorithms, dev stack) |
| Running version | summary of the latest successful run (section 5.1) |
| Database backups | `/opt/teamable/backups`, the last 10 deployments |

---

## 1. How it works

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

1. Someone starts the workflow `Deploy to VM` in `teamable-dev-stack` by hand (section 5.1).
2. The job runs on the **self-hosted runner on the VM**. The runner is a service on the VM that asks GitHub for jobs over outgoing HTTPS; GitHub never connects to the VM.
3. The job runs `deploy.sh`, which updates all four checkouts in `/opt/teamable/teamable-dev-stack` to the latest commit and switches to the new version only if it builds and becomes healthy (section 2).
4. If the job fails, an issue opens in `teamable-dev-stack` (section 3).

Every deployment takes the latest commit of **all four** repositories, so one run brings all merges since the last deployment to the VM. The deployments are serialized (one at a time); if several runs are started while one runs, only the newest waiting one runs afterwards. GitHub cancels the others, which is expected and shows as "cancelled", not as a failure.

### Why by hand

The runner asks GitHub for jobs all the time, so why does someone still have to click? The runner only looks for **waiting jobs**, not for new commits. A job only exists once something starts the workflow. That could also be a merge or a schedule; we decided against both:

- **Changes that belong together would go live one by one.** Many features change the backend and the frontend, in two pull requests that are merged one after the other. A deployment after the first merge would put the new backend next to the old frontend, or the other way round.
- **The rollback does not catch that.** The health check (section 2, step 7) only tests whether the services start and answer, not whether frontend and backend fit together. Each part is healthy on its own, so the run would be green and the VM would keep a broken combination.
- **A trigger on merge needs a token.** The workflow is in `teamable-dev-stack`. To start it after a merge in one of the app repositories, that repository would need a personal access token, which is bound to the account of one person and has to be renewed regularly. A schedule in `teamable-dev-stack` would work without it, but has the same problem with changes that belong together.

Started by hand, the deployment runs when all parts of a change are merged. That only works if everyone waits for that moment (team rule, section 5.1).

### Why a runner on the VM

The VM is only reachable via the HTWG VPN, and the RZ firewall only lets SSH in from there. Outgoing HTTPS is allowed (section 0 of the [VM setup](vm-setup.md#0-before-you-start)). That rules out the usual "GitHub connects to the server" approaches:

| Approach | Why not |
|---|---|
| GitHub-hosted runner deploys via SSH | Reaches the VM only through the VPN: VPN access and an SSH key with HTWG credentials would have to be stored in GitHub |
| Webhook from GitHub to the VM | Needs a port reachable from the internet |
| Cron job on the VM that pulls (`git pull` every few minutes) | Works without GitHub, but nobody sees a failure; there is no log in GitHub and no notification |
| **Self-hosted runner on the VM** | Only outgoing HTTPS; runs, logs and failures are visible in GitHub; GitHub's own notifications and issues work. Chosen |

GitHub says that self-hosted runners [should almost never be used for public repositories](https://docs.github.com/en/actions/reference/security/secure-use#hardening-for-self-hosted-runners), because anyone can open a pull request from a fork and run code on the runner. `teamable-dev-stack` is public. We keep the runner anyway, because the risk is covered: workflows from forks need approval (section 4.2), and `deploy.yml` has no trigger for pull requests (section 4.3). Members with write access can run code from any branch on the runner; we trust the team here.

---

## 2. What a deployment does

`deploy.sh` in `teamable-dev-stack`, in this order. Up to step 5, the running version is not touched at all.

1. **Checks the checkouts.** Each of the four checkouts must be on its default branch and have no changes to tracked files. Otherwise the deployment stops with a message, so that a branch someone is testing on the VM is never overwritten (section 5.3). Checkouts that were checked before may already be updated then, although nothing was built; the next deployment therefore needs *force* (section 6). Untracked files such as `.env`, `docker-compose.override.yml`, the LTI keys and the backend `.dockerignore` are not touched.
2. **Updates the checkouts** with `git fetch` and a fast-forward merge. If nothing is new, it stops here ("nothing to deploy"). It compares the commits of the checkouts, not the running containers; *force* skips this check.
3. **Checks the configuration**: `docker compose config` must work (all required variables in `.env`). Variables that are in `.env.example` but not in `.env` show up as a warning. If the image of `db`, `moodle-db`, `moodle`, `moodle-cron` or `gateway` changed, the deployment stops: such a change can migrate a database and stays a manual step ([VM setup 15.4 and 15.5](vm-setup.md#154-stack-files)). A changed `host-nginx.conf` or `teamable-proxy.conf` is deployed, but shows a warning, because the host nginx needs `sudo` ([VM setup, section 6](vm-setup.md#6-host-nginx)).
4. **Keeps the running images** as `<image>:rollback`, then **builds** `web`, `frontend` and `algorithms` while the old version keeps running. If the build fails, the checkouts go back to the previous commits and the VM keeps running the old version, unchanged.
5. **Backs up** the Teamable database (`pg_dump`) to `/opt/teamable/backups`.
6. **Switches**: `docker compose up -d`, then restarts the gateway ([VM setup 15.3](vm-setup.md#153-application-code)). Migrations of the backend run on the start of `web`.
7. **Checks the health**, for up to 5 minutes: `gateway`, `web`, `frontend` and `algorithms` run, `/admin/login/` answers `200`, `/` answers `2xx`/`3xx`, and `web` gets an answer from `algorithms`. It checks again after 20 seconds, to catch containers that crash right after starting.
8. **If it is not healthy: rollback.** It prints the state and the last log lines of the four services into the run log, resets the checkouts to the previous commits, retags the `:rollback` images and starts them again (no rebuild; a service without a `:rollback` image is rebuilt from the previous commit), and checks the health again. The run fails in either case.

### Limits of the rollback

- **Database migrations are not undone.** If the new backend version migrated the database and then failed, the old version runs on the migrated schema. That usually works for added tables and columns, not for removed or renamed ones. Then restore the backup from step 5 (section 6).
- The rollback only covers what the deployment changed. If the VM was broken before, the rollback is broken too; the run log then says "manual action needed".
- Moodle and its database are never updated automatically (step 3).

---

## 3. How the team notices a failure

- **Issue:** a failed deployment opens the issue "Deployment to the VM failed" with the label `deployment-failed` in `teamable-dev-stack`, with a link to the run. Further failures add a comment to the same issue; the next successful deployment closes it. Everyone who watches `teamable-dev-stack` (**Watch → All Activity**, or **Custom → Issues**) gets an email. Watch the repository once, everyone in the team.
- **Run:** the run in [Actions → Deploy to VM](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack/actions/workflows/deploy.yml) is red. Its summary shows which commits were deployed and whether it rolled back; the log shows the cause, with `::error::` lines at the top of the run page.
- **Badge:** the README of `teamable-dev-stack` shows the status of the last run.

A **cancelled** run is not a failure (section 1). If the runner is offline, the job waits in the queue as "Queued", and GitHub [cancels it after 24 hours](https://docs.github.com/en/actions/reference/limits). No issue opens in this case, so whoever starts a deployment checks that it runs; if not, check the runner (section 6).

Before a Sprint Review, check that the last run is green and no `deployment-failed` issue is open.

---

## 4. One-time setup

Needs admin rights on `teamable-dev-stack` and SSH access to the VM. The [VM setup](vm-setup.md) must be complete, and the stack must run.

### 4.1 Runner on the VM

The runner runs as the same user that owns `/opt/teamable` and is in the group `docker` ([VM setup, section 2](vm-setup.md#2-install-docker)). Membership in `docker` means root rights on the VM; that is why the runner is only registered for `teamable-dev-stack` and the workflow is only started on `main` (section 4.3).

In GitHub: `teamable-dev-stack` → **Settings → Actions → Runners → New self-hosted runner**, Linux, x64. The page shows the commands to download the runner, with the current version and a registration token that is valid for one hour. On the VM:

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

The registration token is only used once and is not stored anywhere else. The runner keeps its own credentials in `~/actions-runner` (`.credentials`, `.runner`); keep the folder private.

The runner needs outgoing HTTPS to `github.com` and `*.actions.githubusercontent.com`, as allowed for `git clone` already. It also needs `python3`, `curl` and `git` on the VM (Ubuntu Server has them, plus section 1 of the VM setup). Check in GitHub: the runner `htwg-vm` is listed as **Idle**.

### 4.2 Repository settings of `teamable-dev-stack`

- **Settings → Actions → General → Approval for running fork pull request workflows from contributors:** *Require approval for all external contributors*. The repository is public; without approval, a pull request from a fork could run a workflow on the runner of the VM. Done (2026-12-16).
- **Settings → Branches:** protect `main` (pull request required), because the next deployment runs what is on `main`. Not done yet in any of the four repositories; planned in [TT 6.5](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/101).

### 4.3 Workflow

Already in `teamable-dev-stack`: `.github/workflows/deploy.yml`, started by hand only (`workflow_dispatch`). The app repositories need no workflow and no secret for the deployment.

`deploy.yml` has no `push` or `pull_request` trigger, and no `pull_request` trigger may be added: the runner on the VM must only run code that is on `main`. GitHub does not enforce this for a start by hand: **Run workflow** offers every branch, so always leave it on `main`.

### 4.4 First run

In `teamable-dev-stack`: **Actions → Deploy to VM → Run workflow**, branch `main`, tick *force*. The run builds and restarts the stack once and must be green.

---

## 5. Operation

### 5.1 Start a deployment by hand

**Team rule:** whoever merges to `master`/`main` in one of the four repositories starts a deployment afterwards, so that the VM always runs the latest version.

If a change consists of pull requests in several repositories, merge all of them first, then deploy **once**. Every run takes the latest commit of all four repositories, so do not start one while only a part of such a change is merged.

**Actions → Deploy to VM → Run workflow** in `teamable-dev-stack`, branch `main`. Everyone with write access to `teamable-dev-stack` can start it, which is the whole team; it does not depend on one person's account or token. Without *force*, it does nothing if all four checkouts are up to date. With *force*, it rebuilds and restarts anyway, e.g. after a change to `.env`.

Or on the VM, with the same checks and rollback:

```bash
cd /opt/teamable/teamable-dev-stack
./deploy.sh              # FORCE=1 ./deploy.sh rebuilds without new commits
```

A deployment from GitHub waits until one on the VM has finished, and the other way round, for up to 15 minutes; then it fails.

**Which version runs on the VM:** open the latest successful run in [Actions → Deploy to VM](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack/actions/workflows/deploy.yml?query=is%3Asuccess). Its summary lists the commit of each of the four repositories after the run. A failed run does not change this: the VM still runs, or runs again after the rollback, the version of the latest successful run, unless the rollback failed too (section 6). If the run says "No new commits, nothing deployed", the table shows the checkouts; after a branch test or a stop in step 1, only a run with *force* makes sure that the containers match. Not shown in GitHub: a deployment started with `./deploy.sh` on the VM; its output shows the commits.

### 5.2 Block deployments

**Actions → Deploy to VM → ⋯ → Disable workflow** in `teamable-dev-stack`. Then no one can start a deployment from GitHub, e.g. while someone tests a branch on the VM (5.3). **Enable workflow** turns it back on.

### 5.3 Test a branch on the VM

Block the deployments first (5.2). Otherwise every deployment fails with "`<repo>` is on `<branch>`, not on `master`/`main`", until the checkout is back on its branch:

```bash
cd /opt/teamable/teamable-dev-stack
git -C teamable-backend switch my-branch
docker compose up -d --build web && docker compose restart gateway
# … test …
git -C teamable-backend switch master
```

Then enable the workflow again and start a deployment **with *force*** (5.1), to get back to the latest version. Without *force*, the deployment can find nothing new in the checkouts and leave the container of the tested branch running.

### 5.4 Changes that stay manual

- Images of databases, Moodle and nginx ([VM setup 15.5](vm-setup.md#155-another-moodle-version)): the deployment stops (section 2, step 3).
- New variables in `.env`: add them on the VM ([VM setup 15.4](vm-setup.md#154-stack-files)), then deploy (5.1), with *force* if the new commits are already deployed.
- `host-nginx.conf`, `teamable-proxy.conf`: copy them as in [section 6 of the VM setup](vm-setup.md#6-host-nginx).

---

## 6. If a deployment fails

Open the run (link in the issue). The `::error::` line at the top says what happened:

| Message | State of the VM | What to do |
|---|---|---|
| "failed before the running stack was touched" | previous version, unchanged | Fix the cause in a pull request (build error: log of the step *Deploy*); then deploy again (5.1) |
| "`<repo>` is on `<branch>`, not on …" | unchanged | Someone tests a branch on the VM (5.3). Ask, switch back, then deploy with *force* |
| "has local changes to tracked files" | unchanged | `git -C <repo> status` and `git diff` on the VM. Put wanted changes in a pull request, then `git -C <repo> checkout -- .` and deploy with *force* |
| "The image of a database, Moodle or nginx changed" | unchanged | Do the update by hand ([VM setup 15.4, 15.5](vm-setup.md#154-stack-files)), then deploy by hand |
| "required variable … is missing" | unchanged | Add the variable to `.env` on the VM (15.4) |
| "was rolled back. The VM runs the previous version again" | previous version | The new version does not start. Cause in the log lines of the services in the run; fix it in a pull request. If migrations ran, check the database (below) |
| "the previous version does not either. Manual action needed" | broken | See below |
| Run stays "Queued" | unchanged | Runner offline: on the VM `cd ~/actions-runner && sudo ./svc.sh status`, if needed `sudo ./svc.sh start`; log: `journalctl -u 'actions.runner.*' -n 100` |

**Manual action needed.** On the VM:

```bash
cd /opt/teamable/teamable-dev-stack
docker compose ps
docker compose logs --tail 100 web frontend algorithms
```

Fix the cause as in the [troubleshooting of the VM setup](vm-setup.md#troubleshooting), then start the stack (`docker compose up -d && docker compose restart gateway`) or deploy by hand (5.1).

**Restore the database** from before the deployment, if a migration broke the data. Replace the file name with the newest backup in `/opt/teamable/backups` (the name contains the date and the backend commit that ran before):

```bash
cd /opt/teamable/teamable-dev-stack
docker compose stop web
docker compose exec -T db sh -c 'dropdb -U "$POSTGRES_USER" "$POSTGRES_DB" && createdb -U "$POSTGRES_USER" "$POSTGRES_DB"'
gunzip -c /opt/teamable/backups/teamable-db-<date>-<commit>.sql.gz \
  | docker compose exec -T db sh -c 'psql -q -U "$POSTGRES_USER" "$POSTGRES_DB"'
docker compose start web
docker compose restart gateway
```

The backend checkout must be on the commit from the file name (or older), otherwise `web` migrates the database again on start.
