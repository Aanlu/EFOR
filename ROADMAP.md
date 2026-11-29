# Roadmap

The release-level tracking issue is [#6](https://github.com/Aanlu/EFOR/issues/6).
This file summarizes its phases; the issue is the source of truth for checkboxes.
Status: in development. [CHANGELOG.md](./CHANGELOG.md) records only merged changes.

## v0.3.0 — Event-driven core and dynamic UI

### Complete

- Phase 1: refactoring and isolation.
- Phase 1.5: memory and path sanitization.
- Phase 2: timestamped logging to `debug.log`.
- Phase 3: event-driven input, including resize events (#19, #20).
- Footer feedback and confirmation prompts (#10, #11).
- Repository documentation, templates and labels (#12, #13).
- CI on `windows-latest` for Debug and Release (#14).
- GCC/MinGW portability fixes (#15, #16).
- English user-facing strings (#17, #18).

### In progress

- Console width and height in `AppState` (#21).

### Pending

- Dynamic `MAX_VISIBLE_ITEMS` with a scroll offset.
- `ui_render_header`, `ui_render_body` and `ui_render_footer`.
- Dirty flags for partial redraw.
- Command history with up/down arrows in `STATE_COMMAND_INPUT`.
- `CHANGELOG.md` final entry and CMake version 0.3.0.
- Pre-release tag `v0.3.0` with a Windows build.

## Beyond v0.3.0

- Broader POSIX backend so the "cross-platform" topics describe shipped code,
  not only the architecture.
- Expanded command set before announcing a functional alpha publicly.
- Coverage reporting once the test suite grows.
