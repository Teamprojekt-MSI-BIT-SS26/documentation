# Consistent and understandable UI (UI consistency and usability)

!!! info "Last checked: 2026-12-19"
    Update this date whenever you check the page against the current code or setup ([rules](../../process/documentation-rules.md#last-checked-note)).

**User story:** As a lecturer, I want a UI that I understand without explanation and that looks consistent, so that I can form teams quickly and the tool makes a professional impression.  
**Builds on:** [Frontend: Code inventory](../../current-state/frontend-inventory.md), especially the known gaps (section 5)

The code is in one repository:

| Repository | Branch | Content |
| --- | --- | --- |
| [teamable-frontend](https://github.com/Teamprojekt-MSI-BIT-SS26/teamable-frontend) | `ui-consistency-and-usability` | Design, texts, error and empty states, two colour variants and one for comparison |

The backend and the algorithms API were **not** changed.

## Result

Teamable now looks like part of HTWG: colours, logo and background follow HTWG Moodle and
[htwg-konstanz.de](https://www.htwg-konstanz.de). All pages share the same layout, all texts are
in clear English, and when something fails, a message with a next step appears instead of an empty
page.

For the decision with the PO there are **two colour variants**, plus a third one with the old look
for comparison. You switch between them with one line in `.env` (see
[Switch the variant](#switch-the-variant)):

| | `teal` (default) | `slate` |
| --- | --- | --- |
| Idea | bold, HTWG teal in front | calm, close to Moodle |
| Photo in the page header | teal colour film, slightly desaturated | natural colours, fades smoothly into the background |
| Buttons, check marks, highlights | HTWG teal `#007a73` | Moodle dark slate `#334152` |
| Page background | grey with a hint of teal, white dot pattern | Moodle blue-grey `#dfe8ee`, white dot pattern |

Same in both variants: header with the HTWG logo and Teamable, a photo of Konstanz (Seerhein with
the Rhine bridge and the Rheintor tower) behind the page header, and a white content area that is
slightly see-through at the top, so it blends into the photo without a hard edge.

!!! info "Comparison variant `original`"
    `NEXT_PUBLIC_UI_THEME=original` shows the **look before the redesign**: the original colours
    (dark navy on white), no photo, no HTWG logo, plain borders. It is only meant for comparison.
    Texts, error messages and the page layout are already the new ones. To see the complete old
    state, run the frontend on the `main` branch.

## Acceptance criteria

| Criterion | Done by |
| --- | --- |
| No dead ends | Pages and onboarding steps that don't work are hidden or replaced by a clear message ([Changes 1](#1-no-dead-ends)) |
| Clear texts and messages | "Study Buddy" leftovers removed, consistent wording, error and empty states on every page ([Changes 2](#2-messages-instead-of-empty-pages) and [3](#3-texts)) |
| Consistent design | Two Moodle-like variants for the PO to choose from, applied to all pages ([Changes 4](#4-design)) |
| Usable without help | Every page explains in one sentence what it is for; "Next step" shows where to continue in the setup. **The test with a person outside the team is still open.** |
| Documentation | this page |

## Guiding questions

### Where do lecturers get stuck?

Clicking through with the real backend showed these problems:

- **Empty pages on errors:** When the backend returned an error, the error response was treated
  like normal data. The page stayed empty without any hint.
- **Onboarding steps without a function:** Two of the five setup steps ("Student profiles",
  "Project setup") were placeholders and could not be used.
- **Pages without a function:** *Profiles* saves nothing, *Project Sets* calls an endpoint that
  does not exist.
- **Login button disabled:** Moving from the email to the password field disabled "Log in" until
  the user clicked somewhere else. Sign-up had the same problem.
- **No feedback:** If the server could not be reached, nothing happened on login.
- **Leftover content:** "Study Buddy" on the privacy page, a quote from a Canadian university on
  the sign-up page.

### What brings the most value in the time available?

We prioritised what every lecturer sees in the main flow (import students → generate teams → view
and export teams): dead ends and error messages first, then texts, then design. No new features
were built.

## Decisions

### D1: Hide rather than show half-finished things

The placeholder steps were removed; the setup now has three steps. "Add student data (optional)"
only appears if the LMS supports importing grades. *Profiles* and *Project Sets* show "This page is
not available yet" with a link back to the setup instead of the broken view. The old code of these
pages is still in the repository so it can be reused later.

### D2: Every error message says what to do

Instead of "Error", the message explains the cause in plain language and offers a way out, usually
"Try again". For an expired session (401/403) and deleted data (404) there is no automatic retry,
because it would not help.

### D3: Two variants instead of deciding alone

The user story asks to show the PO one or two variants. Both are in the code and are switched with
an environment variable. Once the PO has decided, the other one can be removed
([Limits](#limits-and-next-steps)).

### D4: Freely licensed photo instead of the Moodle campus image

We did not reuse the campus photo from HTWG Moodle, because it is unclear whether we may use it.
Instead: [Seerhein Konstanz](https://commons.wikimedia.org/wiki/File:Seerhein_Konstanz.JPG) by
Stéphane Batigne, licence CC BY-SA 3.0. The licence requires a credit; it is in the footer and on
the login page and **must not be removed**.

### D5: Colours as design tokens

All colours are defined in one place, `src/app/globals.css`, and used through Tailwind classes such
as `bg-primary` or `text-destructive`. Fixed colours such as `text-red-500` were replaced. A change
there updates every page.

## Changes

All changes are in `teamable-frontend`.

### 1. No dead ends

| Where | Before | After |
| --- | --- | --- |
| Setup | 5 steps, 2 of them placeholders | 3 steps; the next open step is marked "Next step"; finished steps have a check mark in the main colour |
| Setup, Moodle courses | "Add student data" step without a function | skipped if the LMS cannot import grades; hint in the setup |
| Profiles, Project Sets | broken pages | "This page is not available yet" + "Back to setup" |
| Export/import buttons | visible even if the LMS does not support them | only visible if the LMS supports them |
| `/authenticate` without a token | crash | redirect to the login error page |
| Login, sign-up | button disabled when moving between fields | button stays active; fields are only disabled while submitting |

### 2. Messages instead of empty pages

| Case | What is shown |
| --- | --- |
| Data is loading | loading indicator, e.g. "Loading your course..." |
| Loading failed | message with the cause and "Try again" |
| Course does not exist | hint to open Teamable again from the Moodle course |
| No data | e.g. "No teams yet. Click “Generate teams” …" |
| Unknown address | "Page not found" with "Go to my course" |
| Unexpected error | "Something went wrong" with "Try again" |
| Server unreachable on login | message instead of no reaction |

Technically: the shared query function in `query-client-provider.tsx` now throws an `ApiError` with
the status code on an error response. The new components `StateMessage`, `LoadingState` and
`LoadErrorState` (`src/components/StateMessage.tsx`) show loading, empty and error states the same
way everywhere.

### 3. Texts

- "Study Buddy" on the privacy page replaced with "Teamable"; quote on the sign-up page removed.
- The navigation is now **Setup · Students · Teams**; the page titles match.
- Every page has a short sentence under the title saying what it is for.
- Consistent: "Log in" / "Log out", sentence case ("First name"), "Rows per page" instead of
  "Row per page".
- Form error messages say what to do, e.g. "Please enter a valid email address."

### 4. Design

| Element | Implementation |
| --- | --- |
| Header | white as in Moodle, HTWG logo + Teamable, active item with a teal bar, course name and profile menu on the right, menu on mobile |
| Page header | Konstanz photo across the full width, fading into the background; title and description in white |
| Content area | white, no border, see-through (frosted glass) at the top and solid further down |
| Login and sign-up | photo with HTWG logo on the left, form on the right |
| Footer | HTWG logo, photo credit, link to the privacy page |
| Font and spacing | unchanged, only made consistent |

New files:

| File | Purpose |
| --- | --- |
| `src/components/BrandPhoto.tsx` | Konstanz photo with gradient |
| `src/components/HtwgLogo.tsx` | HTWG logo (dark or white) |
| `src/components/StateMessage.tsx` | loading, empty and error states |
| `src/components/views/FeatureUnavailable.tsx` | message for pages that are not available yet |
| `src/app/error.tsx` | page for unexpected errors |
| `src/app/(accounts)/accounts/(components)/AuthPageLayout.tsx` | shared layout for login and sign-up |
| `src/lib/brand.ts` | path and credit of the photo |
| `public/brand/htwg-logo.svg`, `htwg-logo-white.svg` | HTWG logo from htwg-konstanz.de |
| `public/images/konstanz-seerhein.jpg` | photo (Wikimedia Commons, resized) |

## How to view it

### Start

Locally, Teamable needs three programs, each in its own terminal: algorithms API (port 8001),
backend (port 8000) and frontend (port 3000). The one-time setup and how to start them are
described in [Demo: Teamable lokal starten](../algorithm/demo.md). For this story,
additionally:

1. Switch the frontend to the branch:

    ```bash
    cd teamable-frontend
    git switch ui-consistency-and-usability
    ```

2. The frontend `.env` must contain this line (template in `sample.env`):

    ```bash
    NEXT_PUBLIC_UI_THEME=teal
    ```

3. Start the frontend and open <http://localhost:3000>:

    ```bash
    npx next dev
    ```

### Switch the variant

The variant is read from `.env` **only when the frontend starts**. After a change, restart the
frontend.

1. Change the line in the frontend `.env` and save (`Cmd+S` or `Ctrl+S`):

    ```bash
    NEXT_PUBLIC_UI_THEME=slate   # or teal, or original
    ```

2. In the terminal running the frontend, press **`Ctrl+C`**. The server is stopped once the prompt
   appears again.
3. Start it again:

    ```bash
    npx next dev
    ```

4. Reload the page in the browser, if needed with `Cmd+Shift+R` or `Ctrl+Shift+R`.

!!! tip "Check which variant is running"
    In the browser, right-click → *Inspect*: the `<html>` element has the attribute
    `data-theme="teal"`, `data-theme="slate"` or `data-theme="original"`.

!!! warning "Common mistakes"
    - `.env` changed but not saved: the file's tab then shows a dot instead of an "x".
    - `npx next dev` typed into the terminal that is still running, without `Ctrl+C` first: the
      old server just keeps running.
    - If the line is missing, `teal` is used.

### What cannot be tested locally

"Import students" and "Export to Moodle" need a real Moodle course. Without one, the new error
message appears, which is useful for checking the error states.

## Limits and next steps

- **Choose the variant:** Once the PO has decided, remove the other variant from `globals.css` or
  just change the default in `layout.tsx`. The comparison variant `original` (the
  `[data-theme="original"]` block in `globals.css` and the `original:` classes) can then be
  removed as well.
- **Dev instance on the VM:** The variant is fixed when the frontend is built. Without the setting,
  the VM runs `teal`. For `slate`, `NEXT_PUBLIC_UI_THEME=slate` must be set at build time.
- **Test with a person outside the team:** still open. "Usable without help" is only met after it.
- **Privacy page:** still contains the Canadian legal basis (FIPPA, British Columbia) and the UBC
  contact address. The text has to come from the PO or HTWG.
- **HTWG logo:** whether HTWG has rules for using the logo still has to be clarified with the PO.
- **Photo credit:** must stay visible as long as the photo is used.
- **Before/after screenshots:** not yet in the documentation.
