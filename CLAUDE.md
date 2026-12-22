# Project notes for Claude

Global rules apply (`~/.claude/CLAUDE.md`). This file adds only what is specific to this project and does not copy them.
Where the two conflict, ask the maintainer. Re-read the global file at the start of a session: it changes.

## What this is

A personal portfolio site, rebuilt from scratch to remove every trace of an old Envato template. The new site lives in
`next/`. The old template files at the repo root are the live site until the final "swap" change; do not edit or
delete them before then.

## Hard constraints

- Plain HTML, CSS and JavaScript. No framework, no build step, no npm dependencies, no CDN calls. Scripts are plain
  files (not ES modules) so the site also works when `index.html` is opened from disk.
- All text and data live in `next/js/content.js` (`window.SITE`). Never hard-code facts in `desk.js`, `report.js` or
  the HTML. Both views must keep reading from that file.
- Build DOM with `textContent` and element creation, not `innerHTML`, for anything derived from content.
- Do not guess facts about the maintainer. Ask. Examples that were deliberately left out until given: the year they moved to
  the UK, the resume file, real tool-usage weights (`tools[].weight` are placeholders).
- The Web3Forms key in `content.js` is public by design; do not treat it as a secret, and do not add other secrets.
- Contact details in `content.js` (email, phone) are real and public by design: this is a portfolio, and the maintainer
  accepts it. This is the one exception to "no real data in the repo". Phone numbers are not a primary contact route.
- Do not set up DNS or the `CNAME` file before the swap change, so the old template is never shown on the new domain.

## Commands

There is no install, type check, unit test or build step (no `package.json`). Open `next/index.html` in a browser to run
the site. The checks that exist are under "How to check work". CI (`.github/workflows/ci.yml`) runs the first of them
and a missing-file check on `next/index.html`.

## Structure

See `README.md` for the file map. Key points:
- `app.js` picks the view (hash, then stored choice, then screen size / reduced motion), re-lays out the Desk when it is
  shown (a hidden view cannot be measured), and mounts `Desk` and `Report`. Each of those adds the contact form by
  calling `ContactForm.create(site)`.
- `desk.js` has three layouts: hand-placed scatter at 1180px and up (the `POS` table: x, y, tilt on a 1200px board),
  tidy columns from 700 to 1179px, stacked under 700px. Items move by pointer or arrow keys.
- Scatter was tuned by screenshot: below about 1180px it covered text, so do not lower `SCATTER_MIN` without checking.
- `report.js` computes the timeline year range and bar positions from `experience[].start/end`.
- `contact-form.js` returns `null` when `contact.formKey` is unset, so no broken form is ever shown.

## Conventions

- Behaviour respects `prefers-reduced-motion` (no animated count-up, no tidy animation).
- Interactive things must work from the keyboard and carry accessible names.
- Git on Windows warns "LF will be replaced by CRLF". This is expected and harmless.

## How to check work

- `node --check` on every file in `next/js/` (also run by CI).
- Screenshots with headless Edge:
  `"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless --disable-gpu --no-first-run --user-data-dir=<temp dir> --window-size=1400,1900 --virtual-time-budget=5000 --screenshot=<file.png> "file:///.../next/index.html#desk"`
  Use `#report` for the Report. Add `--force-prefers-reduced-motion` to see final values of the count-up.
- Limits of that setup: it will not render narrower than about 500px; it cannot drag or press keys; its animation clock
  is not normal; its network calls to Web3Forms failed, so only a real browser can confirm delivery.
- There are no automated tests, so the definition of done is met by the checks above plus a stated list of what a person
  still has to try. Cross-feature manual checks are not yet written down as a checklist.
- Say plainly in each PR what was not run. A person must still try dragging, keyboard use, phones and screen readers.

## Roadmap

This is the one tracking list for agreed work. Rule: when a feature or task is agreed in chat, add it here in the same
change, and remove it when it is merged. Every handover lists everything below, not only open pull requests.

Done and merged (do not redo): avatar pop-up (#8), share-preview tags, sitemap and robots (#9), self-hosted fonts (#12),
timeline walker, role flags and places, section menu (#15), review notes (?review, #17 to #19), repo setup and CI (#20),
problem-solver headline, holding page with the 3D desk (#21, #22; live on Cloudflare as a Worker until the swap; its
wording lives in `holding/holding.js`, separate from `next/`).

Agreed, not built:
- **Corrections and tools**: bring `content.js` in line with the career bank. Decided: RADET was used in 113
  facilities; Tableau and Filmora come off the tools list. Also: 25+ telehealth providers interviewed (site says 21),
  "Digital Health Analyst" (site says Specialist), "ACE Strategy & Consult Limited", the UNICEF title, video editing
  since 2024 (site says "a few months"). Tool weights come from career-bank levels: strong 3, working 2, basic 1.
- **Timeline detail**: flags and places per role are done (#15). Still to do: show roles within each year (months and a
  stop per role) and refined role text, keeping title, dates and place readable at a glance. Waits for the maintainer's
  career-hub data.
- **Personalised icons**: every icon on the site, favicon included, drawn for this site; no stock icons.
- **Resume PDF** and domain confirmation for share-preview URLs: waiting on the maintainer.
- **The swap change**, last: DNS, `CNAME`, hosting. Steps are in `holding/SWAP.md`; remove `holding/` afterwards. Stay
  on GitHub Pages with a public repo unless the maintainer decides otherwise. Planned around the end of December 2026.

Not decided: restyling the Desk view to match the holding page's 3D look, and launching the Report first.

Not yet seen in a real browser: the section-menu button's narrow-window fallback (bottom-left), phone widths, dragging,
and its fade-in.
