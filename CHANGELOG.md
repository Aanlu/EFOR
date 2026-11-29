# Changelog

All notable changes to this project are documented here. The format is based
on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Dates use ISO 8601.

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

## [Planned for v0.3.0]

- Console width and height stored in `AppState` (#21).
- Dynamic visible item count with scroll.
- Layered rendering helpers and dirty flags.
- Command history with arrow keys.
- Version bump, final changelog entry and pre-release tag with a Windows build.

[Unreleased]: https://github.com/Aanlu/EFOR/compare/main...HEAD
