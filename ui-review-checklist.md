# UI review checklist (layout against the design)

Apply `workspace-check.md` first (inputs, build check, calibration, safety, report). This lane checks **layout only**;
behavior belongs to `qa-review-checklist.md`.

Measure with `getBoundingClientRect` and `getComputedStyle`, after `document.fonts.ready`, at **1440 and 375** against
the design snapshot, and at **1280, 1024 and 768** for horizontal scroll, overlap and clipping. Check the design base
first (`workspace-check.md`, 1a). No snapshot: use the spec table of the technical note and mark every design item
NOT VERIFIED.

| Id | Rule |
|---|---|
| U-01 | **Text layer:** for every text in the snapshot CSS, family, weight, size, line height, color, letter spacing and the line break match. |
| U-02 | **Boxes:** widths, heights, paddings, margins, radii and borders match, adjusted to the frame width in `frames.md`. |
| U-03 | **Distances to neighbors in every state** (default, warning, confirmation, open, closed), not just the default frame. |
| U-04 | **Side by side:** a screenshot of the workspace at the frame width, looked at next to the PNG at 100%. Computed styles alone never close an item. |
| U-05 | **Images and icons:** final art, unaltered, right size (2x), right position in the box. |
| U-06 | **Intermediate widths:** no horizontal scroll, overlap or clipping at 1280, 1024 and 768. |
| U-07 | **Third-party overlays** (cookie bar, chat, reviews widgets): they do not cover the new content. |
| U-08 | **DOM and geometry signature vs production:** walk the changed container on the workspace and on production at the same viewport (depth, tag, classes without hashes, relative position, size, computed styles). Report nodes present on one side only and deltas outside the PR scope as regression candidates, saying whether they also exist in production. Exclude third-party and dynamic nodes (sliders, reviews widgets, banners). |

Report order: U-01 to U-08, then regression candidates. Desktop and mobile rows carry the upstream ids `AV-Dnn` and
`AV-Mnn`.
