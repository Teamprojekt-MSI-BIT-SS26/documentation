# Demo: Teamable lokal starten und die Teambildung vorführen

**Epic:** Epic 2 – Automate Team Generation  
**Gilt für:** [Teamgröße und Kriterien für die Teambildung festlegen](TEAMBILDUNG_EINSTELLUNGEN.md) (Branch `feature/team-formation-settings`)  
**Stand:** 23.11.2026

Schritt-für-Schritt-Anleitung, um Teamable lokal zu starten, sich einzuloggen und die Teambildung
vorzuführen. Die einmalige Einrichtung steht in [Teil C](#c-einmalige-einrichtung).

## Überblick

Teamable besteht lokal aus **drei Programmen**. Alle drei müssen gleichzeitig laufen, jedes in einem
**eigenen Terminal**:

| Nr. | Programm | Ordner | Adresse |
| --- | --- | --- | --- |
| 1 | Algorithmen-API | `C:\Master\Teamprojekt\algorithms` | `http://localhost:8001` |
| 2 | Backend | `C:\Master\Teamprojekt\teamable-backend\src` | `http://localhost:8000` |
| 3 | Frontend | `C:\Master\Teamprojekt\teamable-frontend` | `http://localhost:3000` |

```
Browser → Frontend (3000) → Backend (8000) → Algorithmen-API (8001)
```

Läuft eines davon nicht, funktioniert die Seite nicht oder nur teilweise. Ohne Algorithmen-API lädt
zum Beispiel alles, aber „Generate teams“ schlägt fehl.

### Zugangsdaten (nur lokale Demo-Daten)

| | |
| --- | --- |
| Login-Seite | `http://localhost:3000/accounts/login` |
| E-Mail | `lehrkraft@demo.local` |
| Passwort | `Teamable2026!` |

Dieser Benutzer ist Lehrkraft im Kurs „Testkurs Teambildung“ (24 Studierende). Angelegt wird er in
[Schritt C4](#c4-testkurs-und-demo-lehrkraft-anlegen).

## A. Starten

Jedes Mal, wenn du vorführen willst.

### A1. Branch prüfen

Die Funktion gibt es nur auf dem Branch `feature/team-formation-settings`. In VS Code öffnest du ein
Terminal über **Terminal → New Terminal**.

```powershell
cd C:\Master\Teamprojekt\teamable-frontend
git branch --show-current

cd C:\Master\Teamprojekt\teamable-backend
git branch --show-current
```

Die Ausgabe muss jeweils `feature/team-formation-settings` sein. Falls nicht:
`git switch feature/team-formation-settings`.

### A2. Terminal 1: Algorithmen-API starten

Ein **neues** Terminal öffnen (in VS Code das „+“ oben rechts im Terminal-Bereich):

```powershell
cd C:\Master\Teamprojekt\algorithms
.venv\Scripts\python manage.py runserver 8001
```

Fertig, wenn `Starting development server at http://127.0.0.1:8001/` erscheint. Das Terminal
**offen lassen**.

### A3. Terminal 2: Backend starten

Ein **weiteres** neues Terminal öffnen:

```powershell
cd C:\Master\Teamprojekt\teamable-backend\src
..\.venv\Scripts\python manage.py runserver 8000
```

Fertig, wenn `Starting development server at http://127.0.0.1:8000/` erscheint. Das Terminal
**offen lassen**.

### A4. Terminal 3: Frontend starten

Ein **weiteres** neues Terminal öffnen:

```powershell
cd C:\Master\Teamprojekt\teamable-frontend
npx next dev
```

Fertig, wenn `Ready in ...` bzw. `- Local: http://localhost:3000` erscheint. Das Terminal **offen
lassen**. Beim ersten Aufruf kompiliert Next.js die Seite noch, die erste Seite braucht deshalb ein
paar Sekunden.

!!! tip "Fehler zur Ausführungsrichtlinie"
    Zeigt PowerShell bei `npx` einen Fehler zur „Ausführungsrichtlinie“ (execution policy), nimm
    stattdessen `npx.cmd next dev`.

## B. Einloggen und vorführen

### B1. Einloggen

1. Im Browser `http://localhost:3000/accounts/login` öffnen.
2. Bei „Email“ `lehrkraft@demo.local` und bei „Password“ `Teamable2026!` eintragen.
3. Auf „Login“ klicken. Der Button ist grau, solange nicht beide Felder gültig ausgefüllt sind.

Du landest auf der Seite „Onboarding“ des Kurses (`http://localhost:3000/course/1/setup`).

### B2. Zur Team-Seite wechseln

Oben rechts auf **Manage Teams** klicken (daneben stehen „Onboarding“ und „Students“). Bei schmalem
Fenster ist die Leiste eingeklappt: dann oben rechts das Menü-Symbol (drei Striche) öffnen.

Es erscheint die Seite „Team sets“, am Anfang eventuell leer. Direkt erreichbar über
`http://localhost:3000/course/1/team-sets`.

### B3. Einstellungsdialog öffnen

Oben rechts auf **Generate teams** klicken. Der Dialog „Team formation settings“ öffnet sich, darunter
steht „24 students → 6 teams of 4 students“. Den gleichen Dialog gibt es auch auf der Seite
„Onboarding“ beim Schritt „Generate teams“.

### B4. Teamgröße vorführen

Im Feld „Team size“ verschiedene Werte eintippen und die Zeile darunter zeigen:

| Eingabe | Anzeige |
| --- | --- |
| `4` | „24 students → 6 teams of 4 students“ |
| `5` | „24 students → 5 teams: 4 × 5 students, 1 × 4 students“ (geht nicht auf, ein Team bekommt eine Person weniger) |
| `6` | „24 students → 4 teams of 6 students“ |
| `1` | Fehler: Ein Team braucht mindestens 2 Personen |
| `30` | Fehler: Teamgröße größer als die Anzahl der Studierenden |

Danach wieder `4` eintragen.

### B5. Validierung „kein Kriterium“ vorführen

Ohne Kriterium unten auf **Generate teams** klicken. Es erscheinen „Select at least one criterion.“
und „Please fix the highlighted settings.“. Es wird **nichts** abgeschickt, der Dialog bleibt offen.

### B6. Kriterien hinzufügen

Unter „Criteria“ nacheinander:

| Button | Einstellung |
| --- | --- |
| **+ Tokenism protection** | Attribute: Gender · Group to protect: female (6 students) · At least per team: 2 (steht schon drin) |
| **+ Cluster attribute** | Attribute: Time slot |
| **+ Distribute attribute** | Attribute: Programming experience |

Zu jeder Zeile steht eine kurze Erklärung. Die Zahl vorne (1., 2., 3.) ist die Priorität:
1 = am wichtigsten.

### B7. Weitere Validierungen vorführen (optional)

- **Gruppe zu klein:** In der Tokenism-Zeile die Gruppe auf „diverse (2 students)“ und „At least per
  team“ auf 3 stellen. Fehler: Die Gruppe hat nur 2 Personen, Schutz ist unmöglich. Danach wieder
  „female“ und 2 einstellen.
- **Widerspruch:** **+ Distribute attribute** klicken und „Time slot“ wählen. Fehler: Time slot
  kann nicht gleichzeitig verteilt und gebündelt werden. Die Zeile danach über das Papierkorb-Symbol
  löschen.

### B8. Priorität ändern

Die Reihenfolge per Drag & Drop (an den sechs Punkten links anfassen) oder mit den Pfeilen rechts
ändern. Für die Vorführung empfohlen:

1. Tokenism protection (Gender = female)
2. Cluster (Time slot)
3. Distribute (Programming experience)

### B9. Teams generieren

Unten auf **Generate teams** klicken. Nach ein paar Sekunden schließt sich der Dialog, und unten
rechts erscheint „Teams generated successfully“ mit dem Button „View“.

### B10. Ergebnis zeigen

Auf **View** klicken (oder in der Liste das neue Team-Set anklicken). Die Teams werden mit ihren
Mitgliedern angezeigt.

Was man erklären kann:

- Keine Frau ist die einzige Frau in einem Team (0 oder mindestens 2 pro Team).
- Die meisten Teams haben das gleiche Zeitfenster.
- Die Vorkenntnisse sind in den Teams gemischt.
- Je weiter unten ein Kriterium steht, desto eher darf der Algorithmus davon abweichen. Genau das ist
  die Priorisierung.

!!! tip "Andere Reihenfolge ausprobieren"
    Mit **Generate teams** den Dialog erneut öffnen. Die letzten Einstellungen sind noch da, so lässt
    sich direkt eine andere Reihenfolge ausprobieren.

### B11. Ausloggen (optional)

Oben rechts auf den Kreis mit dem Anfangsbuchstaben („L“) klicken und **Logout** wählen.

## C. Einmalige Einrichtung

Nur für einen neuen Rechner, andere Teammitglieder oder wenn die Datenbank gelöscht wurde. Auf dem
Demo-Rechner wurde das am 23.11.2026 bereits erledigt.

### C1. Python-Umgebungen

In `algorithms` und `teamable-backend` muss es je einen Ordner `.venv` mit den installierten Paketen
geben. Falls nicht, im jeweiligen Repository-Ordner:

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

### C2. Algorithmen-API einrichten

```powershell
cd C:\Master\Teamprojekt\algorithms
copy env\api.env.example env\.env
.venv\Scripts\python -m utils.api_auth <selbst-gewählter-Schlüssel>
.venv\Scripts\python manage.py migrate
```

Den ausgegebenen Hash in `env\.env` bei `API_AUTH_ALLOWED_KEYS` eintragen.

### C3. Backend einrichten

```powershell
cd C:\Master\Teamprojekt\teamable-backend
copy sample.env .env
```

In `.env` eintragen:

```
DEBUG=TRUE
TEAM_GENERATION_API_URL=http://localhost:8001/api/generate/teams/
TEAM_GENERATION_API_KEY=<derselbe Schlüssel wie in C2, im Klartext>
```

Dann:

```powershell
cd src
..\.venv\Scripts\python manage.py migrate
```

### C4. Testkurs und Demo-Lehrkraft anlegen

```powershell
cd C:\Master\Teamprojekt\teamable-backend\src
..\.venv\Scripts\python manage.py create_team_formation_test_course --instructor-email lehrkraft@demo.local --instructor-password Teamable2026!
```

Ausgabe: `Created course "Testkurs Teambildung" (id 1) with 24 students.`

!!! warning "Nur einmal ausführen"
    Jeder Aufruf legt einen **weiteren** Kurs an. Nach dem Login öffnet sich immer der erste Kurs des
    Benutzers.

### C5. Frontend einrichten

```powershell
cd C:\Master\Teamprojekt\teamable-frontend
copy sample.env .env
npx yarn@1.22.22 install --frozen-lockfile
```

Die `.env` enthält `BACKEND_BASE_URI=http://localhost:8000`.

## D. Beenden

In jedem der drei Terminals **Strg + C** drücken und „Batchvorgang abbrechen (J/N)?“ mit **J**
bestätigen. Kurs, Benutzer und generierte Teams bleiben in der Datenbank und sind beim nächsten Start
wieder da.

## E. Fehlerbehebung

| Problem | Lösung |
| --- | --- |
| `http://localhost:3000` lädt nicht | Läuft Terminal 3 (Frontend)? Steht dort ein Fehler? |
| Toast „Unable to login“ | Läuft Terminal 2 (Backend)? E-Mail und Passwort genau so eingegeben (Groß-/Kleinschreibung, Ausrufezeichen am Ende)? Gibt es den Benutzer? Sonst [C4](#c4-testkurs-und-demo-lehrkraft-anlegen) ausführen. |
| Nach dem Login „Authentication error“ | Der Benutzer ist in keinem Kurs. [C4](#c4-testkurs-und-demo-lehrkraft-anlegen) ausführen. |
| Dialog zeigt „The students and attributes of this course could not be loaded.“ | Backend läuft nicht oder ist nicht auf dem richtigen Branch ([A1](#a1-branch-prufen)). Danach das Backend neu starten (Strg + C, dann [A3](#a3-terminal-2-backend-starten)). |
| „Unable to generate teams“ mit „…could not be reached…“ oder „…is not configured…“ | Terminal 1 (Algorithmen-API) läuft nicht, oder der API-Schlüssel in `teamable-backend\.env` passt nicht ([C2](#c2-algorithmen-api-einrichten), [C3](#c3-backend-einrichten)). |
| „That port is already in use“ / „Port 3000 is in use“ | Das Programm läuft schon in einem anderen Terminal. Dieses benutzen oder dort mit Strg + C beenden und neu starten. |
| Statt des neuen Dialogs erscheint „Select a grade source“ | Frontend ist nicht auf dem richtigen Branch ([A1](#a1-branch-prufen)). Danach das Frontend neu starten. |
