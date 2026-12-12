# T59 verification

## Track volume and pan automation

- The user approved holding the last written value between strokes and after the final stroke.
  The manual control supplies the value before the first stroke.
- The model test covers gaps, the last-value hold, and overwriting a subrange of a curve.
  The session test verifies a single history step, undo, redo, and persistence after opening
  the saved project again.
- The production callback test plays constant stereo input through a loop and checks manual
  volume and pan before the first point, held automation after the stroke, and reevaluation
  on loop wrap. The callback allocator detected neither allocations nor releases.
- The GUI input test submits one write when the drag ends. The automation gallery renders
  were reviewed at [760 points](../UI/snapshots/egui/t59-automation-760.png) and
  [1024 points](../UI/snapshots/egui/t59-automation-1024.png).
- Locked check, build, format verification and Clippy passed. The standard test suite
  passed with 438 passed and 42 ignored. The explicitly selected full gallery widget ID sweep
  passed with the Automation Curve and Pointer transition included. CI remains pending.
- The user confirmed the result in the live Clef build. In the 8-second listening project,
  Volume reached −9 dB at 2 seconds and held, Pan reached 85% right at 4 seconds and held, and
  both returned to their initial values when the loop wrapped.
- The standalone T59 commit candidate passed the locked all-target check, formatting, Clippy,
  and build. Its standard suite passed with 433 passed and 42 ignored, and its own gallery
  renders were regenerated at both widths.

## Shared sequencer chrome

- The user specified that Edit should keep the sequencer's track headers and timeline. Both
  modes now draw the same header and ruler components. The in-place note grid and sequencer
  rulers share a viewport, including while scrolling or zooming.
- The regression compares track and Master meter bounds and the Bars and Time ruler-label bounds
  through the mode switch, checks that the note grid starts at the Edit ruler's timeline origin,
  and checks that Loop and Punch are available.
- The two-width T59 gallery was regenerated. The main test suite passed with 434 passed and
  42 ignored. Formatting, Clippy, the full gallery widget ID sweep, and the locked build passed.

## 2026-12-11

- The user approved the in-place editor, direct Glue stroke, and one shared toolbar. They
  requested glyphs with tooltip labels in place of text where practical.
- Verification exercises MIDI region spray as a single transaction, MIDI region glue with
  preserved event positions, sparse stroke intersections, and shape sampling at a square edge.
- The session audio test checks an in-place float WAV with a silent gap and one undo step.
- Cancellation preserves the original regions and history cursor and publishes no bounce file.
- `cargo check --locked`, `cargo build --locked`, `cargo fmt --all --check`, and
  `cargo clippy --all-targets --locked -- -D warnings` passed locally. `cargo test --locked`
  passed with 434 passed and 42 ignored. No CI or manual listening result was recorded.
- The Arrangement, Edit, and empty Edit gallery renders were generated at 1024 and 760 points.
  The toolbar glyphs and the compact editor controls remained visible in the reviewed renders.
- The explicitly selected, normally ignored widget ID sweep across all gallery cases passed.
- The remaining product scope and acceptance are tracked by the [specification](../specs/T59-editing-toolbar.md).

## 2026-12-12 — Unified footer view switcher and Draw workflow

- Removed `Arrangement` and `Edit` from `tool_row`, leaving `tool_row` strictly for track search,
  track creation (`+`), the six editing tools (`Pointer`, `Draw`, `Spray`, `Eraser`, `Glue`,
  `Automation Curve`), and arrangement fit controls inside disjoint `ui.new_child` regions.
- Redesigned `Icon::Lanes`, `Icon::Keys`, and `Icon::Faders` as minimal 1.5-pt linear glyphs and
  grouped `[Arrangement] [Edit] | [Mixer]` centered in the footer `status_row` with exact width
  (`3 * TOOL_TARGET + DIVIDER_WIDTH`), immediate `open_requested_roll()` opening, direct 1-click
  switching between views without first closing the current view, and independent Edit/Mixer
  `Close` controls with Edit + docked/detached Mixer coexistence.
- Added `primitives::icons::paint_pencil_cursor` and `EditTool::apply_cursor` (haloed vector
  pencil cursor anchored at the tip) on Piano Roll and Arrangement lanes during `EditTool::Draw`.
- Added Piano Roll Draw ghost note preview (`NoteStyle::ghost`), hovered keybed pitch highlight,
  and sticky note duration (initialized from active `Snap`, updated on Draw commit and Pointer
  `NoteDrag::Resize`, reset on `Snap` change, and unaffected by `Escape` cancellation).
- Automated tests passed (`cargo test --locked`: 442 passed, 42 ignored across 17 suites), including
  `draw_tool_uses_pencil_cursor_ghost_preview_and_sticky_duration`,
  `pointer_note_resize_updates_draw_sticky_duration`,
  `pointer_clicks_select_tools_in_edit_and_switch_footer_views`, and the full ignored widget ID
  sweep `gallery::tests::state_changes_keep_widget_ids_in_every_gallery_case` (80.17s).
- Formatting (`cargo fmt --all --check`), Clippy (`cargo clippy --all-targets --locked -- -D warnings`),
  and debug build (`cargo build --locked`) passed.
- On 2026-12-12 the user verified the updated interactive build manually and approved closing T59.

## 2026-12-12 — Closeout and CI

- GitHub Actions macOS CI passed on task revision `79f6f1f` ([run 48996034662](https://github.com/alearcy/Clef/actions/runs/48996034662)):
  `macOS arm64 / checks` succeeded in 4m2s and `macOS arm64 / fixtures` succeeded in 6m15s.
- Task marked Done in `docs/specs/T59-editing-toolbar.md` and removed from `TASKS.md`.
