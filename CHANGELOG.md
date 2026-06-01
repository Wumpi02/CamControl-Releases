# Changelog

All notable changes to CamControl are documented here. This project follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Sections per release:
- **Added** — new user-visible functionality
- **Changed** — behaviour of existing functionality
- **Deprecated** — soon-to-be-removed functionality
- **Removed** — functionality dropped this release
- **Fixed** — bug fixes
- **Security** — vulnerabilities addressed

## [Unreleased]

### Added
- No user-facing changes yet.

## [1.0.21] — 2025-07-18

### Added
- No user-facing changes yet.

## [1.0.20] — 2026-05-24

### Added
- `.editorconfig` for consistent formatting across editors.
- `.github/` issue + pull-request templates and `FUNDING.yml`.
- `CHANGELOG.md`, `TRADEMARK.md`, `NOTICE.md` as part of the OSS launch pack.
- The in-app Help area now contains the migrated German/English handbook
  content under `wwwroot/help/`, replacing the legacy source folder.

### Changed
- Help articles are now the canonical documentation source inside the app; the
  migrated handbook chapters were aligned to the current route structure.
- The Help overview now orders numbered handbook chapters by their title
  prefix (`01`, `02`, …) before any unnumbered legacy stub entries.
- Project memory / TODO sweep: confirmed prior hardening of PTZ touch
  controls (touch-action, pointer fallbacks, visibilitychange / blur /
  pagehide emergency-stop) and installer admin / runtime gating remains in
  place — no behavioural changes required.

### Fixed
- The Help landing page no longer appears jumbled after the handbook migration;
  chapter-based ordering is preserved on the overview page.

## [1.0.10] — 2026-05-15

The first build deployed on the NAK production machine. Used as the
baseline for the live-test bug list captured in project memory.

### Notes
Historical releases prior to the OSS launch were tagged in-source only and
are not described in detail here. Future releases follow Keep-a-Changelog
discipline.

[Unreleased]: https://github.com/inducept/CamControl/compare/v1.0.21...HEAD
[1.0.21]: https://github.com/inducept/CamControl/releases/tag/v1.0.21
[1.0.20]: https://github.com/inducept/CamControl/releases/tag/v1.0.20
[1.0.10]: https://github.com/inducept/CamControl/releases/tag/v1.0.10
