# Business Development Directory

Bancroft Construction's architect & designer directory: contacts, contact history, a priority
follow-up list, and last-contact dates picked up from the Jobsite Schedule.

- Live site: https://bancroft-construction.github.io/bd-directory/
- Hosting: GitHub Pages from the `main` branch. A push to `main` goes live within a minute or two;
  there is no staging copy. Try changes locally first with `?demo` (see below).
- One file, `index.html` (HTML, CSS and JavaScript). No build step. `config.js` holds the Supabase
  connection: the schedule board's Supabase project and the directory's own login
  (`bd@bancroftconstruction.com`), separate from the schedule's shared login so only BD people get in.
  Its session is stored under `bd-auth` in sessionStorage (not the other tools' `jsb-auth`), and a
  session for any other login is signed out. Never put the password in the repo.
- The BD login can read the schedule but never change it: the write policies in
  `jobsite-schedule/supabase/setup.sql` exclude it.

## Data

- Records are in Supabase table `public.bd_docs`, created by `supabase/setup.sql`: `contacts/<id>`,
  `events/<id>` (calendar: title, date, time, type, location, contactIds, notes), `followups/<id>`
  (contactId, text, optional due, done, doneAt, doneBy, createdBy), `firms/<key>` (name, stage,
  stageLog; key = `fKey()` of the firm name) and `settings/main`
  (follow-up threshold, ignored schedule suggestions). Row-level security allows only the BD login.
- The Jobsite Schedule's table `sched_docs` (collections `items`, `projects`) is **read only** from here.
  Never write to it from this page.
- This repo is public. Never commit contact lists, exports or any real contact data. `.gitignore`
  blocks spreadsheets and CSVs.

## How "last contact" works

Last contact = the latest of (a) contacts logged on the page (including dates imported from the master
list), (b) calendar events dated today or earlier that list the contact, and (c) Jobsite Schedule tasks dated today or earlier whose name, Sub or Contact field mentions
the contact's full name or firm name. Firm names are matched without "Inc", "LLC" etc., and very
generic firm names ("Studio", "Design") are never matched. Nothing is copied: it is recalculated on
every load, so schedule edits show up automatically.

Matching schedule tasks also appear on the Calendar tab (gray). There is no separate "From the schedule"
tab; it was removed at the owner's request.

Text boxes with suggestions (Who on events, Firm, How) use the page's own `typeahead()` list, not
`<datalist>`, because datalist suggestions don't appear inside the pop-up dialogs in some browsers.

## Trying it out

Open `index.html?demo` through a local web server: made-up contacts and schedule tasks in memory,
no sign-in, nothing saved. The shared top bar (`/nav.js`) comes from the bancroft-construction.github.io
repo, so serve that repo at the root to see it.

## Brand colors and chart colors

The page uses the Bancroft brand palette (Marble #FFFCFA, Stone #E7E3DD, Copper #8A5D3B, Granite #252928) in
the `:root` variables. The calendar grid (`.cal`) is the exception: it stays white with traditional colors
(blue events, green logged contacts, gray schedule tasks, red today) in light and dark mode.

## Editing in the Directory tab

Name, firm, title, category, email and phone are edited right in the Directory table (`.ed` inputs).
`saveCell()` saves one field when you leave the cell (Enter saves, Esc undoes) without redrawing the
table, so tabbing through cells keeps your place; counts and sorting catch up on the next redraw.
Clicking anywhere else on a row (and any check-in row on the Follow-ups tab) opens the full contact form.

## Relationship stage and Firms

Relationship stage belongs to the **firm**, not the person (owner's call: people move between firms and
hold different roles, and a firm can be a repeat partner without us having worked with everyone there).
Stages: New, Met, Presented, Bid together, Built together (exactly one project done), Repeat partner (`STAGES` in index.html). Every stage must be a
milestone that either happened or didn't, so anyone would pick the same one; the owner rejected a vague
"Warm" stage for that reason.

- Stored as `firms/<key>` {name, stage, stageLog [{stage, date, by}]}, key = `fKey(firm)` (firm name
  without "Inc", "LLC" etc., lower case). `setFirmStage()` saves it and appends to stageLog.
- Set it in the Stage column on the Firms tab, or in the contact form ("Firm's relationship stage", which
  follows the Firm box and changes it for everyone there). The Directory shows each person's firm stage,
  read only. A contact with no firm has no stage.
- Older per-person stages (`contact.stage`, from the short time stages were per person, and from Import's
  "Stage" column) are only a fallback: until a firm has its own record it shows the highest of its
  people's. `firmStages()` works this out once per redraw into `S.FS`.
- The firm's stage history shows on the Firms tab and in each of its people's contact history.

The Firms tab groups contacts by `fKey()`. Its last contact is the latest with anyone there; it also counts
open follow-ups and Jobsite Schedule projects matched to its people. Apart from the stage, firm figures are
worked out on every redraw. Contacts with no firm are left out. Renaming a firm so its key changes leaves
its old stage behind under the old key.

## Follow-ups

The first tab ("Follow-ups") is the dashboard: open follow-ups (to-dos for a contact, due date optional)
on top, then priority contacts due for a check-in. An open follow-up stays until it's checked off; dated ones
sort first by due date, then undated ones oldest first. They can be added from that tab, from a contact's
card, or as the "next step" when logging a contact (which can also tick off open ones). Checking one off
does not count as contact. Deleting a contact deletes its follow-ups.
The click handler ignores clicks inside inputs, selects and links so they don't open the form.
