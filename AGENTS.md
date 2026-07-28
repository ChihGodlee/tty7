# Project agent memory

This file is the project's committed home for project-intrinsic agent knowledge: build, test, release, architecture, and sharp-edge notes that should travel with the code.

- Add durable project-specific notes here as they are discovered through real work.

## Testing UI behaviour without launching the app

The GUI must not be launched to check a UI change; there is enough headless
machinery that it usually isn't needed either.

- `ui::app::test_window::harness` / `harness_with_pane` build a real (headless)
  gpui App + Window around `Tty7App`, the second with one quiet socketpair-backed
  pane already in a tab. `terminal::view::quiet_test_pane` is that pane.
- **Frame counting.** gpui's test build redraws every dirty window from inside
  `flush_effects`, so a paint that notifies keeps that loop turning.
  `ui::app::render_probe` counts window draws on the current thread, which makes
  "did this window reach render idle?" a headless assertion — see
  `ui::file_tree::render_idle_gpui_tests` for the pattern (arm, run the executor
  to quiescence, advance the clock, read the count). `render_probe::arm` takes a
  budget so a repaint loop fails the test instead of hanging it.
- `window.request_animation_frame()` does **not** drive frames under the test
  platform — only `cx.notify()` does. An animation-driven loop needs a different
  instrument.
- At runtime, `TTY7_PROFILE=1` reports per-view element-build time *and* calls/s
  (`ui::perf`), which is the signal for a view rebuilding in a notify loop.

## Maintaining this file

Keep this file for knowledge useful to almost every future agent session in this project.
Do not repeat what the codebase already shows; point to the authoritative file or command instead.
Prefer rewriting or pruning existing entries over appending new ones.
When updating this file, preserve this bar for all agents and keep entries concise.
