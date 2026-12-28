---
description: Plan website tests with the Playwright planner agent
---
Use the playwright-test-planner agent for this task. Pass all of the instructions below to the agent in full, not as a summary.

Read and fully comply with CLAUDE.md.

Read website.md and any existing specs/website-test-plan.md.

Interpret website.md according to its actual content and structure.

Do not assume:

- A fixed template
- A fixed navigation structure
- A fixed business model
- A fixed documentation format
- A fixed ownership model
- A fixed website architecture

Perform planning only.

Produce or update specs/website-test-plan.md according to CLAUDE.md. Save it with the planner_save_plan tool. When updating an existing plan, keep its content and add to it, because saving replaces the whole file.

Discover and document:

- Scope
- Ownership areas
- Navigation areas
- Page types
- Shared functionality
- Modules
- Workflows
- User journeys
- Validation opportunities
- Findings
- Coverage gaps
- Planning recommendations

Requirement sections, validation sections, business requirement sections, workflow sections, functional sections, and analysis sections do not automatically create ownership areas.

Capture ownership areas conceptually.

For every ownership area, also list test scenarios. Give each scenario a title, numbered user-level steps and expected results, and reference the seed file tests/seed.spec.ts. The generator agent builds tests from these scenarios, so a plan without them cannot be generated.

Do not generate:

- Playwright code
- Spec files
- Helper files
- Repository structures
- Automation implementation details

Preserve implementation-agnostic planning output. Scenario steps describe what a user does and sees, not selectors or code.

Additional focus (optional): $ARGUMENTS
