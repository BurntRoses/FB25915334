# FB25915334 — macOS Pinyin candidate window morphs into clipped capsule/oval

**Feedback report:** FB25915334 (filed via Feedback Assistant on 2026-12-09)
**Open Radar:** https://openradar.appspot.com/FB25915334
**Status:** Filed; not fixed in macOS 27.2.1 (26B131)

The expanded candidate grid of the built-in Simplified Chinese Pinyin input method loses its rectangular shape when the Up and Down arrow keys are pressed at the same time. The window morphs into a capsule/oval (corner radius ≈ half of its height), clipping the candidates at all four corners. It flickers between rectangle and oval, and can collapse into a thin horizontal strip while the selection still moves.

## Evidence

- A screen recording of the reproduction (`VID_20261209_112839.mp4`, captured on macOS 27.2.1, 2026-12-09) is attached to Feedback report FB25915334. The steps below reproduce the issue every time.

## Steps to reproduce

1. Switch the input source to Simplified Chinese – Pinyin (horizontal candidate window).
2. In a text field, type the single letter: `w`
3. Expand the candidate window into the grid view (Down Arrow / expand chevron at the right end). The grid shows the tabs 词组 / 部首 / 笔画 / 表情 / 拆字.
4. Press the Up Arrow and Down Arrow keys at the same time (press both together, briefly hold / repeat).
5. Observe the candidate window shape.

## Actual

- The expanded rectangular grid morphs into a capsule/oval; corner candidates are clipped.
- The window flickers between rectangle and oval, and sometimes collapses to a thin strip.
- Selection movement continues, but the window shape does not return to the normal rounded rectangle.

## Expected

Pressing opposing arrow keys should be ignored or cancel out, or move the selection deterministically. The expanded candidate grid should keep its normal rounded-rectangle shape with no clipping and no collapse.

## Environment

- MacBook Air (Apple silicon, arm64), built-in Retina display 1710×1107 @2x
- macOS 27.2.1 (26B131) — current public release at time of filing
- Input source: Simplified Chinese – Pinyin, horizontal candidate window
- Reproduced on 27.2.1: 2026-12-06, every time
- First reproduced on macOS 26.6.2 (25G83) on 2026-12-04; re-confirmed on 27.2.1 on 2026-12-06

## Timeline

- 2026-12-04 — First reproduced on macOS 26.6.2 (25G83)
- 2026-12-06 — Re-confirmed on macOS 27.2.1 (26B131) after updating
- 2026-12-09 — New recording captured on 27.2.1; Feedback report FB25915334 filed

## Workaround

Press Esc to dismiss the candidate window and retype; avoid pressing Up+Down together; use `[` `]` or `=` `-` to move between rows.

## If you hit the same issue

Please file your own Feedback report and reference **FB25915334** so Apple can link the duplicates.
