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
   - `frames.md`: the frame width of each export (mobile 360 vs 375 changes margins) and the node links.

## 2. Workspace and routes

- Workspace: from the PR body or the technical note. Every URL is the store's public domain with
  `?workspace=<name>`; production is the same URL without the parameter.
- Routes: the ones in the trigger comment; otherwise the ones in the test notebook. Neither: stop and say so.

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
2. **One block per item**, each with status (PASS, FAIL, ACCEPTED or NOT TESTABLE), measured against expected
   values, and the desktop and mobile screenshots right below that block.
3. **Verdict:** PASS when there is no FAIL outside the accepted items; otherwise RETURN, with the FAILs one line each
   and `file:line` when the cause is visible in the diff.
4. **Not verified:** what could not be checked, and why.
