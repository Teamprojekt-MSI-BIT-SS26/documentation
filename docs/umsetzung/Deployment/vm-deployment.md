# VM: Automatic deployment

!!! info "What this is about"
    After a merge to the default branch of `teamable-backend`, `teamable-frontend`, `algorithms` or `teamable-dev-stack`, the [dev instance on the HTWG VM](vm-setup.md) updates itself: no one has to pull, rebuild and restart by hand any more. This page explains how it works, how the team notices a failed deployment, how it is set up once and what to do if a deployment fails.

    **Code:** `deploy.sh` and `.github/workflows/deploy.yml` in [`teamable-dev-stack`](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack); a short trigger workflow `.github/workflows/deploy-vm.yml` in each of the three app repositories.

| | |
|---|---|
| Runs | [Actions → Deploy to VM](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack/actions/workflows/deploy.yml) in `teamable-dev-stack` |
| Failures | open issue with the label [`deployment-failed`](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-dev-stack/issues?q=is%3Aissue+label%3Adeployment-failed) in `teamable-dev-stack` |
| Runner | self-hosted GitHub Actions runner `htwg-vm` on the VM, label `teamable-vm` |
| Deployed branches | `master` (backend), `main` (frontend, algorithms, dev stack) |
| Database backups | `/opt/teamable/backups`, the last 10 deployments |

---

## 1. How it works

```mermaid
flowchart LR
    subgraph GH["GitHub"]
        APP["merge to master/main in<br/>backend, frontend or algorithms"] -->|"trigger workflow<br/>VM_DEPLOY_TOKEN"| WF
        STK["merge to main in<br/>teamable-dev-stack"] --> WF
        WF["workflow Deploy to VM<br/>(teamable-dev-stack)"]
        WF -->|"on failure"| ISS["issue deployment-failed"]
    end

    subgraph VM["HTWG VM (only reachable via VPN)"]
        RUN["self-hosted runner<br/>label teamable-vm"] -->|"deploy.sh"| STACK["Compose project teamable-dev<br/>/opt/teamable/teamable-dev-stack"]
    end

    RUN -->|"HTTPS, outgoing only:<br/>polls for jobs"| WF
```

1. A merge to the default branch of an app repository runs its trigger workflow `Deploy to VM`. It starts the workflow `Deploy to VM` in `teamable-dev-stack` with a token that may do nothing else. A merge to `main` of `teamable-dev-stack` starts the workflow directly.
2. The job runs on the **self-hosted runner on the VM**. The runner is a service on the VM that asks GitHub for jobs over outgoing HTTPS; GitHub never connects to the VM.
3. The job runs `deploy.sh`, which updates all four checkouts in `/opt/teamable/teamable-dev-stack` to the latest commit and switches to the new version only if it builds and becomes healthy (section 2).
4. If the job fails, an issue opens in `teamable-dev-stack` (section 3).

Every deployment takes the latest commit of **all four** repositories, no matter which one triggered it. So the deployments are serialized (one at a time), and if several merges happen while one runs, only the newest waiting one runs afterwards; GitHub cancels the others, which is expected and shows as "cancelled", not as a failure.

### Why a runner on the VM

