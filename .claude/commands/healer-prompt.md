---
description: Heal failing Playwright tests (Claude does this itself, no test.fixme)
---
Heal the failing Playwright tests yourself in this conversation. Do not hand this task to the playwright-test-healer agent: its built-in rules mark tests test.fixme() and it cannot run terminal commands, which conflicts with the rules below.

Use the playwright-test MCP tools (test_run, test_debug, browser_snapshot, browser_generate_locator, browser_take_screenshot, browser_network_requests) together with the terminal. Use the terminal for anything the MCP tools cannot do, such as:
- npx playwright test <spec> --trace on
- npx playwright test -c playwright.lighthouse.config.ts
- npx playwright show-report

Spec or folder to heal (optional, otherwise the whole suite): $ARGUMENTS


Discovery:

- Run the test suite or the spec I name to reproduce failures.
- For each failure, review available evidence:
  - test-results/*/
  - error-context.md
  - screenshots, traces, and videos
  - report attachments
  - network evidence, when relevant
  - Lighthouse reports, when applicable
- Identify the root cause from the evidence and confirm it against the live page.
- Do not guess selectors, workflows, assertions, business behavior, page states, or expected outcomes.
- If the root cause or expected behavior cannot be confirmed, report it as unresolved rather than guessing.

Observe Before Healing:

For any failing interaction:

- First observe the live workflow and capture the relevant state before,
  during, and after the action. Use screenshots, traces, DOM state, and
  network evidence where relevant.
- Discover what changes, what remains unchanged, and whether automatic
  updates, loading, transitions, or overlays affect the result.
- Compare the observed behavior with the documented requirement and the
  test's actual assertion. Do not treat current behavior alone as the
  expected behavior.
- For each action, capture a fresh before-state and compare it with its own
  after-state. Verify the intended result, not merely any change.
- Choose a fix based on confirmed evidence. Where appropriate, investigate
  alternative approaches such as correcting the locator, waiting for a real
  readiness condition, or correcting state capture or extraction.
- After each justified fix, rerun the affected test. If it still fails,
  review the new evidence before trying another approach.
- Do not hard-code observed content or weaken assertions to make a test pass.
- If the cause or expected behavior cannot be confirmed, leave the test
  unchanged and report the limitation.
- Observation and monitoring are for diagnosis only. Do not modify the
  website or its behavior while observing.
- Apply changes only for confirmed Automation or Configuration Defects.
  For Website or Environment Defects, leave the test unchanged and report
  the finding.

Failure Classification:

Before applying a fix, classify each failure as:

1. Automation Defect
   - Locator, synchronization, assertion, helper, navigation, screenshot capture, or test implementation defect.

2. Configuration Defect
   - Playwright, Lighthouse, dependency, browser launch, or audit setup issue.

3. Environment Defect
   - Network instability, infrastructure, authentication, or resource constraint.

4. Website Defect
   - Broken functionality, business-rule violation, missing content, accessibility or SEO finding, performance finding, or genuine Lighthouse threshold failure.

5. Unresolved
   - Insufficient evidence to confirm the cause or expected behavior.

Fix only confirmed Automation and Configuration Defects. Do not hide Website Defects.

Test Preservation:

- Never delete, disable, skip, fixme, or otherwise remove a test case to make the suite pass.
- Do not remove assertions, reduce validation depth, lower coverage, or bypass workflows.
- Preserve tests and assertions unless evidence confirms a targeted correction is needed for an Automation or Configuration Defect.
- If the failure is a confirmed Website Defect, leave the test unchanged and report it under Remaining Website Defects. If it is an Environment Defect, report it as an environment issue. If the cause cannot be confirmed, leave
  the test unchanged and report it as unresolved.
- Do not make speculative changes. If a test cannot be safely healed, leave it as-is and explain what evidence or decision is needed.

Healing Rules:

1. Fix the root cause, not the symptom.

2. Put reusable fixes in shared helpers or fixtures under tests/support.
   Reuse existing helpers whenever practical. Do not introduce duplicates.

3. If a blocking popup or overlay intercepts an action or screenshot:
   - Inspect the actual markup and identify the real close control.
   - Register page.addLocatorHandler where appropriate.
   - Verify dismissal using the same locator and resume the workflow.

   Popup handling is dismiss-and-continue only. Do not add popup validation,
   persistence checks, cookie persistence checks, or storage validations
   unless explicitly in scope.

4. Wait for real conditions. Prefer locator assertions, waitForResponse(),
   expect.poll(), waitForURL(), and waitForLoadState() where appropriate.
   Avoid waitForTimeout(), arbitrary sleeps, force clicks, and forced assertions.

5. Do not weaken assertions.

6. Follow CLAUDE.md, specs/website-test-plan.md, the defined scope,
   existing ownership rules, helper strategy, evidence strategy, and repository
   architecture. Do not expand scope.

Live Discovery and No Hard-Coding:

- Discover the current page structure, controls, content, and behavior from
  the live website and test evidence before changing a test.
- Do not hard-code article titles, slide indexes, item counts, URLs, or timing
  values merely to make a failing test pass.
- Prefer stable, meaningful locators and compare observed states before and
  after an action.
- Use fixed values when they are explicit requirements or are intended to be
  validated as part of the test; do not infer expected behavior solely from
  what the website currently does.
- If the expected behavior cannot be confirmed, leave the test unchanged and
  report the uncertainty.

Dynamic and Animated UI Healing:

Inspect the live component and failure evidence before choosing an approach.
This applies to sliders, carousels, tabs, menus, accordions, pagination,
and other dynamic components where relevant.

Discover:

- The controls and their intended behavior.
- How the current or visible state is represented.
- Whether content changes automatically.
- Whether state updates before a transition finishes.
- Transition completion or readiness indicators.
- Ordering, direction, boundary, and wraparound behavior.

Try applicable approaches in this order. After each confirmed automation
fix, rerun the affected test in a fresh browser context. If it still fails,
use the new evidence to decide whether another approach is justified.

1. State synchronization
   - Wait for an observable component-ready or transition-complete condition.
   - Capture the current state immediately before each action, then compare
     it with the state after the action.
   - For consecutive actions, capture a fresh before-state for each one.

2. Control automatic behavior through normal interaction
   - If the component supports it, use a normal user action, such as hovering
     or a pause control, to pause automatic updates.
   - Verify that it actually pauses and remains paused during the check.
   - Confirm that the interaction does not prevent the tested control working.

3. Observe and distinguish changes
   - If automatic behavior cannot be paused, investigate whether the
     component exposes observable events or state changes that can distinguish
     the requested action from an automatic update.
   - Use this only when evidence confirms it identifies the action reliably.
   - Do not assume a change was caused by the click merely because it followed it.

4. Reassess
   - If the action cannot be verified reliably, or the cause remains unclear,
     leave the test unchanged and report the evidence and limitation.
   - If the intended behavior is confirmed broken under normal use, preserve
     the failing test and report a Website Defect.

For all approaches:

- Scope controls to the correct component when supported by the markup.
- Verify the intended visible result and direction where required.
- Do not hard-code dynamic content, slide indexes, or timing values merely
  to pass a test.
- Do not use arbitrary sleeps, force clicks, internal application changes,
  weakened assertions, or repeated clicks to hide failures.
- Preserve relevant failure evidence without masking the original error.

Multi-Item Slider Investigation:

- Discover whether the slider displays multiple items at once and how it
  marks the current item and the complete active/visible set.
- Confirm that those markers correspond to the content users see.
- Immediately before each arrow click, capture the current visible set.
  Capture it again after the update and transition complete.
- Compare each action with its own before-state and verify the intended
  direction using the discovered order and boundary behavior.
- Allow for overlapping sets; do not assume every item must change or that
  each click moves by one item.
- If the test checks only the current item but claims to validate the whole
  visible set, investigate a targeted assertion correction without reducing
  coverage.
- Apply the existing carousel rules for transitions and automatic updates.
- Do not hard-code item indexes, counts, or content merely to pass.
- If the behavior or cause cannot be confirmed, leave the test unchanged
  and report it as unresolved.

Network Evidence Rules:

- Capture network activity only when relevant to the tested workflow or
  needed to investigate the failure.
- Confirm whether an interaction makes relevant network requests before
  deciding network evidence is unnecessary; do not assume.
- For client-side interactions with no relevant network requests, use UI
  evidence instead, such as screenshots, traces, and observed state before
  and after the action.
- Preserve useful network capture for workflows that depend on it.
- Ensure failure evidence is captured when an assertion fails, without
  masking the original failure.

Lighthouse Healing Rules:

Before treating a failed audit as a Website Defect, investigate whether the
result may have been affected by configuration, timing, browser or device
profile, page readiness, dynamic or lazy-loaded content, images, fonts,
overlays, consent banners, connection issues, Chromium launch, or
environment resource constraints.

Check, as applicable:

1. Page rendering and dynamic content are complete.
2. Relevant lazy-loaded content and critical images have loaded.
3. Blocking overlays have been dismissed and intended content is visible.
4. The intended device profile, Lighthouse configuration, and Chromium audit
   configuration are used.
5. Thresholds are compared correctly.
6. Re-run the audit.

If a confirmed automation or configuration fix improves scores, preserve it
and re-run the audit to check stability.

If scores remain below threshold after reasonable healing attempts:

- Classify as a Website Defect only when evidence supports that conclusion;
  otherwise report the cause as unresolved.
- Preserve the failing audit, record failing categories and scores, and attach
  Lighthouse evidence.
- Do not modify thresholds.

Never automatically lower thresholds, remove Lighthouse assertions, disable
audit categories, skip tests, or convert failures into warnings. Threshold
changes require explicit user direction.

SEO Healing Rules:

When an SEO test fails, inspect the test, its evidence, and the live page
before changing anything. Treat SEO findings as potential Website Defects,
not automatic test or configuration failures.

Investigate, as applicable:

- Whether the expected page and final URL loaded successfully.
- Whether the test reads metadata from the intended source: initial HTML,
  rendered DOM, or both.
- Whether metadata is present in the initial response but changes or is
  removed after client-side rendering.
- Whether the test inspected the correct document, especially after
  redirects, navigation, or frame changes.
- Whether the page was ready before metadata and heading checks ran.
- Whether selectors and extraction logic match the actual markup and the
  SEO requirement being tested.
- Whether the test plan explicitly requires the failing metadata or
  structure.

For findings such as title, meta description, canonical URL, heading
hierarchy, Open Graph, Twitter metadata, and image alt text:

- Confirm the finding against the live rendered page and, when relevant,
  the initial HTML response.
- Do not invent expected copy, canonical URLs, heading levels, or social
  metadata values. Derive expectations only from explicit requirements in
  the test plan or repository guidance.
- If the live page confirms a missing or invalid SEO requirement, classify
  it as a Website Defect. Preserve the failing test and report the evidence;
  do not change website content or code unless explicitly in scope.
- If evidence confirms an Automation or Configuration Defect, make only a
  targeted correction to the test or its setup. Do not remove checks,
  weaken assertions, or convert SEO failures to warnings.
- If the cause or expected requirement cannot be confirmed, leave the test
  unchanged and report it as unresolved.

After a confirmed automation/configuration fix, rerun the affected test in
a fresh browser context and verify the check against the intended page and
metadata source.

Verification:

- Re-run each healed test in fresh browser contexts to check stability.
- Verify the original failure is resolved and screenshots show the intended
  state without blocking overlays.
- Verify helper changes do not introduce regressions; re-run affected specs
  that consume modified helpers.
- For Lighthouse fixes, re-run the audit, compare scores before and after,
  and check that any improvement is reproducible.
- Report any checks that could not be completed.

Finish with, for each failure:

- Failure Classification
- Root Cause
- Evidence Used
- Files Changed
- Fix Applied
- Validation Performed
- Before vs After Result

Also list:

- Remaining Website Defects
- Remaining Lighthouse Findings
- Configuration Issues
- Unresolved Blockers
- Remaining Risks