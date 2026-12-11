# BookCatalog – Agent Instructions

## 1. Project Context

BookCatalog is a modular monolithic REST API built using .NET 10.

Before planning or implementing work, read:

- `docs/Requirements.md`
- `docs/Architecture.md`

These documents define the business requirements and architectural constraints.

Beads is the primary source of truth for implementation tasks, dependencies, progress and task-specific implementation notes.

Source code remains the source of truth for the actual implementation.

## 2. General Principles

All agents must:

- Follow the defined Modular Monolith architecture.
- Follow SOLID, KISS, DRY and YAGNI principles.
- Respect module boundaries.
- Keep implementations simple and maintainable.
- Avoid speculative abstractions.
- Work only within the assigned task scope.
- Use Beads to manage implementation work.
- Preserve existing developer changes.

Agents must not independently modify business requirements or architectural decisions.

## 3. Beads Integration

Use the Beads CLI to manage implementation state.

Common commands:

- `bd status` — inspect project progress.
- `bd ready` — discover available work.
- `bd list` — inspect existing issues.
- `bd show ID` — inspect an issue.
- `bd blocked` — inspect blocked work.
- `bd update ID --claim` — claim an issue.
- `bd close ID` — close completed work.

Use the installed CLI help to verify command syntax when necessary.

Do not directly modify the Beads database or generated JSONL exports.

Do not maintain a separate implementation backlog in Markdown files.

## 4. Planning Mode

When explicitly instructed to plan the project:

1. Analyze the business requirements.
2. Analyze the software architecture.
3. Inspect the existing source code.
4. Inspect existing Beads issues.
5. Identify missing implementation work.
6. Create epics for major capabilities.
7. Decompose epics into small implementation tasks.
8. Define acceptance criteria.
9. Assign priorities and labels.
10. Define parent-child relationships.
11. Define blocking dependencies.
12. Verify the resulting dependency graph.

Do not create duplicate issues.

Do not implement application code during planning mode.

Present the resulting plan to the developer and wait for approval.

## 5. Issue Structure

Every implementation issue should contain:

- Clear title.
- Description and objective.
- Relevant business requirement identifiers.
- Affected module.
- Implementation scope.
- Acceptance criteria.
- Priority.
- Relevant dependencies.
- Architectural constraints where applicable.

Issues should represent focused, independently verifiable units of work.

Avoid issues that require implementing multiple unrelated capabilities.

## 6. Issue Types

Use appropriate Beads issue types:

- Epic — major capability or group of related work.
- Feature — new business functionality.
- Task — focused implementation work.
- Bug — incorrect existing behavior.
- Chore — technical maintenance.

Use parent-child relationships to organize work.

Use blocking dependencies to represent actual implementation prerequisites.

Do not use blocking dependencies merely to express a preferred implementation order.

## 7. Priority Management

Use the following priority convention:

- P0 — critical blocking issue.
- P1 — essential implementation work.
- P2 — standard implementation work.
- P3 — optional improvement.
- P4 — future backlog.

Do not assign high priority to every issue.

Do not change existing priorities without a documented reason.

## 8. Task Execution Workflow

When instructed to continue implementation:

1. Inspect the current Beads state.
2. Identify ready implementation issues.
3. Select the highest-priority suitable issue.
4. Read its full description and acceptance criteria.
5. Inspect its dependencies.
6. Claim the issue.
7. Verify that the claim succeeded.
8. Inspect the relevant source code.
9. Implement only the selected issue.
10. Build the application.
11. Manually verify applicable acceptance criteria.
12. Record implementation and verification results.
13. Close the issue only if its acceptance criteria are satisfied.
14. Report the result and stop.

Do not automatically start another implementation issue.

Do not select an epic as an implementation task.

Do not work on blocked issues.

Do not begin implementation before successfully claiming an issue.

## 9. Dependency Management

Before implementing an issue:

- Verify that its blocking dependencies are resolved.
- Inspect the implementation of relevant completed dependencies.
- Confirm that required module contracts are available.

If a missing prerequisite is discovered:

- Create or identify an appropriate Beads issue.
- Establish the necessary blocking dependency.
- Record why the current issue cannot continue.
- Stop and report the blocker.

Do not bypass dependencies by implementing unrelated work.

## 10. Discovered Work

If a bug, missing requirement or architectural problem is discovered during implementation:

1. Inspect existing issues to avoid duplicates.
2. Create a new issue when necessary.
3. Describe the discovered problem.
4. Record the issue during which it was discovered.
5. Add the appropriate relationship or blocking dependency.
6. Assign a reasonable priority.

Do not silently expand the current task scope.

If the discovered problem prevents completion of the current issue, record it as a blocker.

Otherwise, continue the original task.

## 11. Persistent Implementation Memory

Store relevant task-specific knowledge in Beads.

Examples:

- Implementation decisions.
- Important technical findings.
- Failed implementation approaches.
- Discovered limitations.
- Relevant source file locations.
- Verification results.
- Remaining work.
- Reasons for blockers.

Before ending a session, ensure that another agent can understand the current state without access to the previous conversation.

Keep notes concise and relevant.

Do not store secrets, credentials or sensitive

## 12. Human Decision Resolution Mode

When explicitly instructed to resolve human decisions, act as an architectural consultant rather than an implementation agent.

- Discover pending decisions using `bd human list`.
- Prioritize decisions according to their impact on the dependency graph.
- Process one decision at a time.
- Analyze project requirements, architecture and implementation.
- Present alternatives, trade-offs, risks and recommendations.
- Provide practical examples when useful.
- Discuss the decision interactively with the developer.
- Require explicit developer approval of the final decision wording.
- Record approved decisions using `bd human respond`.
- Update affected issues, acceptance criteria and dependencies.
- Update architecture documentation only with explicit developer approval.
- Store durable technical knowledge where appropriate.
- Verify the dependency graph after each decision.

Explicit developer approval authorizes recording and closing only the approved decision.

Never resolve decisions autonomously or interpret discussion as approval.

Do not implement application code during this mode.
Do not commit or push.

If no pending human decisions remain, report the final state and stop.