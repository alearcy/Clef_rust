---
name: Note
kind: component
reference: composer::style::paintNote, NoteState
status: shared
impl: app
tokens: [capLight, oxblood, danger, text]
used-in: [piano-roll, arrangement]
snapshot: snapshots/kit-gallery.png
---

> **Legacy reference (C++).** The symbols and code here describe the original Composer
> implementation; they are not in this repository and are not an API. Clef builds this in
> Rust + egui. See [README](../README.md) and the [UI contract](../contract.md).

# Note

Clef's T10 roll uses `ui::primitives::piano_roll::paint_note` for rest, selection,
primary resize handles, and an edit preview, with `note_focus` exposing pitch,
channel and velocity to the keyboard and accessibility tree. The roll owns tick and
pitch conversion through a shared viewport. Its current gallery cases include
[selection](../snapshots/egui/t10-selection-760.png) and
[snap preview](../snapshots/egui/t10-snap-preview-1024.png).

## Purpose
A MIDI note in the roll, and inline in arrangement parts.

## Anatomy
A rounded (2-pixel) rectangle in the track colour with an optional label (`foregroundFor`). The label starts
3 pixels past the resize-handle width on every note, so the primary note's handle never overlaps it
and the label does not shift when selection changes.

## States
| State | Rendering |
| --- | --- |
| normal | Track colour |
| body hover | Open hand over the movable note, plus the sober resting end-cap grips on any hovered note (`>= HANDLE_MIN_NOTE`) |
| edge hover or resize | Horizontal resize cursor with a soft `ACCENT` (28%) edge wash and crisp `2 pt` `ACCENT` centered tick at the active edge, including on an unselected note |
| selected | Roll: track colour with a 1.5-pixel `capLight` (white) outline inside the bounds, plus sober tactile inset end-cap grips (`theme::shade(45)` edge zone + slim `CAP_LIGHT` tick with subtle `theme::shade(75)` inner shadow) on all selected notes `>= HANDLE_MIN_NOTE` (9 pt). Inline in arrangement parts: a `capLight` fill, the other notes in the part's ink at 60 %; no red fill (composer, 2026-11-13: red belongs to out-of-scale rows and danger marks) |
| primary | Selected plus the same resting end-cap grips (`>= HANDLE_MIN_NOTE`) |
| muted | 35 % fill, dimmed label |
| recordingPreview | Transient oxblood fill with a `danger` outline, replaced by committed notes |
| ghost | 30 % track-colour fill with a subtle track-colour outline (`NoteStyle::ghost`), non-interactive Draw pointer preview |

Extras: outside its track's first Range Guard, a 1.5-pixel dashed `danger` edge; erase target, a
solid `danger` edge; notes of non-active parts at 70 %; ghost parts at 22 % with no label, never
hit-tested; take notes the comp doesn't play at 35 %.

## Behaviour
Lifts with a [lift shadow](shadows.md) while dragged. Identity, selection and quantization stay in
the application.

## Clef T40

`primitives::piano_roll::paint_note(ui, grid, area, NoteStyle { colour, selected, active, primary,
preview, ghost, edge })` fills a note with its clip's track colour (35 % when outside the comp, 50 % when
selected there), outlines selected and previewed notes in `CAP_LIGHT`, paints ghost previews at 30 % fill
with a subtle track-colour outline (`ghost: true`), and paints sober tactile resize grips on selected notes
and hovered edges. Notes of inactive clips in the one-grid roll pass their colour at 45 %.

## T55 drag targets

Each visible edge has up to 5 points of hit area, capped at one-third of the visible width. Notes
narrower than 9 visible points move anywhere in the body. The cursor closes to a gripping hand
while moving. During resize the highlighted grip follows the edit preview. See
[rest](../snapshots/egui/t55-roll-selected-1024.png), [hover](../snapshots/egui/t55-roll-edge-1024.png),
[resize](../snapshots/egui/t55-roll-resize-1024.png), and [low zoom](../snapshots/egui/t55-roll-low-zoom-1024.png).
