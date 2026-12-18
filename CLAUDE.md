# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

skills-hub is the site at https://skills.omri-iram.co.il: Omri's skills for teachers, a page and a zip for each. Static, no server code, free download for everyone (Omri, 2026-11-07). Repo `omri-il/skills-hub`, public. `BRIEF.md` is the original brief.

On the laptop this clone is `C:\Users\omrii\Projects\Gemini-Skills` (since 2026-11-09): the one place to manage the site and develop Gemini skills. The repo, `package.json` and the VPS dir are still named `skills-hub`.

## Commands

```bash
npm ci
npm test              # node --test: checks the real skills and the rules below
node --test --test-name-pattern="name must match" test/skills.test.js   # one test
npm run build         # dist/: index.html, skills/<name>/index.html, downloads/*.zip, 404, sitemap
npm run serve         # serves dist/ on http://localhost:4321
```

## Layout

```
skills/<name>/SKILL.md    the skill itself. Never edit it here to fix the site
skills/<name>/meta.yaml   what the site shows about it
bundles.yaml              hand-made bundles: several skills, one button, a separate zip each
lib/skills.js             reads and checks everything; all checks live here
build.js                  writes dist/ (pages, zips, QR)
assets/                   style.css, app.js (filters, copy button), fonts, favicon.svg
deploy/                   nginx site, VPS update script, systemd timer
.claude/commands/add-skill.md   the /add-skill command
docs/apps-script-plan/    the Apps Script skills task: decisions.md (read it first) and test notes
```

Adding a skill = a new folder in `skills/` and a push. Never touch `build.js` for that.

## How the build works

- `skills/*/SKILL.md` is the source. `packageSkill` in `lib/skills.js` adds the version only to the copy that goes into the zip and the site viewer, so the source file and what a teacher downloads are not identical.
- `dist/` is deleted and rebuilt on every run: never fix anything there.
- `test/serve.js` is the local preview server, not a test (`npm test` only runs `test/*.test.js`).

## Limits when writing a skill

- Only `SKILL.md` goes into the zip (`makeZip` in `build.js`). Any other file in the skill's folder (a script, an example) is dropped with no warning, so a skill has to be one self-contained file.
- Nothing checks that `version` went up after a change. Bump it by hand.
- `tested: []` passes the checks. A skill not tested yet says so in words, like `weekly-digest` ("עוד לא נבדק").

## Developing a skill

1. Draft or change the SKILL.md and show it to Omri.
2. Test in the Gemini app first: Claude runs it in Omri's Chrome when the session has a browser (name the account and mode, e.g. school account, Hydrogen, a new chat per try), else writes a ready-to-paste request for Omri. An API run (skill-tests, Claude grades) is only for fix rounds; a skill tested only by API says "עוד לא נבדק באפליקציה של Gemini" and stays hidden.
3. Record what really happened, with the date, in `tested` and `limitations`, failed runs and reverted versions too. `Gemini` goes under `platforms.tested` only after a real run.
4. Bump `version` and `updated` in `meta.yaml`.
5. `npm test && npm run build`, commit, and push to `main` only after Omri says so.

