---
description: Generate or update Playwright tests from specs/website-test-plan.md
---
Do this task in two phases.

Phase 1: use the playwright-test-generator agent to record a test for each scenario in specs/website-test-plan.md that has no existing coverage. Give the agent each scenario's title, steps, expected results and seed file in full.

Phase 2: do this yourself in this conversation, not through the agent, because the generator agent cannot edit existing files, helpers or folders. Review the recorded tests together with the existing tests, then reuse, extend, consolidate and reorganize them as the rules below require.

Read and fully comply with CLAUDE.md.

Read specs/website-test-plan.md and website.md.

Use specs/website-test-plan.md as the authoritative source of:

- Scope
- Discovery findings
- Coverage ownership
- Planning decisions
- Coverage decisions

Use website.md as requirements context only.

Interpret website.md according to its actual content and structure.

Do not assume:

- A fixed template
- A fixed navigation structure
- A fixed business model
- A fixed ownership model
- A fixed website architecture
- A fixed documentation format

Generate or update Playwright automation according to CLAUDE.md.

Preserve all planning and ownership decisions documented in specs/website-test-plan.md.

Regeneration Rules

specs/website-test-plan.md is the authoritative planning artifact.

Generated automation files are implementation artifacts.

If generated automation files are missing:

- Do not assume they should be restored.
- Do not assume deletion was accidental.
- Regenerate automation from specs/website-test-plan.md.
- Rebuild automation using the current planning decisions and generation rules.

When generated automation conflicts with current planning decisions:

- Prefer regenerating automation.
- Prefer consolidating coverage.
- Prefer current planning decisions over previous generated file structures.

Do not preserve previously generated spec structures solely because they existed before.

Generated automation may be:

- Replaced
- Reorganized
- Consolidated
- Regenerated

when required by the current planning artifact.

Review existing coverage before generating new coverage.

Reuse existing project structures whenever practical.

Reuse existing helpers in tests/support whenever practical.

Extend existing coverage where appropriate.

Avoid duplicate coverage.

Consolidate fragmented coverage into the appropriate ownership area whenever practical.

Generate maintainable automation that remains compatible with future website evolution.

When finished, run npx playwright test on the changed specs and list the files you created, changed, moved or deleted.

Limit to (optional): $ARGUMENTS
