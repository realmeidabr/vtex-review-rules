# Workspace check (shared by UI review and QA review)

Both reviewers open the **running workspace** of a pull request, never the code alone. This file holds what they share.

## 1. Inputs (read from the PR branch)

1. **Technical note** (path given in the PR body, usually `docs/notas-tecnicas/<TASK>/README.md`): versions,
   decisions, "Known findings", "Open points" and the design spec table.
2. **Test notebook** (usually `docs/tests-scenarios/<TASK>.md`): test cases (CTs), each with URL(s), target selector
   or CSS handle, steps and expected result.
3. **Design snapshot** (offline; never call the Figma API or MCP), usually `docs/figma/<TASK>/`:
   - `desktop.png`, `mobile.png` (and `<state>-desktop.png`, `<state>-mobile.png` for extra states): frames
     exported at 1x, unaltered;
   - `desktop.css`, `mobile.css`: Figma › Copy as code › CSS (all layers) of the same frames;
   - `frames.md`: per frame, the design base (section 1a).

## 1a. Design base (the snapshot is the design the code was built on)

The snapshot is frozen when development starts. `frames.md` records, per frame:

| Field | What |
|---|---|
| `file_key`, `node_id` | the Figma file and the exported node |
| `frame_width` | the frame width (mobile 360 vs 375 changes margins) |
| `scale` | always `1` |
| `exported_at` | when the snapshot was exported |
| `files` | `sha256` of every PNG and CSS in the folder: this is the fingerprint of the design base |
| `checked_at`, `checked_files` | the author's last re-export of the same frames (Copy as code › CSS all layers, and PNG at 1x), with the `sha256` of each, right before asking for UI review |

No Figma API or MCP is used: the fingerprint is the snapshot itself. Export the PNG first, then copy the CSS (the PNG export adds an
export setting that turns `url(X)` into `url(X.png)`). Hash CSS files after normalizing: LF line endings, no trailing
spaces, and no file extension inside `url(...)`. A PNG exported at 1x is byte-identical between exports (measured
30/11).

The reviewer never calls Figma. It checks, offline, before any UI item:

1. Each file's `sha256` matches `files`. Otherwise: "Snapshot altered", every design item BLOCKED.
2. `checked_at` is later than the PR's last commit outside `docs/`, and every hash in `checked_files` (CSS and PNG)
   equals the one in `files`. Otherwise: "Design base not confirmed" (stale check) or "Design changed after
   development" (a hash differs); every design item BLOCKED, never FAIL. A changed design is a scope question for the
   task owner, not a code defect.
3. Fields missing: as in 1. A snapshot without a design base is NOT VERIFIED for design.

Equivalence with the upstream skill `quality-visual-fidelity-evidence` (Figma MCP export of the node): a frame
exported at scale 1, with its width recorded and this design base confirmed, is the same reference. Compare the
**node** cropped from the frame by its position in the CSS dump, never the whole frame.

**Author side** (before `/ui-review`): re-export the same frames the same way (PNG first, then CSS) and hash them. All
hashes equal → update `checked_at` and `checked_files` and commit; any hash different → stop and raise it on the
task before reviewing.

## 2. Workspace and routes

- Workspace: from the PR body or the technical note. Every URL is the store's public domain with
  `?workspace=<name>`; production is the same URL without the parameter.
- Routes: the ones in the trigger comment; otherwise the ones in the test notebook. Neither: stop and say so.
- Scope: when the trigger comment lists CT ids (re-run after a fix, e.g. `/qa-review / CT-02 CT-05`), run only those
  CTs plus the build check and the console check, and say in the report that the run was partial.
- Cost: read what plain HTTP requests can answer (served versions, HTML, catalog and search APIs, computed values
  from the page source) without the browser. Open the browser only for what needs rendering or interaction
  (layout, clicks, keyboard, screenshots).

## 3. Build check (always first)

Request each route with a random query string, desktop UA and iPhone UA, 3–4 times each. Read the app versions the
page serves. They must match the versions in the technical note or notebook (`X.Y.Z-hkignore.N`). Mismatch: post only
"Build mismatch: served <a>, expected <b>" and stop.

## 4. Calibration

Items listed in the technical note under "Known findings", "Open points" or "out of scope", or with a recorded
decision, are reported as "accepted (file:line)". They do not count against the verdict, but stay as one line each.
Only new or regressed problems count. When something looks wrong at a single width, compare it with production and
say whether it is a regression of this PR or pre-existing.

## 5. Safety

Never log in, never type personal data, never submit forms or place orders, never go past the cart, never open the
Site Editor or the admin. Close only the cookie bar or a pop-up that blocks the view.

## 6. Report (one PR comment, in English)

1. **Header:** served versions, routes, and whether the design snapshot was present.
2. **One block per item**, each with status, measured against expected values, and the desktop and mobile
   screenshots right below that block. Statuses follow the upstream skills: PASS, FAIL, BLOCKED (could not run: no
   capture, state not reachable, design base not confirmed) and NOT VERIFIED (ran, but the condition to measure was
   not met, e.g. viewport ≠ frame); plus ACCEPTED (section 4). Each FAIL states a defect severity: Critical, High,
   Medium or Low (`quality-defect-severity`, ADC/3004104779).
3. **Verdict:** PASS when there is no FAIL outside the accepted items; otherwise RETURN, with the FAILs one line each
   and `file:line` when the cause is visible in the diff.
4. **Not verified:** what could not be checked, and why.
