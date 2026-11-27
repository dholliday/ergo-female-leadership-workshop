# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). This project
does not use version numbers; the live site always reflects `main`.

## [Unreleased]

### Added

- Workshop site under `site/`: quiz, guided PowerPoint and Excel trails, clips, media and
  downloadable skill packs.
- GitHub Pages publish workflow (`.github/workflows/publish.yml`) that deploys `site/` on
  every push to `main`, with a manual trigger.
- `CLAUDE.md` and this changelog.
- README credit naming [fizamusthafa](https://github.com/fizamusthafa) as the original author
  of the workshop.

### Changed

- Publish workflow actions bumped to their Node.js 24 releases (`checkout@v7`,
  `configure-pages@v6`, `upload-pages-artifact@v5`, `deploy-pages@v5`).

### Fixed

- README live site link now points at
  https://dholliday.github.io/ergo-female-leadership-workshop/.