The VM is only reachable via the HTWG VPN, and the RZ firewall only lets SSH in from there. Outgoing HTTPS is allowed (section 0 of the [VM setup](vm-setup.md#0-before-you-start)). That rules out the usual "GitHub connects to the server" approaches:

| Approach | Why not |
|---|---|
| GitHub-hosted runner deploys via SSH | Reaches the VM only through the VPN: VPN access and an SSH key with HTWG credentials would have to be stored in GitHub |
| Webhook from GitHub to the VM | Needs a port reachable from the internet |
| Cron job on the VM that pulls (`git pull` every few minutes) | Works without GitHub, but nobody sees a failure; there is no log in GitHub and no notification |
| **Self-hosted runner on the VM** | Only outgoing HTTPS; runs, logs and failures are visible in GitHub; GitHub's own notifications and issues work. Chosen |

GitHub says that self-hosted runners [should almost never be used for public repositories](https://docs.github.com/en/actions/reference/security/secure-use#hardening-for-self-hosted-runners), because anyone can open a pull request from a fork and run code on the runner. `teamable-dev-stack` is public. We keep the runner anyway, because the risk is covered: workflows from forks need approval (section 4.2), and `deploy.yml` only runs code from `main` (section 4.4).

---

## 2. What a deployment does

`deploy.sh` in `teamable-dev-stack`, in this order. Up to step 5, the running version is not touched at all.

1. **Checks the checkouts.** Each of the four checkouts must be on its default branch and have no changes to tracked files. Otherwise the deployment stops with a message, so that a branch someone is testing on the VM is never overwritten (section 5.3). Untracked files such as `.env`, `docker-compose.override.yml`, the LTI keys and the backend `.dockerignore` are not touched.
2. **Updates the checkouts** with `git fetch` and a fast-forward merge. If nothing is new, it stops here ("nothing to deploy").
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
- **Trigger failed:** if the trigger workflow in an app repository fails (e.g. token expired, section 4.3), the person who merged gets GitHub's usual email about a failed workflow, and the merge commit shows a red cross.

A **cancelled** run is not a failure (section 1). If the runner is offline, the jobs wait in the queue as "Queued" and fail after 24 hours; check the runner (section 6).

Before a Sprint Review, check that the last run is green and no `deployment-failed` issue is open.

---

## 4. One-time setup

Needs admin rights on the four repositories (for the token: an organization owner) and SSH access to the VM. The [VM setup](vm-setup.md) must be complete, and the stack must run.

### 4.1 Runner on the VM

The runner runs as the same user that owns `/opt/teamable` and is in the group `docker` ([VM setup, section 2](vm-setup.md#2-install-docker)). Membership in `docker` means root rights on the VM; that is why the runner is only registered for `teamable-dev-stack` and the workflow only runs code from `main` (section 4.4).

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
- **Settings → Branches:** protect `main` (pull request required), as in the other repositories. A merge to `main` is a deployment.

### 4.3 Token for the trigger workflows

The trigger workflows in the app repositories need a token to start the workflow in `teamable-dev-stack`. It may only do that:

1. GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**
2. Name: `vm-deploy-trigger`. **Resource owner:** `Teamprojekt-MSI-BIT-SS26` (the organization; if it asks, an owner approves the token). **Expiration:** end of the semester.
3. **Repository access:** *Only select repositories* → `teamable-dev-stack`.
4. **Permissions → Repository permissions → Actions:** *Read and write*. Nothing else (Metadata: read is added automatically).
5. Store it as an organization secret: organization → **Settings → Secrets and variables → Actions → New organization secret**, name `VM_DEPLOY_TOKEN`, **Repository access:** *Selected repositories* → `teamable-backend`, `teamable-frontend`, `algorithms`. Without organization rights: the same secret in each of the three repositories (**Settings → Secrets and variables → Actions**).

The token is never written to a repository. With it, someone can only start, rerun or cancel workflows of `teamable-dev-stack`, not change code. Secrets are not passed to workflows from forks.

**Renewal:** when the token expires, the trigger workflows fail (section 3). Create a new token as above and replace the value of `VM_DEPLOY_TOKEN`; then start a deployment by hand (section 5.1).

### 4.4 Workflows

Already in the repositories:

| Repository | File | Trigger |
|---|---|---|
| `teamable-dev-stack` | `.github/workflows/deploy.yml` | merge to `main`, start by a trigger workflow or by hand |
| `teamable-backend` | `.github/workflows/deploy-vm.yml` | merge to `master` |
| `teamable-frontend` | `.github/workflows/deploy-vm.yml` | merge to `main` |
| `algorithms` | `.github/workflows/deploy-vm.yml` | merge to `main` |

`deploy.yml` has no `pull_request` trigger, and none may be added: the runner on the VM must only run code that is on `main`.

### 4.5 First run

In `teamable-dev-stack`: **Actions → Deploy to VM → Run workflow**, branch `main`, tick *force*. The run builds and restarts the stack once and must be green. Then merge a small change in an app repository and check that a run starts by itself.

---

## 5. Operation

### 5.1 Start a deployment by hand

**Actions → Deploy to VM → Run workflow** in `teamable-dev-stack`. Without *force*, it does nothing if all four checkouts are up to date. With *force*, it rebuilds and restarts anyway, e.g. after a change to `.env`.

Or on the VM, with the same checks and rollback:

```bash
cd /opt/teamable/teamable-dev-stack
./deploy.sh              # FORCE=1 ./deploy.sh rebuilds without new commits
```

A deployment from GitHub waits until one by hand has finished, and the other way round.

### 5.2 Pause automatic deployments

**Actions → Deploy to VM → ⋯ → Disable workflow** in `teamable-dev-stack`. Merges then do not change the VM; the trigger workflows in the app repositories still run and stay green. **Enable workflow** turns it back on; then start a deployment by hand to catch up.

### 5.3 Test a branch on the VM

Pause the deployments first (5.2). Otherwise every deployment fails with "`<repo>` is on `<branch>`, not on `master`/`main`", until the checkout is back on its branch:

```bash
cd /opt/teamable/teamable-dev-stack
git -C teamable-backend switch my-branch
docker compose up -d --build web && docker compose restart gateway
# … test …
git -C teamable-backend switch master
```

Then enable the workflow again and start a deployment by hand.

### 5.4 Changes that stay manual

- Images of databases, Moodle and nginx ([VM setup 15.5](vm-setup.md#155-another-moodle-version)): the deployment stops (section 2, step 3).
- New variables in `.env`: add them on the VM ([VM setup 15.4](vm-setup.md#154-stack-files)), then deploy by hand.
- `host-nginx.conf`, `teamable-proxy.conf`: copy them as in [section 6 of the VM setup](vm-setup.md#6-host-nginx).

---

## 6. If a deployment fails

Open the run (link in the issue). The `::error::` line at the top says what happened:

| Message | State of the VM | What to do |
|---|---|---|
| "failed before the running stack was touched" | previous version, unchanged | Fix the cause in a pull request (build error: log of the step *Deploy*); the next merge deploys again |
| "`<repo>` is on `<branch>`, not on …" | unchanged | Someone tests a branch on the VM (5.3). Ask, then switch back |
| "has local changes to tracked files" | unchanged | `git -C <repo> status` and `git diff` on the VM. Put wanted changes in a pull request, then `git -C <repo> checkout -- .` |
| "The image of a database, Moodle or nginx changed" | unchanged | Do the update by hand ([VM setup 15.4, 15.5](vm-setup.md#154-stack-files)), then deploy by hand |
| "required variable … is missing" | unchanged | Add the variable to `.env` on the VM (15.4) |
| "was rolled back. The VM runs the previous version again" | previous version | The new version does not start. Cause in the log lines of the services in the run; fix it in a pull request. If migrations ran, check the database (below) |
| "the previous version does not either. Manual action needed" | broken | See below |
| Run stays "Queued" | unchanged | Runner offline: on the VM `cd ~/actions-runner && sudo ./svc.sh status`, if needed `sudo ./svc.sh start`; log: `journalctl -u 'actions.runner.*' -n 100` |
| Trigger workflow: "Secret VM_DEPLOY_TOKEN is missing" or `HTTP 401`/`403` | unchanged | Token missing or expired (4.3) |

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
