# Changelog

All notable changes to this project are documented here. The format is based
on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Dates use ISO 8601.

Release tracking: [#6](https://github.com/Aanlu/EFOR/issues/6).
Plans are tracked in [ROADMAP.md](./ROADMAP.md).

## [Unreleased]

### Added

- Event-driven core, file-based logging and input failure handling (#5).
- Footer status messages and visible `y/n` confirmation prompts (#11).
- Repository contribution guides, issue templates and PR template (#12).
- Standardized labels and repository description (#13).
- GitHub Actions CI for Debug and Release on `windows-latest` (#14).
- GCC/MinGW build support without truncation warnings (#16).
- English user-facing strings and test banners (#18).
- `ENABLE_WINDOW_INPUT` so terminal resize events reach the controller (#20).

### Changed

- Console rendering now delegates footer text to `app_state_footer_text()`.
- Test targets keep assertions active in Release builds.

[Unreleased]: https://github.com/Aanlu/EFOR/compare/main...HEAD
