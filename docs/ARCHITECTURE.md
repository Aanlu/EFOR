# Architecture

EFOR is a terminal file explorer written in C99. The main design goal is to
keep application rules independent from Windows-specific code so the logic can
be read, tested and eventually ported.

## Layers

- **Core** (`src/core`, `include/core`): state, lifecycle, controller, command
  executor, parser helpers, logger and path utilities.
- **Interfaces** (`include/core/interfaces`): abstractions for console input,
  filesystem operations and directory reading.
- **Platform** (`src/platform/windows`): Win32 implementations of those
  interfaces.
- **Tests** (`tests`): unit and integration checks driven by CTest.

The core never calls Win32 directly. It talks to interfaces, and the executable
wires the Windows implementations at startup.

## Runtime flow

1. `main()` initializes `AppState` and the platform input backend.
2. `handle_input()` blocks in `input_get_action()`; there is no polling loop.
3. The controller dispatches the event according to `AppStateMode`.
4. Commands are parsed by `command_parser.c` and executed by
   `command_executor.c`, which writes results into `status_message`.
5. `fs_print_directory_content()` renders the listing and asks
   `app_state_footer_text()` what belongs in the footer.

Rendering is intentionally thin. The decision about what text to show lives in
`app_state`, not in the Win32 renderer.

## Important invariants

- The original console mode is restored on shutdown and on early exit.
- String copies are explicitly bounded; no unchecked `strcpy`/`sprintf`.
- Rules that can be tested without a console are implemented as pure helpers.
- Test targets compile with assertions active even in Release builds.
- CI builds and tests both Debug and Release on `windows-latest`.

## Testing strategy

- Pure core logic is tested directly, without Win32 or a real terminal.
- Controller behavior is tested with injected `InputEvent` values.
- Redirected stdin is covered by an integration test that expects an input
  initialization error.
- Manual checks are still required for visual behavior such as resizing the
  terminal.

## Where to make changes

- New command: extend the parser, the executor and the command documentation.
- New platform backend: implement the interfaces under `src/platform/`.
- New UI rule: add a pure helper in `app_state`, then call it from the renderer.
- New state field: initialize it in `init_app_state()` and cover it with tests.
