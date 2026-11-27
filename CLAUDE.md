# ERGO Female Leadership Summit · Copilot workshop site

Published copy of a 45-minute, hands-on Microsoft Copilot workshop: a quiz, guided trails in
PowerPoint or Excel, and downloadable custom skills.

## Current state

_Last updated: 2026-11-27_

- **Phase:** live. The site is published at
  https://dholliday.github.io/ergo-female-leadership-workshop/
- **Done:** initial site import; GitHub Pages enabled (source: GitHub Actions); publish
  workflow in place and passing on Node.js 24 action versions.
- **Remaining:** nothing planned.
- **Decisions locked:**
  - This repo is a publish target, not the source. `site/` is generated in the workshop
    source repository (`workshop-site/adventure/`) and copied here.
  - Deploys go through `.github/workflows/publish.yml`, not a `gh-pages` branch.
- **Known issues / open items:** none.

## Layout

- `site/` — the static site: plain HTML, CSS and JavaScript, no build step. Works offline
  from the folder.
  - `site/assets/` — styles, scripts, data files (`*-data.js`, `content.js`), clips, media,
    vendored GSAP.
  - `site/downloads/` — skill packs and sample files attendees download.
- `.github/workflows/publish.yml` — deploys `site/` to GitHub Pages.

## Working rules

- **Pushing to `main` publishes publicly.** Every push redeploys `site/` to the live URL, and
  the repo itself is public. Confirm before pushing.
- **Don't hand-edit `site/`.** Change it in the source repository and copy the result here;
  edits made only here are lost on the next copy.
- **No test suite or build.** There is nothing to run locally beyond opening
  `site/index.html`. Verify a deploy by watching the publish run and loading the live URL.
- All figures, business units and events in the content are invented for training. They are
  not ERGO results; keep it that way.
- Record notable changes in `CHANGELOG.md` under `[Unreleased]`.
