# QA review checklist (behavior and state)

Apply `workspace-check.md` first (inputs, build check, calibration, safety, report). This lane checks **behavior and
state only**; layout against the design belongs to `ui-review-checklist.md`.

Run **every CT** in the test notebook, desktop and iPhone UA, and record status and evidence. Then:

| Id | Rule |
|---|---|
| Q-01 | **Repeated and alternating interactions** do not duplicate, vanish or leave orphans (A → B → A; clicking the selected option again). |
| Q-02 | **Resize with the component open:** its position follows. |
| Q-03 | **Console:** no new error compared with production (watch React, portal and `removeChild`). |
| Q-04 | **Keyboard:** Tab and Shift+Tab, Esc, visible focus, focus on open, focus back on close. |
| Q-05 | **Scope:** other areas of the page (shelves, links) do not trigger the behavior. |
| Q-06 | **Platform preferences that change state** (pre-selected SKU, deselect on click). |
| Q-07 | **Test data:** when a CT needs a product in a given state (out of stock, low stock, a collection), find one through the workspace catalog API from the page context (`/api/catalog_system/pub/products/search?ft=…` or `/<slug>/p`). Return only the fields you need. |
| Q-08 | **Tagging:** when the notebook or the note lists analytics events, perform the action and check the `dataLayer` push (event name and key fields), desktop and mobile. |
| Q-09 | **Localization:** every rendered text matches the store's market: currency, language, phone and document masks, placeholders, dates, and the current campaign. Each mismatch is a FAIL. |
| Q-10 | **Blocked:** say it explicitly (BLOCKED), with what is missing (no SKU in that state, needs login, checkout). |

Report order: CT-01… in notebook order, then Q-01 to Q-10.
