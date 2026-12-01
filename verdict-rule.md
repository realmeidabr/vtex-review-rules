# Verdict rule (deterministic)

A blocking finding below is a **Blocker** on the official QD scale (`code-review-checklist.md`, Severity).

**REQUEST CHANGES** when there is at least one Blocker, or at least one **Major without a plan** recorded in the PR's
technical note (fix not done and no plan written there). A Major with a recorded plan, or accepted under the scope
rules, does not block. This applies to every author.

Blocking findings (Blocker):

1. **Critical vulnerability:**
   - a secret, token, password or key committed;
   - user input reaching a query, filter or command unescaped (Master Data `where`, GraphQL, SQL, shell);
   - user input rendered as HTML (`dangerouslySetInnerHTML` or similar) without sanitizing;
   - a public route or resolver that skips the auth or permission check its siblings have;
   - a new dependency with a known critical CVE.
2. **Potential layout break:**
   - a change in block hierarchy (`store/**/*.json[c]`) that drops content already saved in Site Editor;
   - a removed or renamed `blockClass`/CSS handle that other files still use;
   - a CSS selector broad enough to hit other components (bare tag, global class, `:global`, `!important`
     on shared handles);
   - a fixed width/height or negative margin likely to cause horizontal scroll or overlap at 375, 768,
     1024, 1280 or 1440px;
   - a missing compiled CSS file when the repo commits compiled CSS next to the source;
   - a build breaker: syntax error, missing import, `manifest.json` with a `-hkignore` version or a
     pre-release pin.

**APPROVE** in every other case. Every non-blocking finding (style, naming, `px` instead of `rem`,
comment format, commit message, CHANGELOG, missing tests on a theme-only change, suggestions) becomes a comment on an
approved review. Missing tests on React or Node code is a Major (C-15): it blocks without a plan in the technical note.
A Major with a plan is listed on the approved review with the plan's `file:line`; Minors and Suggestions are the
developer's choice.

A defect confirmed by running the workspace (UI or QA lane) is not just a review finding: it is opened as a bug or
storyfix with the defect severity of `quality-defect-severity` (Critical, High, Medium, Low; ADC/3004104779).

