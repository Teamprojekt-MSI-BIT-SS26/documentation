# Demo: run Teamable locally and show team formation

!!! info "Last checked: 2026-11-23"
    Checked against: branch `feature/team-formation-settings`. Update this date whenever you check the page against the current code or setup ([rules](../../process/documentation-rules.md#last-checked-note)).

**Epic:** Epic 2 – Automate Team Generation  
**Applies to:** [Set team size and criteria for team formation](team-formation-settings.md) (branch `feature/team-formation-settings`)

Step-by-step guide to run Teamable locally, log in and demonstrate team formation. The one-time
setup is in [part C](#c-one-time-setup).

## Overview

Locally, Teamable consists of **three programs**. All three have to run at the same time, each in its
**own terminal**:

| No. | Program | Folder | Address |
| --- | --- | --- | --- |
| 1 | Algorithm API | `C:\Master\Teamprojekt\algorithms` | `http://localhost:8001` |
| 2 | Backend | `C:\Master\Teamprojekt\teamable-backend\src` | `http://localhost:8000` |
| 3 | Frontend | `C:\Master\Teamprojekt\teamable-frontend` | `http://localhost:3000` |

```
Browser → Frontend (3000) → Backend (8000) → Algorithm API (8001)
```

If one of them is not running, the page does not work or only partly works. Without the algorithm
API, for example, everything loads, but "Generate teams" fails.

### Credentials (local demo data only)

| | |
| --- | --- |
| Login page | `http://localhost:3000/accounts/login` |
| Email | `lehrkraft@demo.local` |
| Password | `Teamable2026!` |

This user is the lecturer of the course "Testkurs Teambildung" (24 students). It is created in
[step C4](#c4-create-the-test-course-and-the-demo-lecturer).

## A. Start

Every time you want to give the demo.

### A1. Check the branch

The feature only exists on the branch `feature/team-formation-settings`. In VS Code you open a
terminal via **Terminal → New Terminal**.

```powershell
cd C:\Master\Teamprojekt\teamable-frontend
git branch --show-current

cd C:\Master\Teamprojekt\teamable-backend
git branch --show-current
```

The output must be `feature/team-formation-settings` in both cases. If not:
`git switch feature/team-formation-settings`.

### A2. Terminal 1: start the algorithm API

Open a **new** terminal (in VS Code the "+" at the top right of the terminal panel):

```powershell
cd C:\Master\Teamprojekt\algorithms
.venv\Scripts\python manage.py runserver 8001
```

Done when `Starting development server at http://127.0.0.1:8001/` appears. **Leave the terminal
open.**

### A3. Terminal 2: start the backend

Open **another** new terminal:

```powershell
cd C:\Master\Teamprojekt\teamable-backend\src
..\.venv\Scripts\python manage.py runserver 8000
```

Done when `Starting development server at http://127.0.0.1:8000/` appears. **Leave the terminal
open.**

### A4. Terminal 3: start the frontend

Open **another** new terminal:

```powershell
cd C:\Master\Teamprojekt\teamable-frontend
npx next dev
```

Done when `Ready in ...` or `- Local: http://localhost:3000` appears. **Leave the terminal open.**
On the first visit Next.js still compiles the page, so the first page takes a few seconds.

!!! tip "Execution policy error"
    If PowerShell shows an error about the "execution policy" for `npx`, use `npx.cmd next dev`
    instead.

## B. Log in and give the demo

### B1. Log in

1. Open `http://localhost:3000/accounts/login` in the browser.
2. Enter `lehrkraft@demo.local` under "Email" and `Teamable2026!` under "Password".
3. Click "Login". The button is grey as long as both fields are not filled in correctly.

You land on the course's "Onboarding" page (`http://localhost:3000/course/1/setup`).

### B2. Go to the team page

Click **Manage Teams** at the top right (next to it are "Onboarding" and "Students"). In a narrow
window the bar is collapsed: then open the menu icon (three lines) at the top right.

The "Team sets" page appears, possibly empty at first. It can also be reached directly via
`http://localhost:3000/course/1/team-sets`.

### B3. Open the settings dialog

Click **Generate teams** at the top right. The dialog "Team formation settings" opens, below it is
"24 students → 6 teams of 4 students". The same dialog also exists on the "Onboarding" page in the
step "Generate teams".

### B4. Show the team size

Type different values into the "Team size" field and show the line below:

| Input | Display |
| --- | --- |
| `4` | "24 students → 6 teams of 4 students" |
| `5` | "24 students → 5 teams: 4 × 5 students, 1 × 4 students" (does not divide evenly, one team gets one person less) |
| `6` | "24 students → 4 teams of 6 students" |
| `1` | Error: a team needs at least 2 people |
| `30` | Error: team size larger than the number of students |

Then enter `4` again.

### B5. Show the "no criterion" validation

Click **Generate teams** at the bottom without a criterion. "Select at least one criterion." and
"Please fix the highlighted settings." appear. **Nothing** is sent, the dialog stays open.

### B6. Add criteria

Under "Criteria", one after the other:

| Button | Setting |
| --- | --- |
| **+ Tokenism protection** | Attribute: Gender · Group to protect: female (6 students) · At least per team: 2 (already filled in) |
| **+ Cluster attribute** | Attribute: Time slot |
| **+ Distribute attribute** | Attribute: Programming experience |

Each row has a short explanation. The number at the front (1., 2., 3.) is the priority:
1 = most important.

### B7. Show further validations (optional)

- **Group too small:** in the tokenism row, set the group to "diverse (2 students)" and "At least per
  team" to 3. Error: the group only has 2 people, protection is impossible. Then set "female" and 2
  again.
- **Contradiction:** click **+ Distribute attribute** and choose "Time slot". Error: time slot cannot
  be distributed and clustered at the same time. Then delete the row with the bin icon.

### B8. Change the priority

Change the order by drag and drop (grab the six dots on the left) or with the arrows on the right.
Recommended for the demo:

1. Tokenism protection (Gender = female)
2. Cluster (Time slot)
3. Distribute (Programming experience)

### B9. Generate teams

Click **Generate teams** at the bottom. After a few seconds the dialog closes and "Teams generated
successfully" with the button "View" appears at the bottom right.

### B10. Show the result

Click **View** (or click the new team set in the list). The teams are shown with their members.

What you can explain:

- No woman is the only woman in a team (0 or at least 2 per team).
- Most teams have the same time slot.
- Prior knowledge is mixed within the teams.
- The further down a criterion is, the more the algorithm may deviate from it. That is exactly the
  prioritisation.

!!! tip "Try a different order"
    Open the dialog again with **Generate teams**. The last settings are still there, so you can try
    a different order straight away.

### B11. Log out (optional)

Click the circle with the initial ("L") at the top right and choose **Logout**.

## C. One-time setup

Only for a new computer, other team members or if the database was deleted. On the demo computer
this was already done on 23 Nov 2026.

### C1. Python environments

`algorithms` and `teamable-backend` each need a `.venv` folder with the installed packages. If not,
run in the respective repository folder:

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

### C2. Set up the algorithm API

```powershell
cd C:\Master\Teamprojekt\algorithms
copy env\api.env.example env\.env
.venv\Scripts\python -m utils.api_auth <key-of-your-choice>
.venv\Scripts\python manage.py migrate
```

Enter the printed hash in `env\.env` under `API_AUTH_ALLOWED_KEYS`.

### C3. Set up the backend

```powershell
cd C:\Master\Teamprojekt\teamable-backend
copy sample.env .env
```

Enter in `.env`:

```
DEBUG=TRUE
TEAM_GENERATION_API_URL=http://localhost:8001/api/generate/teams/
TEAM_GENERATION_API_KEY=<the same key as in C2, in plain text>
```

Then:

```powershell
cd src
..\.venv\Scripts\python manage.py migrate
```

### C4. Create the test course and the demo lecturer

```powershell
cd C:\Master\Teamprojekt\teamable-backend\src
..\.venv\Scripts\python manage.py create_team_formation_test_course --instructor-email lehrkraft@demo.local --instructor-password Teamable2026!
```

Output: `Created course "Testkurs Teambildung" (id 1) with 24 students.`

!!! warning "Run only once"
    Every call creates **another** course. After login, the user's first course always opens.

### C5. Set up the frontend

```powershell
cd C:\Master\Teamprojekt\teamable-frontend
copy sample.env .env
npx yarn@1.22.22 install --frozen-lockfile
```

The `.env` contains `BACKEND_BASE_URI=http://localhost:8000`.

## D. Stop

Press **Ctrl + C** in each of the three terminals and confirm "Terminate batch job (Y/N)?" with **Y**.
Course, users and generated teams stay in the database and are there again at the next start.

## E. Troubleshooting

| Problem | Solution |
| --- | --- |
| `http://localhost:3000` does not load | Is terminal 3 (frontend) running? Does it show an error? |
| Toast "Unable to login" | Is terminal 2 (backend) running? Email and password entered exactly like this (upper/lower case, exclamation mark at the end)? Does the user exist? Otherwise run [C4](#c4-create-the-test-course-and-the-demo-lecturer). |
| "Authentication error" after login | The user is not in any course. Run [C4](#c4-create-the-test-course-and-the-demo-lecturer). |
| Dialog shows "The students and attributes of this course could not be loaded." | The backend is not running or not on the right branch ([A1](#a1-check-the-branch)). Then restart the backend (Ctrl + C, then [A3](#a3-terminal-2-start-the-backend)). |
| "Unable to generate teams" with "…could not be reached…" or "…is not configured…" | Terminal 1 (algorithm API) is not running, or the API key in `teamable-backend\.env` does not match ([C2](#c2-set-up-the-algorithm-api), [C3](#c3-set-up-the-backend)). |
| "That port is already in use" / "Port 3000 is in use" | The program is already running in another terminal. Use that one, or stop it there with Ctrl + C and start it again. |
| "Select a grade source" appears instead of the new dialog | The frontend is not on the right branch ([A1](#a1-check-the-branch)). Then restart the frontend. |
