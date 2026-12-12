# T55 — Drag Handles and Pointer Cursors — Evidence

[Specification](../specs/T55-drag-handles-and-cursors.md) and [approved mockup](../UI/proposals/T55-drag-handles-and-cursors.md).

## 2026-12-11 — Approval and implementation

- The user called out the low visibility of the existing MIDI note grips and agreed to improve
  cueing across the piano roll, arrangement MIDI clips and audio parts, and the Loop and Punch
  bands. The user approved the annotated mockup before implementation.
- The implemented Loop and Punch hover grip uses a dark outline so the thicker grip remains
  visible over the existing range fill. The active Loop fill and its grip share the same color.
- Pointer tests compare hover and drag cursors with the note resize, MIDI repeat, audio move and
  trim, and Loop/Punch gesture outcomes. Existing audio fade precedence and MIDI trim/repeat
  distinctions are exercised. Geometry tests cover narrow notes and parts, clipped edges, and
  the nearest-locator rule including ties. Session-backed Loop tests confirm a single undo step.
  The Punch test checks Option for tick precision and Escape cancellation.

## Verification

- `rtk cargo check --locked`, `rtk cargo build --locked`, `rtk cargo fmt --all --check`, and
  `rtk cargo clippy --all-targets --locked -- -D warnings` passed locally.
- `rtk cargo test --locked` passed with 428 tests and 42 ignored tests across 17 suites.
- Gallery — `rtk cargo run --locked -p clef-ui --example t55_gallery -- docs/UI/snapshots/egui 1024`
  and the corresponding `760` and `1024 2` runs capture the production drawing and hit testing.
  All eight cases were captured at each scale and visually compared with the mockup. On this
  display, macOS limited the 2× captures to 2048 × 1316 pixels. The 1× captures have the full
  768-point height at both widths. The renderer's PNGs show grip states and previews. Cursor shapes are verified by input tests and
  depicted in the mockup. Representative frames include [primary note](../UI/snapshots/egui/t55-roll-selected-1024.png),
  [resize preview](../UI/snapshots/egui/t55-roll-resize-1024.png),
  [MIDI repeat](../UI/snapshots/egui/t55-midi-repeat-760.png),
  [audio trim](../UI/snapshots/egui/t55-audio-trim-760.png), and
  [Loop edge](../UI/snapshots/egui/t55-loop-edge-1024.png).
- Graphify was refreshed and consulted for the editing code. The task specification and the mockup
  text contained 947 words measured with `wc -w` at implementation review. This count covers
  those two documents only and excludes code and the wider UI reference.

## Open verification

Manual acceptance in the interactive app and green CI on the task revision remain pending.

## 2026-12-12 — Sober tactile grips and body-hover revision

- Replaced the faint primary-only white line with sober tactile inset end-cap grips: subtle
  `theme::shade(45)` edge zone, slim `CAP_LIGHT` (85%) vertical tick, and faint `theme::shade(75)`
  inner edge shadow on all selected notes and any hovered note (`>= HANDLE_MIN_NOTE`, 9 pt), with a
  soft `ACCENT` (28%) edge wash and crisp `2 pt` `ACCENT` tick on edge hover or active resize.
- Added `NoteStyle::hovered` and tracked `hover_note` across both `NoteDrag::Move` and
  `NoteDrag::Resize` so hovering an unselected note's body reveals its resting grips alongside the
  open-hand cursor.
- Updated the approved proposal mockup (`docs/UI/proposals/T55-drag-handles-and-cursors.png`),
  component doc (`docs/UI/components/note.md`), and task specification.
- Automated tests passed (`cargo test --locked`: 442 passed, 42 ignored across 17 suites), including
  `hovering_an_unselected_note_body_shows_resting_grips` and the full ignored widget ID sweep
  `gallery::tests::state_changes_keep_widget_ids_in_every_gallery_case` (80.17s).
- Formatting (`cargo fmt --all --check`), Clippy (`cargo clippy --all-targets --locked -- -D warnings`),
  and debug build (`cargo build --locked`) passed.
- On 2026-12-12 the user verified the updated interactive build manually and approved closing T55.

## 2026-12-12 — Closeout and CI

- GitHub Actions macOS CI passed on task revision `79f6f1f` ([run 48996034662](https://github.com/alearcy/Clef/actions/runs/48996034662)):
  `macOS arm64 / checks` succeeded in 4m2s and `macOS arm64 / fixtures` succeeded in 6m15s.
- Task marked Done in `docs/specs/T55-drag-handles-and-cursors.md` and removed from `TASKS.md`.
