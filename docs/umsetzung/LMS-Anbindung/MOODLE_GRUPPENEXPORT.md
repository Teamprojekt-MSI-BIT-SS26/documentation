# Teams als Gruppen nach Moodle exportieren

**Epic:** Epic 1 – Kursdaten und Kriterien unabhängig vom LMS importieren  
**Technical Task 5.3:** Moodle-Gruppenexport über Token: lokaler Proof of Concept ([#82](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/82), Teilaufgaben [#87](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/87), [#88](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/88), [#89](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/89), [#90](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/90))  
**Baut auf:** [Teams aus Teamable als Gruppen in Moodle](../../recherche/LMS-Anbindung/moodle-upgrade-oauth2.md), Lösungsweg A (Web Service + Token der Lehrperson)

Der Code liegt in zwei Repositories:

| Repository | Inhalt |
| --- | --- |
| [teamable-backend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-backend) | Token speichern und prüfen, Export über die Moodle-Web-Services |
| [teamable-frontend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-frontend) | Export-Button für Moodle, Dialog für das Token |

## Ergebnis

Lehrende exportieren ein Team-Set aus Teamable mit einem Klick als Gruppen in ihren Moodle-Kurs.
Dafür geben sie einmal ihr persönliches Moodle-Web-Service-Token in Teamable ein. Teamable
speichert es verschlüsselt und verwendet es für alle weiteren Exporte.

In Moodle entsteht pro Team-Set eine **Gruppierung** mit einer **Gruppe pro Team**. Die
Studierenden des Teams sind Mitglieder der Gruppe.

| Moodle-Objekt | Name | Inhalt |
| --- | --- | --- |
| Gruppierung | Name des Team-Sets, z. B. `Projektteams` | Beschreibung „Created by Teamable“, enthält alle Gruppen des Exports |
| Gruppe | `<Team-Set>: <Team>`, z. B. `Projektteams: Team 1` | die Studierenden des Teams |

Der Teamname wird mit dem Namen des Team-Sets kombiniert, weil Gruppennamen im ganzen Kurs
eindeutig sein müssen. Zwei Team-Sets mit „Team 1“ würden sonst kollidieren.


## Einrichtung

### 1. Einrichtung in Moodle

Als Admin in Moodle 4.5, Menüs auf Englisch wie im lokalen Moodle. Lokal eingerichtet; an der
HTWG muss das Rechenzentrum diese Schritte übernehmen.

1. **Web Services aktivieren:** *Site administration → General → Advanced features → Enable web
   services*.
2. **REST aktivieren:** *Site administration → Server → Web services → Manage protocols* → REST
   einschalten.
3. **Dienst anlegen:** *Site administration → Server → Web services → External services → Add*:

    | Feld | Wert |
    | --- | --- |
    | Name | `Teamable` |
    | Short name | `teamable` |
    | Enabled | ja |
    | Authorised users only | **nein**, sonst erzeugt Moodle das Token nicht automatisch |

4. **Funktionen hinzufügen:** Beim Dienst auf *Functions* → *Add functions*. Der Export
   braucht genau diese sieben:

    ```text
    core_webservice_get_site_info
    core_group_create_groupings
    core_group_create_groups
    core_group_assign_grouping
    core_group_add_group_members
    core_group_delete_groups
    core_group_delete_groupings
    ```

    `core_webservice_get_site_info` prüft beim Speichern, wem das Token gehört. Die beiden
    `delete`-Funktionen räumen einen abgebrochenen Export wieder auf.

5. **Rechte für Lehrende:** Moodle erzeugt das Token auf der Seite *Security keys* nur,
   wenn die Person auf **Systemebene** `moodle/webservice:createtoken` und `webservice/rest:use`
   hat. 

    !!! note "Lokaler Stand"
        Im lokalen Moodle haben zusätzlich alle angemeldeten Nutzenden (Rolle *Authenticated
        user*) beide Rechte. Dann können auch Studierende ein Token erzeugen, damit aber keine
        Gruppen anlegen, weil ihnen `moodle/course:managegroups` fehlt (siehe
        [Students cannot create groups](../../recherche/LMS-Anbindung/moodle-api-key-problem.md#students-cannot-create-groups)).

6. **Rolle im Kurs:** Die Lehrperson muss im Kurs *Teacher* (`editingteacher`) sein. Die Rolle
   hat `moodle/course:managegroups` zum Anlegen der Gruppen und `moodle/course:manageactivities`,
   an dem Moodle beim LTI-Launch die Rolle `Instructor` festmacht. Mit *Student* schickt Moodle
   `Learner`, und Teamable legt die Person als Studierende an.

!!! warning "Gegenüber der bisherigen Anfrage ans RZ"
    Die [Liste in der Moodle-API-Recherche](../../recherche/LMS-Anbindung/moodle-api.md#request-to-the-computing-centre)
    enthält `core_group_delete_groupings` noch nicht. Für das Aufräumen nach einem abgebrochenen
    Export wird sie gebraucht. Alle Funktionen der Liste, die nicht zum Export gehören (Kurse,
    Teilnehmende, Abstimmungen, Feedback, Noten), sind für diesen Task nicht nötig.

### 2. Einrichtung in Teamable

| Was | Wo | Hinweis |
| --- | --- | --- |
| Migration `0010_moodle_token` | Backend | Legt die Tabelle für die Tokens an. Im Docker-Container läuft `migrate` beim Start automatisch (`scripts/runserver.sh`), sonst `python manage.py migrate` in `src`. |
| `MOODLE_TOKEN_KEY` | `.env` des Backends | Fernet-Schlüssel, mit dem die Tokens verschlüsselt werden. Pflicht, wenn `DEBUG` nicht `TRUE` ist. Mit `DEBUG=TRUE` wird er aus `SECRET_KEY` abgeleitet. |
| Organisation vom Typ `MOODLE` | Backend | Entsteht beim ersten LTI-Launch aus Moodle automatisch. `lms_api_url` ist die Moodle-Adresse aus dem Launch (`iss`), an die auch die Web-Service-Aufrufe gehen. |
| `MOODLE_INTERNAL_URL` | `.env` des Backends, optional | Nur wenn das Backend Moodle unter einer anderen Adresse erreicht als der Browser, z. B. lokal in Docker. |

Schlüssel erzeugen:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

!!! danger "Schlüssel nicht wechseln"
    Mit einem anderen `MOODLE_TOKEN_KEY` lassen sich die gespeicherten Tokens nicht mehr
    entschlüsseln. Mit `DEBUG=TRUE` gilt das auch, wenn sich `SECRET_KEY` ändert. Siehe
    [Grenzen](#grenzen-und-nachste-schritte).

## Token

### Wie die Lehrperson das Token bekommt

Der Dialog in Teamable erklärt es in drei Schritten:

1. In Moodle auf das Profilbild klicken.
2. *Preferences → Security keys* öffnen.
3. Beim Dienst „Teamable“ auf *Reset* klicken. Moodle zeigt den neuen Schlüssel nur einmal
   an, also sofort kopieren.

Ist der Dienst für alle freigegeben und hat die Person die beiden Systemrechte, legt Moodle das
Token beim Öffnen der Seite automatisch an. Ein so erzeugtes Token läuft nicht ab.

### Was Teamable mit dem Token macht

| Schritt | Umsetzung |
| --- | --- |
| Prüfen | Beim Speichern ruft das Backend `core_webservice_get_site_info` auf. Die zurückgegebene Moodle-Nutzer-ID muss zur Lehrperson aus dem LTI-Launch passen (`CourseMember.lms_id` mit Rolle Instructor in diesem Kurs). Sonst: „This token belongs to a different Moodle user.“ |
| Speichern | Modell `MoodleToken`, eines pro Teamable-Nutzer und Organisation. Das Token ist mit Fernet verschlüsselt (`encrypted_token`), der Schlüssel liegt nicht in der Datenbank. Ein neues Token ersetzt das alte. |
| Übertragen | Nur im Request-Body, nie in der URL. Das Frontend speichert es nicht. |
| Verwenden | Nur für Kurse, in denen die Person in Teamable Instructor ist (`IsCourseInstructor`). Exportiert wird immer in den Moodle-Kurs, aus dem der Teamable-Kurs per LTI angelegt wurde (`Course.lms_course_id`). |
| Löschen | `DELETE /api/v1/courses/{id}/moodle-token/`. Lehnt Moodle das Token mit `invalidtoken` ab, löscht das Backend es selbst. In Moodle lässt es sich zusätzlich jederzeit zurücksetzen (*Reset*). |

In Moodle gilt das Token für alle Kurse der Lehrperson. Moodle prüft bei jedem Aufruf die Rechte
der Person im jeweiligen Kurs.

## Schnittstelle

Alle Endpunkte verlangen, dass die Person im Kurs Instructor ist.

**Token speichern:** `POST /api/v1/courses/{id}/moodle-token/`

```json
{ "token": "0123456789abcdef0123456789abcdef" }
```

**Token löschen:** `DELETE /api/v1/courses/{id}/moodle-token/`

Beide antworten mit `400 {"error": "Course is not a Moodle course"}`, wenn die Organisation des
Kurses nicht vom Typ `MOODLE` ist.

**Team-Set exportieren:** `POST /api/v1/courses/{id}/export_team_to_lms/`. Den Endpunkt gab es
schon für Canvas; er wählt den Weg jetzt nach dem LMS-Typ der Organisation.

```json
{ "team_set": 3 }
```

Fehler kommen einheitlich als `{"error": "<Text für die Anzeige>", "code": "<Code>"}`:

| `code` | Status | Bedeutung | Frontend |
| --- | --- | --- | --- |
| `moodle_token_missing` | 400 | Für diese Person ist noch kein Token gespeichert | öffnet den Token-Dialog |
| `moodle_token_invalid` | 400 | Token gehört einer anderen Moodle-Person, oder Moodle akzeptiert es nicht mehr (dann bereits gelöscht) | öffnet den Token-Dialog mit dem Grund |
| `invalidparameter` | 400 | Moodle lehnt den Export ab, meist weil die Namen schon existieren oder jemand nicht mehr eingeschrieben ist | Toast mit der Meldung |
| `no_teams` | 400 | Das Team-Set hat keine Teams | Toast |
| `connection_failed` | 502 | Moodle ist nicht erreichbar | Toast |
| andere Moodle-Codes, z. B. `nopermissions`, `accessexception` | 400 | Fehlendes Recht im Kurs oder Funktion nicht im Dienst | Toast mit „Moodle error: …“ |

Moodle meldet Fehler mit HTTP-Status 200 und `errorcode` im Body. Der Client in
`app/moodle/web_service.py` erkennt das und wirft `MoodleWebServiceError`.

## Sonderfälle

Verhalten laut Code. Die Fälle sind noch nicht systematisch getestet ([#90](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/90)).

| Fall | Verhalten |
| --- | --- |
| Erster Export ohne Token | Dialog öffnet sich, nach dem Speichern startet der Export automatisch. |
| Token einer anderen Person eingegeben | Wird nicht gespeichert: „This token belongs to a different Moodle user. Please enter your own token.“ |
| Token in Moodle zurückgesetzt | Moodle antwortet mit `invalidtoken`. Das Backend löscht das gespeicherte Token, der Dialog fragt nach einem neuen. |
| Gleiches Team-Set ein zweites Mal exportiert | Moodle lehnt die Gruppierung ab („Grouping with the same name already exists in the course“, `invalidparameter`). Es wird nichts angelegt. Meldung: „The team set may have been exported already …“ |
| Gruppe mit gleichem Namen existiert schon | Moodle lehnt die Gruppen ab. Das Backend löscht die gerade angelegte Gruppierung wieder. |
| Studierende nicht mehr im Moodle-Kurs eingeschrieben | `core_group_add_group_members` lehnt ab („Only enrolled users may be members of groups“). Das Backend löscht Gruppen und Gruppierung wieder. |
| Studierende ohne Moodle-ID (`lms_id` leer, z. B. von Hand angelegt) | Werden übersprungen, ihre Gruppe bleibt ohne sie. Keine Meldung. |
| Teamable aus Moodle als Studierende/r gestartet | Kein Zugriff auf den Kurs (403), das Frontend zeigt „Course not found“. Siehe [Fehlersuche](#fehlersuche). |
| Moodle nicht erreichbar | Status 502, nichts wird angelegt. |

**Aufräumen:** Moodle kennt keine Transaktion über mehrere Aufrufe. Schlägt ein Schritt nach dem
Anlegen der Gruppierung fehl, löscht das Backend die schon angelegten Gruppen und die Gruppierung
(`_remove_partial_export`). Schlägt auch das fehl, bleiben die Reste in Moodle stehen; der Fehler
beim Aufräumen wird nicht gemeldet.

## Änderungen

### teamable-backend

| Datei | Änderung |
| --- | --- |
| `src/app/models/moodle_token.py` | neu: Modell `MoodleToken`, Token verschlüsselt mit Fernet |
| `src/app/migrations/0010_moodle_token.py` | neu: Tabelle, eindeutig pro Nutzer und Organisation |
| `src/app/moodle/web_service.py` | neu: Client für `webservice/rest/server.php`, verschachtelte Parameter, Fehlererkennung |
| `src/app/moodle/export_team.py` | neu: Token prüfen und speichern, Export, Aufräumen bei Fehlern |
| `src/app/views/course.py` | `export_team_to_lms` wählt Moodle oder Canvas; neuer Endpunkt `moodle-token` (POST, DELETE) |
| `src/teamable/settings.py` | `MOODLE_TOKEN_KEY`, mit `DEBUG=TRUE` aus `SECRET_KEY` abgeleitet |
| `sample.env` | `MOODLE_TOKEN_KEY` mit Befehl zum Erzeugen |

### teamable-frontend

| Datei | Änderung |
| --- | --- |
| `src/lib/lms.ts` | `exportTeams: true` für Moodle, der Button „Export to Moodle“ ist aktiv |
| `src/hooks/use-export-team-set-lms.ts` | erkennt `moodle_token_missing`/`moodle_token_invalid` und ruft `onTokenRequired`; andere Fehler zeigen die Meldung des Backends |
| `src/hooks/use-save-moodle-token.ts` | neu: Token an das Backend schicken |
| `src/app/(app)/course/[courseId]/team-sets/[teamSetId]/(components)/MoodleTokenDialog.tsx` | neu: Dialog mit Anleitung, Eingabefeld und Fehleranzeige |
| `src/app/(app)/course/[courseId]/team-sets/[teamSetId]/page.tsx` | bindet den Dialog ein, exportiert nach dem Speichern erneut |

## Lokal ausprobieren

1. Backend neu bauen (`docker compose up -d --build`), damit Migration `0010` läuft.
2. In Moodle die [Einrichtung](#1-einrichtung-in-moodle) durchführen.
3. Mit einer Lehrperson (im Kurs *Teacher*) Teamable aus dem Moodle-Kurs starten, Studierende
   importieren, Teams bilden.
4. Team-Set öffnen → **Export to Moodle** → Token aus *Security keys* einfügen → **Save and
   export**.
5. In Moodle im Kurs unter *Participants → Groups* prüfen: eine Gruppierung mit dem Namen des
   Team-Sets, eine Gruppe pro Team mit den richtigen Mitgliedern.

## Fehlersuche

| Fehler | Ursache und Lösung |
| --- | --- |
| „Course not found“ direkt nach dem Launch aus Moodle | Die Person ist im Moodle-Kurs nur *Student*. Moodle schickt die Rolle `Learner`, Teamable legt sie als Studierende an, und `GET /courses/{id}/` antwortet mit 403. Die Person im Kurs als *Teacher* einschreiben und neu starten. Das Frontend zeigt bei jedem Fehler „Course not found“, nicht nur bei 404. |
| Kein Token für „Teamable“ unter *Security keys* | Dienst deaktiviert, auf berechtigte Personen beschränkt oder der Person fehlt `createtoken`/`rest:use` auf Systemebene. |
| „Moodle does not accept this token“ | Token falsch kopiert oder inzwischen zurückgesetzt, oder es gehört zu einem anderen Dienst (z. B. „Moodle mobile web service“). |
| „Moodle error: Access control exception“ | Eine der sieben Funktionen fehlt im Dienst „Teamable“. |
| „Moodle error: Sorry, but you do not currently have permissions to do that (Manage groups)“ | Der Person fehlt im Kurs `moodle/course:managegroups`. |
| „Moodle is not reachable“ | Das Backend erreicht `lms_api_url` nicht. In Docker `MOODLE_INTERNAL_URL` setzen. |
| 500 beim Speichern des Tokens | `MOODLE_TOKEN_KEY` fehlt und `DEBUG` ist nicht `TRUE`. |
| 500 beim Export, obwohl ein Token gespeichert ist | Der Schlüssel hat sich geändert, das Token lässt sich nicht entschlüsseln. Token per `DELETE /api/v1/courses/{id}/moodle-token/` löschen und neu eingeben. `MoodleToken` ist nicht im Django-Admin registriert. |

## Grenzen und nächste Schritte

- **Kein Löschen in der Oberfläche:** Der Endpunkt `DELETE /moodle-token/` existiert, im Frontend
  gibt es dafür noch keinen Button.
- **Kein erneuter Export:** Ein Team-Set lässt sich nur einmal exportieren. Ändern sich die Teams,
  muss die Gruppierung in Moodle von Hand gelöscht oder das Team-Set umbenannt werden. Ein Abgleich
  bestehender Gruppen ist nicht umgesetzt.
- **Schlüsselwechsel:** Ein geänderter `MOODLE_TOKEN_KEY` führt zu einem 500 statt zu einer
  Aufforderung, das Token neu einzugeben (`cryptography.fernet.InvalidToken` wird nicht
  abgefangen).
- **Fehlender Schlüssel fällt spät auf:** Ohne `MOODLE_TOKEN_KEY` startet das Backend normal; der
  Fehler kommt erst beim ersten Speichern eines Tokens.
- **Ungenaue Meldung bei `invalidparameter`:** Moodle liefert ohne Debugging keine Details. Die
  Meldung nennt die zwei bekannten Ursachen.
- **Keine automatischen Tests:** Für Token und Export gibt es weder im Backend noch im Frontend
  Tests.
- **Rechte und Sonderfälle** sind noch nicht systematisch geprüft ([#90](https://github.com/Teamprojekt-MSI-BIT-SS26/documentation/issues/90)).
- **HTWG:** Dienst, Funktionen und Systemrechte muss das Rechenzentrum einrichten. Die
  Speicherung des Tokens ist mit dem Datenschutz abzustimmen (siehe
  [Lösungsweg A, Probleme](../../recherche/LMS-Anbindung/moodle-upgrade-oauth2.md#a-web-service-token-der-lehrperson-empfohlen)).



## Nachricht an Rechenzentrum:

Hallo zusammen,

Für den Einsatz im HTWG-Moodle bräuchten wir zwei Einrichtungen von Ihnen.
Die Menüpfade sind aus der englischen Moodle-Oberfläche.


Teamable als LTI-1.3-TOOL registrieren

Tool name: Teamable
Tool URL: https://teamable-analytics.in.htwg-konstanz.de/lti/launch/
LTI version: LTI 1.3
Public key type: RSA key
Public key: siehe Anhang public.key (vollständig, inkl. BEGIN-/END-Zeile)
Initiate login URL: https://teamable-analytics.in.htwg-konstanz.de/lti/login/
Redirection URI(s): https://teamable-analytics.in.htwg-konstanz.de/lti/launch/
Tool configuration usage: Show in activity chooser and as a
preconfigured tool
Default launch container: New window
Services > IMS LTI Names and Role Provisioning: Use this service to
retrieve members' information as per privacy settings
Privacy > Share launcher's name with tool: Always
Privacy > Share launcher's email with tool: Always

Alle anderen Felder bleiben auf dem Standardwert, Custom Parameters brauchen
wir nicht. 

Bitte schicken Sie uns nach dem Speichern die Werte aus "View configuration
details": Platform ID, Client ID und Deployment ID.


Web Service für den Gruppenexport:

Die Gruppen legt Teamable über die Moodle-Web-Services an, und zwar mit einem
persönlichen Token der Lehrperson. Dafür bräuchten wir:
Einen externen Dienst anlegen:
   Site administration > Server > Web services > External services > Add
   
Name: Teamable
Short name: teamable
Enabled: ja
Authorised users only: nein. Nur dann erzeugt Moodle das Token für
 Lehrende automatisch unter Einstellungen > Sicherheitsschlüssel.
Genau diese sieben Funktionen:
   core_webservice_get_site_info
   core_group_create_groupings
   core_group_create_groups
   core_group_assign_grouping
   core_group_add_group_members
   core_group_delete_groups
   core_group_delete_groupings


Viele Grüße