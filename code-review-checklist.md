# Code review checklist (VTEX IO)

Input: the pull request diff, its title and description, the linked task, and the design spec when the PR states one.
The reviewer does not receive the author's reasoning.

## Scope

1. Review only lines added or changed by the PR. Inherited code is not charged, even if it breaks a rule below. If a
   new selector reuses an old declaration, report it under "New findings" as low, not as a checklist deviation.
2. A deviation recorded as accepted in the PR's technical note ("Known findings", "Open points" or an explicit
   decision) is reported as "accepted (file:line)", not as a deviation, and does not count against the verdict.
3. Merge commits from the base branch are exempt from C-16.
4. Conventions of the existing file do not override these rules: a new code comment is in English even if the file
   uses another language.

## Checklist

| Id | Rule | Example |
|---|---|---|
| C-01 | CSS values match the design spec (size, weight, color, spacing). | Title at 14px in code, 16px in the spec. |
| C-02 | New CSS uses `rem`, never `px`. | `font-size: 1rem`. |
| C-03 | New CSS is mobile-first and reuses the media query already in the file; never duplicates a breakpoint. | A rule placed inside the existing `@media (min-width: 64rem)`. |
| C-04 | Breakpoints are 20/40/64rem (VTEX Styleguide). Any other value, or a collision with an inherited breakpoint, is raised as a question, not fixed. | |
| C-05 | Code comments state only the function (value and effect), in English, at most 2 lines. No "why". | `// Title: bold 14px (16px from 64rem).` |
| C-06 | Editable text comes from a Site Editor prop, never hard-coded; the prop default holds the approved copy. | A `soldOutText` prop with the approved message. |
| C-07 | A block repeated across `condition-layout` branches has a distinct id in each branch. | |
| C-08 | No `manifest.json` with a `-hkignore` version or a pre-release pin is committed. | |
| C-09 | CHANGELOG has one entry per task per section under `[Unreleased]`; an existing line is updated, not duplicated. | |
| C-10 | Technical note, test notebook and CHANGELOG cover the last commit. | |
| C-11 | A new or removed dependency has typings and an updated lockfile, and went through a pre-release publish in the VTEX builder before the PR (local Jest and tsc are not enough; `resolutions` does not give types to the builder). | Removing `@types/react-dom` broke the builder with TS7016. |
| C-12 | Interactive components: focus moves in on open, Esc closes, Tab is trapped, focus returns on close. | A pop-up with no initial focus. |
| C-13 | z-index and overlap with third-party widgets (cookie bar, chat) are considered. | Cookie bar above the overlay. |
| C-14 | A selector on a native VTEX class name is documented as a dependency in the technical note. | `skuSelectorItem`. |
| C-15 | New behaviour has unit tests: render, interaction, empty, error and edge cases. | |
| C-16 | Commits are one-line Conventional Commits in English, no body, no trailers, no task number in the subject. | |
| C-17 | Localization: every visible text (defaults, placeholders, masks, currency, dates) matches the store's language and market. A component copied from another store has its defaults reviewed and its visible texts exposed in the schema. | `R$` and a Brazilian phone mask on a Chilean store. |

## Report format

1. Every item, one line each: "ok", "deviation", "accepted" or "n/a (reason)". Every "ok" or "deviation" cites
   evidence: `file:line` from the diff or the exact value found.
2. **New findings** outside the checklist: severity (high/medium/low), symptom, `file:line`.
3. **Not verified**: what could not be checked and why.
4. **Verdict**: by `verdict-rule.md` in this repository.
