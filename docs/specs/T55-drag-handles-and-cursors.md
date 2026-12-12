# T55 — Drag Handles and Pointer Cursors

- **Status** — Done — completed 2026-12-12. Original specification and mockup approved 2026-12-11; 2026-12-12 revision approved and verified manually. Passed macOS CI on task revision `79f6f1f` ([run 48996034662](https://github.com/alearcy/Clef/actions/runs/48996034662)).
- **Task** — [T55](../../TASKS.md)
- **Prerequisite** — [T20](T20-regression-harness.md), completed 2026-12-09.
- **UI proposal** — [T55 Drag Handles and Pointer Cursors](../UI/proposals/T55-drag-handles-and-cursors.md).
- **Evidence** — [Implementation and verification record](../evidence/T55-drag-handles-and-cursors.md).

## Goal

Make existing move and edge gestures easier to discover and grab. The user highlighted the low
visibility of the piano-roll note handles and asked for a consistent improvement across editing
surfaces.

## Interview Decisions

On 2026-12-11 the user accepted the proposed scope and interactions and asked for stronger visual
cues on MIDI note handles. The scope covers piano-roll notes, arrangement MIDI clips and audio
parts, and both locator bands (Loop and Punch). Existing fade and comp gesture targets retain their
priority on audio parts. Standalone take lanes, separators and mixer controls are outside this scope.

On 2026-12-12, during manual testing, the user reported that the MIDI note resize handles were still
barely perceptible next to the selection outline and requested sober, tactile side grips visible on
all selected notes as well as on hover for any note (without loud opaque high-contrast boxes).

## Requirements

- Show an open hand over a movable body, a closed hand during a move and a horizontal resize cursor
  over an eligible edge and while that edge is dragged. Highlight the hovered or active handle.
  Keep the existing cursor and gesture priority for tool modes and specialized targets.
- Render sober tactile inset end-cap grips (delicate `theme::shade(45)` end-zone tint + slim
  centered `CAP_LIGHT` tick with a subtle `theme::shade(75)` inner edge shadow at rest; soft
  `ACCENT` ~28% edge wash + crisp `2 pt` `ACCENT` centered tick on hover/active resize), inset clear
  of the selection outline so they stay legible across all track hues without harsh contrast. Show
  resting grips on all selected notes and any hovered note (`>= HANDLE_MIN_NOTE`), and show the
  actionable `ACCENT` edge grip on edge hover even when the note is unselected.
- Use one hit classification for the cursor, hover cue and drag at the press origin. Preserve a
  central move target as clip and note widths shrink and give move priority on very narrow items.
  Loop and Punch resolve overlapping edge targets to the nearest locator, with the start locator
  winning a tie.
- Preserve existing gesture semantics, including MIDI clip trim versus repeat, audio take and fade
  precedence, note selection, snapping, modifier keys, cancellation and undo.

## Acceptance

- Automated pointer tests cover each surface's body and edge classification, narrow and overlapping
  targets, clipped edges, and agreement between hover and the actual drag outcome. Check locator
  ties and the MIDI clip trim/repeat split.
- Gallery and surface renders cover the changed handle states, including low zoom and sober tactile
  grips on selected and hovered notes. Compare the implementation renders with the approved UI proposal.
- In Clef at normal and low zoom, the user can clearly see and grab note grips on all selected and
  hovered notes, predict move and resize from the cursor on all in-scope surfaces, and confirm the
  advertised operation by dragging. Verify snap, Option bypass, Escape cancellation and a single
  undo step after commit.
- Close when manual acceptance is recorded and CI passes on the task revision.
