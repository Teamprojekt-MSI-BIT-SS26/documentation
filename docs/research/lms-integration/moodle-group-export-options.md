# Teams from Teamable as groups in Moodle

!!! info "Last checked: 2026-11-25"
    Checked against: HTWG Moodle 4.5, the Moodle code (branches `MOODLE_405_STABLE` and `MOODLE_503_STABLE`) and the IMS specifications. Update this date whenever you check the page against the current code or setup ([rules](../../process/documentation-rules.md#last-checked-note)).

Statements without a mark are backed by the linked source. Our own conclusions are marked as *Inference*.

Related pages: [Moodle API](moodle-api.md), [Moodle token: critical points](moodle-token-problems.md).

## The problem

**We want to write the teams generated in Teamable into a Moodle course as groups.** The students are already enrolled in the course; Teamable only has to sort them into groups.

What already works today and what is missing:

| Step | Route | Status |
|---|---|---|
| Who opens Teamable? (person, course, role) | LTI 1.3 launch | works on 4.5 |
| Read participants | LTI Advantage NRPS with Teamable's LTI key | works on 4.5 |
| **Create groups and assign students** | classic web services | **open** |

Writing the groups is the only open point. Why it is so difficult:

- The functions for creating groups and assigning members are classic web services: `core_group_create_groups` ("Creates new groups."), `core_group_add_group_members` ("Adds group members."), `core_group_create_groupings`, `core_group_assign_grouping`. They require `moodle/course:managegroups` and exist unchanged in 4.5 and 5.3. ([services.php 4.5](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/lib/db/services.php), [services.php 5.3](https://github.com/moodle/moodle/blob/MOODLE_503_STABLE/public/lib/db/services.php))
- Classic web services need a **web service token**. Web service tokens *"work with the existing web service functions"*, the new REST API tokens *"work with the REST API only"*. ([REST API tokens 5.3](https://docs.moodle.org/503/en/REST_API_tokens))
- The writing group functions are **not** enabled for calls from the browser session (no `'ajax' => true`; only reading ones such as `core_group_get_course_groups` have it). So the lecturer's Moodle login alone is not enough. (same source)
- They are **not** part of the Moodle app service (`moodle_mobile_app`); their entries have no `services` key. An app token cannot create groups. (same source)
- **LTI can only read groups.** The IMS standard for groups only defines read access: *"There are two actions defined for this service, both of which are HTTP GET requests."* ([IMS LTI Course Groups 1.0](https://www.imsglobal.org/spec/lti-gs/v1p0))

In short: for every automatic route, Teamable needs either a web service token of the lecturer or code in Moodle, and both only work with the computing centre (CC). The only exception is a browser extension (option E).

---

## Options at a glance

| | Option | Automatic | What the CC has to do | Main problem | Assessment |
|---|---|---|---|---|---|
| A | Web service + lecturer's token | yes | Create a service, grant `createtoken` and `rest:use` at system level | Permissions at system level; permanently valid token in the Teamable database | **recommended** |
| B | Token via `login/token.php` with the Moodle password | yes | as A (service, `createtoken`, `rest:use`) | Teamable handles the Moodle password | **second-best option** |
| B2 | Like B, but in the browser: token only in the frontend, not in the database | yes | as A | The Moodle password is still entered on a Teamable page | **replaces B** if `token.php` is used |
| C | CSV from Teamable + plugin `local_groupimport` | partly (lecturer uploads a file) | Install and maintain the plugin | Third-party plugin; one manual step | **alternative without a token** |
| D | Own LTI plugin that writes groups | yes | Install and maintain our own code | Not a standard, maintenance with every upgrade | not an option: too much effort |
| E | Browser extension operates the Moodle pages | yes | nothing | Fragile, installation for every lecturer | stopgap |
| E2 | Bookmarklet operates the Moodle pages | yes (one click in the course) | nothing | Fragile like E, possibly blocked by CSP | stopgap, easier than E for a pilot |
| F | CSV import with Moodle's built-in tools | no | nothing | Only group names, assignment by hand | fallback |
| G | Upgrade to 5.3 + OAuth2 | – | Upgrade | No group endpoints in the new REST API | **same problem as today** |

---

## A. Web service + lecturer's token (recommended)

!!! success "Implemented as a local proof of concept"
    Option A is implemented (TT 5.3): store the token encrypted, check that it belongs to the person from the LTI launch, detect `invalidtoken`. Setup, flow and open points: [Export teams to Moodle as groups](../../implementation/lms-integration/moodle-group-export.md).

**Flow**

1. The CC creates a web service "Teamable". In it, the CC defines which **functions** the token may call, e.g. `core_group_create_groups` (full list: [request to the computing centre](moodle-api.md#request-to-the-computing-centre)).
2. When an authorised lecturer opens *Preferences → Security keys*, Moodle automatically creates a token for this service. ([Security keys 4.5](https://docs.moodle.org/405/en/Security_keys), [webservice/lib.php 4.5](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/webservice/lib.php), function `generate_user_ws_tokens`)
3. The lecturer copies the token into Teamable once. Teamable stores it in its **database**.
4. On export, the Teamable backend calls the web services with the stored token, creates the groups and assigns the students.

**What the token may do**

The token does not grant any permissions of its own. On every call, Moodle checks the lecturer's permissions in the respective course. The token may therefore do the intersection of:

- the functions in the service (defined by the CC) and
- the lecturer's permissions in the course (e.g. `moodle/course:managegroups`).

Students cannot create groups with such a token (tested locally, see [Students cannot create groups](moodle-token-problems.md#students-cannot-create-groups)).

**Requirements at the CC**

For Moodle to create the token, the CC has to enable web services and open the service to all users (not restricted to certain people). In addition, the lecturer needs two permissions: `moodle/webservice:createtoken`, which by default only *managers* have ([access.php](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/lib/db/access.php)), and `webservice/rest:use`, which by default is not assigned to any role ([rest/db/access.php](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/webservice/rest/db/access.php)). Moodle checks both in the system context. ([webservice/lib.php](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/webservice/lib.php))

*Inference:* the course role *Teacher* is not enough. The CC has to give lecturers **two permissions at system level** (`createtoken` and `rest:use`), e.g. through a dedicated system role or for all authenticated users. In the second case, students could also create tokens, but not create groups.

**Contradiction to clarify with the CC:** a token section already appears on the HTWG security keys page ([createtoken is probably already active](moodle-token-problems.md#createtoken-is-probably-already-active-at-htwg)). If the permissions are already granted, the CC only has to create the service.

**Problems**

- **Permissions at system level.** The CC has to give lecturers `createtoken` and `rest:use` system-wide (see "Requirements at the CC"). Moodle flags `createtoken` with several risks (`RISK_CONFIG`, `RISK_DATALOSS`, `RISK_SPAM`, `RISK_PERSONAL`, `RISK_XSS`, [access.php](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/lib/db/access.php)); this is where the CC is most likely to hesitate.
- **Copying the token by hand.** An extra step for lecturers; Teamable has to explain where to find the token.
- **The token does not expire.** When creating it automatically, Moodle sets no expiry date (`validuntil` is not set). ([webservice/lib.php](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/webservice/lib.php)) The token is valid until the lecturer resets it on the security keys page.
- **The token is valid for all of the lecturer's courses** and all functions of the service, not just for the course Teamable was launched from.
- **Storage in the Teamable database.** *Inference:* because of the three points above, the token is a permanently valid key to all of the lecturer's courses. It follows that:
    - The token has to be stored **encrypted** in the database; the key is not stored in the database.
    - Teamable should only use the token for the course it was launched from via LTI (course ID from the launch).
    - Lecturers need a way to delete the token in Teamable; in addition, they can reset it in Moodle.
    - If the token is reset in Moodle, Moodle rejects calls with `invalidtoken`. ([webservice/lib.php](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/webservice/lib.php)) Teamable has to detect this and ask the lecturer for a new token.
    - Storage and purpose have to be agreed with HTWG's data protection officer.
- **No transaction.** Writing consists of several calls in a row (create grouping, create groups, assign, add members). If it breaks off in the middle, half-created groups remain. (see [Implications for Teamable](moodle-api.md#implications-for-teamable))
- **Unique group names.** Group names have to be unique within the whole course; a second export with the same team names fails. (same source)

## B. Token via `login/token.php` with the Moodle password

**Flow**

1. As with option A, the CC creates the service "Teamable".
2. The lecturer enters their Moodle username and password in Teamable.
3. Teamable sends both to `login/token.php` and gets a token for the service in return. Teamable stores the token in its database as in option A.

Sources: `login/token.php` requires `username`, `password` and `service`, logs the person in with `authenticate_user_login` and creates the token with `generate_token_for_current_user`. ([login/token.php 4.5](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/login/token.php)) For a custom service, a new token is only created if the person has `moodle/webservice:createtoken` and is not a site admin; by default it is valid for 12 weeks (`validuntil = timecreated + tokenduration`). ([util.php 4.5](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/lib/external/classes/util.php)) At HTWG the endpoint works with the normal credentials (tested with the service `moodle_mobile_app`, see [Moodle token: critical points](moodle-token-problems.md#approach-4-logintokenphp-works-but-needs-the-moodle-password)).

**Pros**

- **No copying:** the lecturer does not have to look for the token in Moodle.
- **The token expires:** unlike the token from the security keys page, it is valid for 12 weeks by default.

**Problems**

- **Teamable handles the Moodle password.** The lecturer enters their password in a third-party application. *Inference:* Teamable does not have to store the password, but sees it at every login. If the Moodle password is the central HTWG password, this affects all HTWG services. It also gets lecturers used to entering their password on third-party pages. Data protection and the CC will probably not accept this.
- **Same requirements as option A:** service, `createtoken` and `rest:use` at system level.
- **Re-entering:** after the token expires, the lecturer has to enter their password again.

## B2. Token via `login/token.php` in the browser (frontend only)

**Flow**

1. As with option A, the CC creates the service "Teamable".
2. The lecturer clicks "Export to Moodle" in Teamable and enters their Moodle username and password.
3. The JavaScript in the browser sends both **directly** to `login/token.php` (with `service=teamable`). The Teamable backend sees neither the password nor the token.
4. Moodle answers with `token` and `privatetoken`. The frontend discards `privatetoken` immediately and keeps `token` only in memory (JS variable, no `localStorage`, no cookie).
5. The frontend uses `core_webservice_get_site_info` to check whether the Moodle user ID matches the person from the LTI launch.
6. The frontend fetches the teams (with Moodle user IDs) from the Teamable backend and calls the group functions directly at Moodle (`webservice/rest/server.php`).

Sources: both endpoints allow calls from other domains. `login/token.php` sends `Access-Control-Allow-Origin: *` ([login/token.php 4.5](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/login/token.php)), and so does the REST server, with the comment *"This allow to receive requests done by Web Workers or webapps in different domains."* ([webservice/rest/locallib.php 4.5](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/webservice/rest/locallib.php), function `send_headers`). If a valid token already exists for the person and service, `token.php` returns the same token instead of creating a new one. ([util.php 4.5](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/lib/external/classes/util.php), function `generate_token_for_current_user`) Checked in the source code, not yet tested from the browser.

**Advantages over B**

- **No password on the Teamable server.** It goes from the browser directly to Moodle and does not end up in Teamable's logs, error reports or proxies.
- **No token in the Teamable database.** *Inference:* Teamable is no longer a worthwhile target (no collection of all lecturers' tokens). Encryption, key management, "delete token" and handling `invalidtoken` for stored tokens are no longer needed.
- **Less coordination with data protection:** the backend handles neither password nor token.

**Problems**

- **The password problem of B remains.** For the lecturer it looks exactly the same: a password field on a third-party page. *Inference:* the JavaScript comes from Teamable. With an XSS vulnerability, a manipulated npm package or deployment, it could read the password. The habituation effect also remains. CC and data protection will probably be about as sceptical as with B.
- **"Only in the browser" does not mean "gone".** Moodle stores the token in its database, and it stays valid until it expires (12 weeks by default), even if the tab is closed. Anyone who steals it from the browser (e.g. via XSS) can use it just the same.
- **The export depends on the open tab.** The calls run one after another in the browser. If the tab is closed in the middle, half-created groups remain (see "No transaction" under A). No export in the background, no retry by the server.
- **Second code path.** The Canvas export runs in the backend (Python), the Moodle export would be in the frontend (TypeScript).
- **More frequent entry:** the password is asked for in every export session (after every reload), not only every 12 weeks.
- **Same requirements as option A:** service, `createtoken` and `rest:use` at system level.

*Inference:* B2 is better than B in almost every respect. If `token.php` is used, then in this form. Compared with A, the trade-off remains: no password, but a permanently valid token in the Teamable database (A), or no token at Teamable, but a password field (B2).

## C. CSV from Teamable + plugin `local_groupimport`

**Flow**

1. Teamable offers the teams as a CSV file for download (identifier of the person and group name, grouping optional).
2. The lecturer uploads the file in the Moodle course. The plugin creates missing groups and assigns the students who are already enrolled.

Sources: the plugin *"allows teachers to import groups and enrol students into them using a CSV file, directly from within a course."* Identifier: username, email, ID number or enabled profile fields. Permission: *"The course tools require `moodle/course:managegroups`."* Versions: *"Certified installation and upgrade support for Moodle 4.5 through 5.3"*. It does not create people and does not enrol anyone in courses: *"EasyStud never creates users or enrols users into a course."* ([GitHub](https://github.com/Kestryk/moodle-local_groupimport))

Why a plugin is needed: Moodle's CSV import only creates groups, without members (see option F).

**Pros**

- **No token, no permissions for Teamable.** Teamable stores nothing it could use to access Moodle. The lecturer uploads the file with their own permissions. *Inference:* much less risk for the CC and data protection than option A.
- **Repeated export.** The plugin has two strategies: *"Keep current placements adds only missing memberships and assignments."* and "Synchronise listed groups". ([GitHub](https://github.com/Kestryk/moodle-local_groupimport)) *Inference:* a second export with the same team names does not fail, unlike option A.

**Problems**

- **Student identifier.** Teamable gets the participants via NRPS. That provides the Moodle user ID, `idnumber`, roles and status, but name and email *"only if the tool's privacy settings allow it"*. (see [LTI services](moodle-api.md#lti-services-nrps-ags)) The Moodle user ID is not in the list of identifiers the plugin recognises according to its README.
    - *Inference:* for the CSV to work, the CC has to allow sharing the email when setting up Teamable as an LTI tool, or the `idnumber` has to be maintained at HTWG (unknown so far, see [Open questions](moodle-api.md#open-questions)).
- **The CC has to install a third-party plugin** and keep it up to date with every upgrade.
- **One step remains manual:** downloading and uploading.
- **Maintenance status unclear:** the plugin page on moodle.org could not be fetched automatically; check maintenance and licence in the browser.

## D. Own LTI plugin that writes groups

**Flow**

Moodle implements LTI services as subplugins, e.g. *"An implementation of the LTI Memberships, Names and Role Provisioning and Course Groups services"*. ([celtic-project plugin](https://github.com/celtic-project/moodle-ltiservice_memberships_celtic)) *Inference:* our own subplugin could let Teamable write groups with its LTI key, only in courses in which Teamable is integrated, without lecturers' tokens.

**Problems**

- **Not a standard, own scope:** the IMS standard for groups is read-only (see above). The plugin would be our own development with its own scope (e.g. "write groups") that only Teamable and this plugin know. For comparison: the NRPS service only defines the read scope `contextmembership.readonly`. ([memberships.php 4.5](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/mod/lti/service/memberships/classes/local/service/memberships.php))
- **Who acts?** In option A, Teamable acts with the lecturer's permissions, and Moodle checks `moodle/course:managegroups` on every call. With the LTI service, the tool acts without a person. *Inference:* the plugin itself has to make sure that Teamable only creates groups in its own course and only assigns students of that course. The base class offers building blocks for this (`check_tool()` checks the access token and scopes, `is_allowed_in_context($typeid, $courseid)` checks whether the tool is allowed in the course), but the security responsibility for writing lies with the plugin and therefore with us. ([service_base.php 4.5](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/mod/lti/classes/local/ltiservice/service_base.php))
- **Own code in Moodle.** The CC has to install the plugin, review the code, enable the service in the configuration of the Teamable tool (`get_configuration_options()`, same source) and keep the plugin up to date with every upgrade. For a CC that is cautious about updates, this is the biggest hurdle.
- **Development effort** for the team (PHP, Moodle plugin structure).

## E. Browser extension

**Flow**

1. The extension fetches the teams from Teamable using the lecturer's Teamable login. *Inference:* for this it needs access to Teamable and to `moodle.htwg-konstanz.de`.
2. For each team, it creates a group via the normal Moodle page `group/group.php`. The page checks `moodle/course:managegroups` and creates the group via a Moodle form (`group_form`, then `groups_create_group`). ([group/group.php 4.5](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/group/group.php))
3. Then it assigns all members of the team at once via `group/members.php`. The page expects the group ID (`group`), the selected people (`addselect`) and `add`, checks the session key (`confirm_sesskey()`) and adds all selected people (`get_selected_users()`, then `groups_add_member`). ([group/members.php 4.5](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/group/members.php))

Calling web services from the session does not work, because the group functions are not enabled for that (see above).

**Problems** (*Inference*)

- **Fragile:** the extension depends on the HTML of the Moodle pages and can break with every Moodle update. Step 2 is the most sensitive: after creating the group, the extension has to read the ID of the new group from Moodle's response to assign the members in step 3.
- **Assignment via the Moodle user ID:** `members.php` expects Moodle user IDs. NRPS already provides them (see [LTI services](moodle-api.md#lti-services-nrps-ags)); unlike option C, no email is needed.
- **Number of calls:** about two page calls per team (create, assign members), so about 40 for 20 teams.
- **Distribution and installation:** the extension would have to be published via the Chrome and Firefox extension stores or installed by hand. Every lecturer has to install it; on work devices this may be blocked.
- **Acceptance:** the CC could see it as a workaround; address this openly.
- Advantage: the only automatic route entirely without the CC, without storing a token and without entering Moodle credentials. The extension can only do what the lecturer is allowed to do by hand.

## E2. Bookmarklet

A bookmarklet is a bookmark whose address is not `https://…` but `javascript:…`. When clicked, the browser runs the code **on the page that is currently open**. On the Moodle page this means: with the lecturer's session and session key (`M.cfg.sesskey`), as if Moodle had loaded the code itself. So the bookmarklet does the same as the extension (steps 2 and 3 of option E), just without installation.

All of the code is in the bookmark itself; nothing is loaded afterwards:

```
javascript:(async()=>{const s=M.cfg.sesskey; /* create groups, assign members … */})()
```

**Flow**

1. Teamable shows a link `<a href="javascript:(…)">Teams to Moodle</a>`. The lecturer drags it into their bookmarks bar once; the browser stores the code.
2. The lecturer opens the export in Teamable. The teams are handed over (see "Where do the teams come from?").
3. In the Moodle course, they click the bookmark. The code creates the groups via `group/group.php` and assigns the members via `group/members.php`.

**Properties**

- **Fixed code:** only the code the lecturer saved when dragging it in runs. For an update they have to drag the bookmark in again.
- **Small:** the code has to fit, minified, into the address.

**Where do the teams come from?**

The code runs as a Moodle page and cannot simply use the Teamable login.

- **Clipboard:** Teamable copies the teams (with Moodle user IDs) as JSON; the bookmarklet reads them. Simple, but one more step.
- **One-time ID in the address:** the export button in Teamable opens the Moodle course with `#teamable=<one-time-id>`. The bookmarklet reads the ID and uses it to fetch the teams from Teamable. The ID is valid briefly and only once; Teamable has to allow CORS for the Moodle domain. This is not a Moodle token, just a claim ticket for the team data.

**Difference from the extension**

| | Extension | Bookmarklet |
|---|---|---|
| Setup | Via Chrome Web Store / Firefox Add-ons (with review) | Drag a link into the bookmarks bar |
| On work devices | Often blocked by policy | Rarely blocked |
| Start | Can show its own button on Moodle pages | Only by clicking the bookmark |
| Fetching teams from Teamable | Easy, may send requests to both sites without CORS limits | More cumbersome (see above) |
| Updates | Automatic via the store | Drag the bookmark in again |
| Content Security Policy (CSP) of the page | Largely does not apply to the extension | Can block it |
| Build effort | Higher (Manifest V3, publishing, Chrome and Firefox) | Low (one JS file) |
| Access | Permanent on the allowed pages | Only at the moment of the click |

**Same as the extension:** no CC, no token, no password; can only do what the lecturer is allowed to do by hand; fragile with Moodle updates; acceptance by the CC unclear.

*Inference:* for a prototype or a pilot with a few lecturers, a bookmarklet is enough (quick to build, usable immediately). For permanent operation, the extension is more convenient and independent of the CSP.

**Open:** whether HTWG Moodle sets a CSP that blocks bookmarklets. This can be checked at HTWG with a harmless test bookmarklet. Not yet tested locally.

## F. CSV import with Moodle's built-in tools

**Flow**

Lecturers may import groups via CSV: *"Teachers are only allowed to upload groups in courses they are authorized to edit."* Columns: `groupname` (required), optional `groupidnumber`, `description`, `enrolmentkey`, `groupingname`. ([Import groups 4.5](https://docs.moodle.org/405/en/Import_groups))

**Pros**

- Already works on Moodle 4.5 today: no CC, no token, no plugin.

**Problems**

- **No column for members.** The lecturer assigns the students to each group by hand via "Add/remove users". ([Groups 4.5](https://docs.moodle.org/405/en/Groups))
- **Manual effort.** The page `group/members.php` takes over all selected people at once (`get_selected_users()`). ([group/members.php 4.5](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/group/members.php)) So the lecturer selects the members in the list once per group, not each person individually. With 20 teams, that is 20 rounds.
- This largely loses the benefit of Teamable for the transfer; only as a fallback.

## G. Upgrade to Moodle 5.3 + OAuth2

!!! warning "Result"
    Even after an upgrade to 5.3 we face the same problem: groups can still only be created via the classic web services, and that needs a web service token (option A) or one of the other routes. OAuth2 only helps once a later Moodle version offers group endpoints in the new REST API.

**What 5.3 brings**

From 5.3 on, the CC can register Teamable as an OAuth2 client. The lecturer logs in to Moodle and confirms the access, similar to Canvas today. An OAuth 2 client *"is an external app [...] that an administrator registers so it can connect to Moodle's new REST API"*. Access tokens are valid for 1 hour, refresh tokens for 1 month. ([OAuth 2 clients 5.3](https://docs.moodle.org/503/en/OAuth_2_clients))

**Problems**

- **OAuth2 only applies to the new REST API**, not to the web services (see above).
- **The new REST API can do little so far:** *"In Moodle 5.3, only a few parts of Moodle are available through the REST API. More will be added in later releases."* ([REST API tokens 5.3](https://docs.moodle.org/503/en/REST_API_tokens)) *Inference:* we did not find a group endpoint. There is no official list; Moodle refers to the SwaggerUI of the respective installation (*Site administration → Development → Moodle REST API UI*). This can be checked on a 5.3 test instance.
- **In 4.5** the new REST API (`r.php`) already exists, but only with two routes: templates and user preferences. ([templates.php](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/lib/classes/route/api/templates.php), [preferences.php](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/user/classes/route/api/preferences.php))
- **Timing unclear:** group endpoints would only come with a later Moodle version and would need another upgrade.

### Background: support dates

| Version | Bug fixes until | Security updates until | LTS |
|---|---|---|---|
| 4.5 (HTWG) | 6 October 2025 (ended) | 4 October 2027 | yes |
| 5.3 | 4 October 2027 | 1 October 2029 | yes |

Source: [Moodle releases](https://moodledev.io/general/releases#version-support). You can upgrade directly to 5.3: *"You can only upgrade to Moodle 5.3 from Moodle 4.4 or later."* ([Upgrading 5.3](https://docs.moodle.org/503/en/Upgrading#Check_the_requirements)) Server requirements: [Release notes 5.3](https://moodledev.io/general/releases/5.3#server-requirements).

*Inference:* after 4 October 2027, newly discovered security vulnerabilities in 4.5 would no longer be fixed. This is an argument for the upgrade, but independent of Teamable: the upgrade does not change anything about writing the groups.

---

## Ruled-out routes

| Route | Why not | Source |
|---|---|---|
| Technical user with a global token | Access to all courses; the CC will probably not allow it | [Moodle token: critical points](moodle-token-problems.md#approach-1-the-technical-user-has-permissions-across-all-of-moodle) |
| LTI Course Groups (IMS) | Read-only | [IMS LTI Course Groups 1.0](https://www.imsglobal.org/spec/lti-gs/v1p0) |
| Token via the Moodle app login (`launch.php`) | Issues tokens for every enabled service, but redirects to `moodlemobile://` as long as the CC does not clear `forcedurlscheme` (*"Leave the field empty if you want to allow any app."*); that would affect the app security of the whole instance. *Inference:* a web application cannot easily receive a custom URL scheme; misuse of the app login | [launch.php](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/admin/tool/mobile/launch.php), [util.php](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/lib/external/classes/util.php), [tool_mobile language file](https://github.com/moodle/moodle/blob/MOODLE_405_STABLE/admin/tool/mobile/lang/en/tool_mobile.php) |

---

## Recommendation and next steps

1. **Option A (first choice):** ask the CC to create the service "Teamable". Clarify beforehand whether lecturers already have `moodle/webservice:createtoken` and `webservice/rest:use` at system level.
    - Request **only the group functions** for the service (`core_group_create_groupings`, `core_group_create_groups`, `core_group_assign_grouping`, `core_group_add_group_members`). *Inference:* a stolen token could then not read grades or survey answers.
2. Store the token encrypted in the Teamable database and only use it for the course launched via LTI.
3. **Option B (second-best option):** token via `login/token.php` with the Moodle password, implemented as **B2** (only in the browser, without storage in the Teamable database).
4. **Option C:** propose the plugin `local_groupimport`.
5. Without the CC, **F** remains as a fallback; **E** or **E2** only if the CC agrees.
6. We do not pursue **option D** (own LTI plugin): too much effort.

- [ ] Clarify with the CC: are `createtoken` and `rest:use` granted to lecturers at system level? Will the service "Teamable" be created?
- [ ] If not: can `local_groupimport` be installed? Check maintenance and licence on moodle.org.
- [ ] Agree on storing the token with HTWG's data protection officer.
- [ ] Optional: check the SwaggerUI of a 5.3 test instance for group endpoints.
- [ ] Optional: use a harmless test bookmarklet to check whether HTWG Moodle sets a CSP that blocks bookmarklets.