Known Gemini behaviour (2026-11-07, Flash and Pro, recorded in those skills' `tested`): a request for a presentation made Gemini build its own Canvas deck and skip `create-lesson-slides` and `fix-slides-rtl`, even when the request named the skill.
Gemini picks a skill from its description's first words: lead with the words a teacher types ("יישומון שיעור", "השתמש תמיד ..."). Without @ it picks the skill less often and the rate changes from day to day; a `uses` request that must build a page says "ב-Canvas", and `limitations` tells the teacher to write @ and choose the skill.

## meta.yaml

Required: `name` (= folder), `title` (Hebrew), `version`, `updated` (YYYY-MM-DD), `subjects` (list), `platforms` (`tested:` list and/or `compatible:` list), `audience`, `problem`, `benefit` (one sentence: what it saves or fixes for the teacher; a time number only when a real run measured it; shown on the card and the page as "מה זה חוסך לכם"), `what_it_does`, `output`, `role` (`main`, a skill the teacher uses; `shared`, a helper other skills call), `tested` (list), `limitations` (list).
A `main` skill also needs `category`: the home page section it shows in (Omri, 2026-11-19). One of `CATEGORIES` in `lib/skills.js`, in this order on the page: עזרי הוראה, הערכה ומשוב, וייב קודינג, כלים לכל יום. A new category = a new entry there (name + one short note line). A `shared` skill has none: it stays under "סקילי עזר". The search also looks in the category name.
Optional: `requires` (list of skill names); `who` (list, for the home page's "מי אתם?" buttons, only values from `WHO` in `lib/skills.js`: מורים, מחנכים, רכזים, יועצים, מנהלים; no `who` = all of them); `fits` (list of subject groups, ריאליים / רב-מלל, that a general skill suits). `story` (Omri, 2026-11-19): "הסיפור מאחורי הסקיל", 3-5 short plain sentences on where the idea comes from (STE from the aircraft makers, red team from the Air Force); a blank line starts a new paragraph; shown under the uses. Only for a skill with a real story. `needs_pro: true` (Omri, 2026-11-19): the skill meets the test bar only on Gemini Pro (`skill-tests/run.py --model gemini-3.1-pro-preview`), not on Flash. The card gets an ochre "צריך מצב Thinking" tag and the page opens with a "לעבוד במצב Thinking" box (Omri, 2026-11-21: Thinking, not Pro, because in the Gemini app "3.1 Pro" did not use the skill and "Hydrogen Thinking" ran it). Teachers have Pro on the school's Education Plus account, so this is a fine way to show such a skill; the bar itself does not change. `prefers_pro: true` (Omri, 2026-11-21): the skill passes the bar on Flash too, but is clearly better on Pro (create-physics-practice: 23/25 vs 17/25); a softer box "עובד טוב יותר במצב Thinking" on the page, no tag on the card.

**Skills that only work together go out only together** (Omri, 2026-11-19): a `shared` helper has no home card and no download of its own; its page downloads it with the first `main` skill that requires it. A skill with `requires` has no "רק הסקיל הזה" link, on its page or on a bundle page.

**Plain page (Omri, 2026-11-19: "I don't understand the skill page; give 3 ways to use it, 8th-grade Hebrew").** Every skill has `simple` (1-3 short sentences: what you give Gemini and what you get back, no jargon) and `uses` (3 items, each `when` = the teacher's situation, `ask` = a ready request to paste, with `[כאן מדביקים …]` where their material goes, `get` = what comes back). With both, the page opens with `simple` under the title, a "מה זה סקיל?" box and "3 דרכים להשתמש בזה" (each request has a copy button); `problem`, `benefit`, `what_it_does` and `output` stay required for the cards, search and the weekly email, but are not shown on the page. Without them the page shows the old 4 blocks. A `use` must only promise what the SKILL.md really does. English inside these fields is wrapped in `<bdi dir="ltr">` by the build; still keep long English (error messages) out of `ask`.

**"איך זה עוזר?" = `fixes`** (Omri, 2026-11-21: "is it based?"). A table "✗ בלי הסקיל / ✓ עם הסקיל". A row (`without`, `quote`, `with`) only for a mistake Gemini really made WITHOUT the skill in a real run: `quote` is Gemini's own words, copied exactly from `video-help/data/<name>.json` (the `without` answers), and `source` names the run. Never a row from the SKILL.md "common mistakes" list alone. `[פלט הקוד:]` is a label our tool adds and `$...$` renders as math in the Gemini app, so neither is a mistake a teacher sees. A rule nobody saw Gemini break goes in `also` (infinitives, shown as "הסקיל גם אומר ל-Gemini:"). A skill with no run yet has `also` only. `with` says only what the SKILL.md really does and the tests did not contradict.

Home page filters (Omri, 2026-11-12): a search box, "מי אתם?" (`who`) and "מה אתם מלמדים?" (`subjects`). "מה אתם מלמדים?" has 2 group buttons, not one per subject (Omri, 2026-11-12): ריאליים and רב-מלל, from `SUBJECT_GROUPS` in `lib/skills.js`. A group shows the skills whose `subjects` are in it first, then general skills whose meta.yaml has `fits: [רב-מלל]` (or ריאליים). A skill whose subject is in `ANY_SUBJECT` (כל המקצועות, ניהול וארגון) and has no `fits` shows only under "הכל". The build stops if a skill has a subject in no group: add the subject to a group (or to `ANY_SUBJECT`) first. The search (`assets/app.js`) looks in each card's `data-search` (title, problem, what it does, output, audience, subjects) and accepts a word with a Hebrew prefix letter or a plural ending.

- `main` skills come first on the home page; `shared` ones under "סקילי עזר".
- `tested` and `limitations` are the site's credibility: write them as plain observations from a real run, never marketing. Ask Omri; don't invent them.
- A skill with `requires` gets an automatic bundle (itself plus everything it requires, at any depth). Its page's main button downloads those zips one by one; a secondary link downloads the skill alone.
- **Every bundle in `bundles.yaml` has its own page** `/bundles/<id>/` (Omri, 2026-11-19): one download button, a card per skill, install steps, and an optional `video` (a full https YouTube link, plus `video_minutes`; a link, not an embed, because of the CSP). `/bundles/` lists them all. The home page shows only topic bundles, as short cards.
- **A workshop bundle** has `workshop` (the running number, e.g. `"#B058"`) and `date` (YYYY-MM-DD, required with `workshop`). It is never on the home page or on a skill page: only on its own page and under "מהסדנאות" in `/bundles/`. Put its page link (a go.omri-iram.co.il short link) in the workshop's learning page, in the install station. Ten workshops must not mean ten bundles on the home page.
- **A bundle is never one zip of several skills** (Omri, 2026-11-09): a teacher would have to extract it, and Gemini takes one skill per upload. One click downloads a separate zip per skill (`data-files` in `assets/app.js`), and each is uploaded as it is.

## Build checks (lib/skills.js)

The build stops with every problem listed if:
- `name` in SKILL.md is not the folder name, or not lowercase letters, digits and hyphens;
- `description` is missing or longer than 1024 characters;
- a skill in `requires` or in `bundles.yaml` does not exist;
- a required meta.yaml field is missing, or `role` is not main/shared;
- the description plus its version tag (` (גרסה X.Y.Z)`) is longer than 1024 characters.

**Every skill always shows its version once installed** (Omri, 2026-11-07), so he can tell whether he has the newest one. The build adds `meta.yaml`'s `version` to the SKILL.md that goes into the zip (and the site viewer): ` (גרסה X.Y.Z)` at the end of the description (Gemini's skill list shows it) and a line `> גרסה X.Y.Z · עודכנה YYYY-MM-DD · הגרסה העדכנית: <page>` under the frontmatter. Don't write the version into `skills/*/SKILL.md` by hand; bump `version` and `updated` in `meta.yaml` on every change to a skill.

Every zip holds one skill: one folder named exactly like the skill, with only `SKILL.md` in it (no hidden files, a fixed date, so the bytes only change when the skill does). That is the layout Gemini expects.

## Deploy

- DNS `skills.omri-iram.co.il` → VPS 147.79.114.195. nginx site `/etc/nginx/sites-available/skills.omri-iram.co.il` (copy of `deploy/skills.omri-iram.co.il.conf`), Let's Encrypt, files in `/var/www/skills`.
- **Push to main is the deploy.** On the VPS, `skills-hub-deploy.timer` runs `deploy/update.sh` every 5 minutes from the clone at `/root/Projects/skills-hub`: if `origin/main` moved it pulls, runs `npm ci`, `npm test`, `npm run build`, and only then rsyncs `dist/` into `/var/www/skills`. A failing build leaves the live site as it was. Logs: `journalctl -u skills-hub-deploy`.
- Deploy now instead of waiting: `ssh root@100.94.153.60 "systemctl start skills-hub-deploy"` (or `bash deploy/update.sh --force` in the clone).
- A change in `deploy/*.conf`, `.service` or `.timer` is not picked up by the timer: copy it into place by hand, then `nginx -t && systemctl reload nginx` or `systemctl daemon-reload`.
- GitHub Actions (`.github/workflows/check.yml`) runs the same test and build on every push, so a broken skill shows a red check on GitHub too.

## Admin screen (Omri, 2026-11-17)

- https://skills.omri-iram.co.il/admin, one password (`ADMIN_PASSWORD` in `deploy/skills-hub-admin.env` on the VPS, gitignored; a copy in `~/.claude/secrets/skills-admin.env`). No QR: private.
- Each skill: "להסתיר מהאתר" / "להחזיר לאתר" (adds or removes `hidden: true` in its meta.yaml) and "למחוק לגמרי…" (a confirm page, then deletes the folder and removes it from `bundles.yaml`).
- **Beta pages** (Omri, 2026-11-23): a hidden skill with `beta_form: <code>` in meta.yaml gets `/beta/<name>/` (what it does, what should come out, the `uses` requests, its zip at `/beta/<name>/<name>.zip`, and buttons to the Event Engine results form `events.omri-iram.co.il/p/<code>`). noindex, not in the sitemap, linked from nowhere on the site: only the beta email (Listmonk `scripts/skills_beta_draft.py`) and the form intro link to it. Remove `beta_form` when the skill returns to the site or the beta ends.
- `hidden: true`: `loadSkills` still checks the skill, but returns it in `hidden`, not `skills`: no page, zip, card or skills.json entry, and it leaves every bundle. A shown skill may not require a hidden one (the build stops), so the screen refuses to hide a skill another shown skill needs.
- `admin/server.js` (node, no new deps), `skills-hub-admin.service` on 127.0.0.1:5047. It works in its own clone `/root/Projects/skills-hub-admin` (reset to origin/main before every action; the service needs HOME=/root so gh can log in to GitHub), commits `admin: hide <name>` to main, pushes, then runs `systemctl start skills-hub-deploy`. So pull before working on the laptop: the admin may have pushed.
- Local test: `ADMIN_PASSWORD=x ADMIN_SECRET=y DRY_RUN=1 ADMIN_REPO=<a git copy of skills/ + bundles.yaml> node admin/server.js` (no fetch, push or deploy).
- `deploy/update.sh` restarts the admin service only when `admin/`, `lib/` or the package files changed.

## Video helper (Omri, 2026-11-19)

Help for recording a video about a skill: 2 demo requests, Gemini's answer without the skill and with it, and 3 things to point at on camera. Only Omri sees it.
- On the skill page: a side panel (`assets/video-help.js`, loaded only on `/skills/*` pages). Key **H** (KeyH, so also on a Hebrew keyboard) hides it completely and the page stays clean after a reload (localStorage). Other visitors get nothing: the script asks the server only when the `skills_admin_seen` cookie exists (set at login and on every `/admin` visit, no secret in it), and the server answers only with the real login cookie.
- On a phone: `/admin/video/<name>`, the same content as a page (the admin list has a "🎬 עזרה לסרטון" button per skill).
- The content is NOT in git (the repo is public): one `<name>.json` per skill in `VIDEO_HELP_DIR` on the VPS, default `/root/Projects/skills-video-help`. Read by `/admin/api/video-help/<name>`.
- Made by `video-help/make.py` (Python 3.12): Claude (`claude-opus-5-5`) picks the requests and the points, as Omri's rule says; Gemini API (`gemini-3.5-flash`) answers once with no skill and once with the skill and its `requires`. Output in `video-help/data/` (gitignored), then `scp video-help/data/*.json root@100.94.153.60:/root/Projects/skills-video-help/`. About 2 minutes per skill; 6 at a time. A changed skill: `--skills <name> --force`.
- Local check: `ADMIN_PORT=5047 node test/serve.js` sends `/admin/*` to a local DRY_RUN admin server, so the panel works on one origin.

## Site numbers (Omri, 2026-11-19)

- `/admin/stats` (button on `/admin`): visitors, downloads per skill, where they came from, phone or computer, per day; 7 / 30 / 90 days. Code: `admin/stats.js`.
- Source: the site's own nginx log, `/var/log/nginx/skills/access.log`, JSON lines (`log_format skills_json` in `deploy/skills.omri-iram.co.il.conf`), kept 90 days by `deploy/skills-hub.logrotate` (copy at `/etc/logrotate.d/skills-hub`). Omri's visits (cookie `skills_admin_seen`) and bots are left out. Nothing runs in the visitor's browser and no cookie is set for this.
- `history-before-2026-11-19.log` in the same folder: the old lines from nginx's shared log (`deploy/import_old_log.py`), skill pages and zips only, from 8.11.2026. They include Omri's own visits.
- A visitor = one address with one browser. A link with `?utm_source=whatsapp` (or newsletter, facebook, qr…) is counted under that source.

## Share links (Omri, 2026-11-20)

- On every skill page, the home page, `/bundles/` and every bundle page (Omri, same day: "also the home page and the bundles"), the admin side panel (`assets/video-help.js`, shown also with no video helper) has "🔗 לינק לשיתוף": Omri writes where he shares the page ("קבוצת מורי מתמטיקה"), and gets a go.omri-iram.co.il short link for that one place, copied at once. The video helper part shows only on skill pages.
- Behind it: `https://skills.omri-iram.co.il<page>?utm_source=s-<id>` (6 letters). Each entry has `page` (`/`, `/bundles/`, `/bundles/<id>/`, `/skills/<name>/`, checked by `checkPage`); the first links have only `skill` (`pageOf` reads both). `admin/share.js` makes the short link through the go-shortener API on the VPS (`GO_ADMIN_PASSWORD` in `deploy/skills-hub-admin.env` = the go-shortener's own `ADMIN_PASSWORD`) and keeps the list in `SHARE_FILE`, default `/root/Projects/skills-share/links.json`. NOT in git: the repo is public and the labels name Omri's groups.
- Routes: `GET /admin/api/share?page=<path>` (that page's links with counts, for the panel; the older `/admin/api/share/<name>` still works), `POST /admin/api/share` (page or the older skill, label). Login cookie only, JSON.
- `/admin/stats` → "🔗 לינקים ששיתפת" (`#shares`): per link, clicks (the go-shortener's count), visitors, who downloaded after, who left an email after. A visitor belongs to the last share link they opened. The sources table names a share link by its label.

## Hormozi parts (Omri, 2026-11-19)

- **Share picture:** `assets/og.png` (1200x630) from `deploy/og/og.html`; render again with `deploy/og/make_og.ps1`.
- **No proof line** on the home page: Omri removed "יותר מ-150 מורים..." on 2026-11-23. Do not add a download count back without his ask.
- **Before/after PDF** (Omri, 2026-11-27): `assets/skills-examples.pdf`, 8 A4 pages: a cover and one page per shown `main` skill, 2 `fixes` rows with their real shots each, and the other 2 `uses`. Linked under the hero buttons on the home page (the link shows only when the file exists). Made by `py -3.12 deploy/pdf/make_pdf.py` (Edge through playwright); the skills and rows are in `PICK` there. Run it again after a change to one of those skills' `simple`, `uses` or `fixes`, or a new shot; a new shown skill gets a line in `PICK`.
- **Next workshop box:** `workshop.yaml` (date text, price, link, `until`). Home page and every skill page. `assets/app.js` removes it in the browser after `until`; the build leaves it out once `until` has passed. No file = no box.
- **Pictures inside "איך זה עוזר?"** (Omri, 2026-11-21: "בתוך הטבלה"; replaced the one big compare picture, which was deleted): under each `fixes` row, Gemini's real answer without the skill (on the "בלי" side) and with it, cropped to that spot and marked, at phone width (440 CSS px, readable at 375). A click opens the picture alone. Files: `shots/<name>.json` + `assets/shots/<name>-<n>-before|after.webp`, made by `py -3.12 deploy/shots/make_row_shots.py [--skills a,b]` from `video-help/data/<name>.json` (the same answers the quotes come from; scp them from the VPS first). It renders with skill-tests' `shots.py` `page()` (one shot renderer, NOTES.md item 40). What to mark in the "with" answer is in `deploy/shots/anchors.json` (Claude picks it per row; optional `above` = px of context above). A row is matched by its `quote`: after a change to a row, run the script again; a test fails if a pair names a quote that no row has. A row with no entry has no picture. **Every shown skill needs rows and a pair for each row** (Omri, 2026-11-21: "אני לא רואה שבכל הדפים של הסקילים יש את הטבלאות"; a test fails otherwise). A row can also come from a skill-tests run (anchors.json `run`, `case`, `label`: the 'without' answer is `results/<run>/_before/<case>.json` from `shots.py`). For a Word-file skill the mistake or the fix may be on the page: `before_img` / `after_img` = `{"png": "<run>/shots/<case>-before.png", "box": [x0,y0,x1,y1], "point": [x,y]}` crops the page picture shots.py made, with a ring at `point` and the arrow in the margin.

## Rules

- Hebrew, right to left, logical CSS only (`margin-inline-start`, not `margin-left`). Code, file names and skill names are LTR islands (`<code dir="ltr">`, `<bdi>`). The SKILL.md viewer uses `unicode-bidi: plaintext` so each line picks its own direction.
- The page loads nothing from another site (CSP in the nginx file): fonts, favicon and the QR are local files.
- The QR (drawn in `build.js`, hidden under 560px) holds only `https://skills.omri-iram.co.il/`.
- The favicon comes from claude-config's `scripts/favicon/make_favicons.py` (row `skills`, glyph `layers`, #BEC81E). Change it there and re-run, not by hand.
- Downloads are free for everyone, with no sign-up and no analytics. The one form is the optional sign-up at `/#signup` (Omri, 2026-11-11): a weekly skills email (business Listmonk list 106) and beta testers (list 107). `POST /signup` → listmonk-selfservice `/skills/signup` → Listmonk's own `/subscription/form`, single opt-in behind Altcha; both lists are tagged `no-digest`, so these people never get the business weekly through them. The form's nginx routes and CSP are in `deploy/skills.omri-iram.co.il.conf`. Detail: the Listmonk repo, `selfservice/skills_signup.py`.
- `dist/skills.json` is read every Thursday 09:00 by Listmonk's `scripts/skills_weekly_draft.py`, which makes a draft for list 106 of the `main` skills whose `updated` is in the last 7 days. So a skill's `updated` date is what puts it in the weekly email.
- The site shows Gemini only for now (Omri, 2026-11-11): `SHOWN_PLATFORMS` in `build.js` hides Claude and ChatGPT tags, filters and install steps. meta.yaml still lists them.
