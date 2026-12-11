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

<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:46cd31e7 -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/core-concepts/sync-concepts.md for details and anti-patterns.

## Agent Context Profiles

The managed Beads block is task-tracking guidance, not permission to override repository, user, or orchestrator instructions.

- **Conservative (default)**: Use `bd` for task tracking. Do not run git commits, git pushes, or Dolt remote sync unless explicitly asked. At handoff, report changed files, validation, and suggested next commands.
- **Minimal**: Keep tool instruction files as pointers to `bd prime`; use the same conservative git policy unless active instructions say otherwise.
- **Team-maintainer**: Only when the repository explicitly opts in, agents may close beads, run quality gates, commit, and push as part of session close. A current "do not commit" or "do not push" instruction still wins.

## Session Completion

This protocol applies when ending a Beads implementation workflow. It is subordinate to explicit user, repository, and orchestrator instructions.

1. **File issues for remaining work** - Create beads for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **Handle git/sync by active profile**:
   ```bash
   # Conservative/minimal/default: report status and proposed commands; wait for approval.
   git status

   # Team-maintainer opt-in only, unless current instructions forbid it:
   git pull --rebase
   bd dolt push
   git push
   git status
   ```
5. **Hand off** - Summarize changes, validation, issue status, and any blocked sync/commit/push step

**Critical rules:**
- Explicit user or orchestrator instructions override this Beads block.
- Do not commit or push without clear authority from the active profile or the current user request.
- If a required sync or push is blocked, stop and report the exact command and error.
<!-- END BEADS INTEGRATION -->

<!-- BEGIN BEADS CODEX SETUP: generated by bd setup codex -->
## Beads Issue Tracker

Use Beads (`bd`) for durable task tracking in repositories that include it. Use the `beads` skill at `.agents/skills/beads/SKILL.md` (project install) or `~/.agents/skills/beads/SKILL.md` (global install) for Beads workflow guidance, then use the `bd` CLI for issue operations.

### Quick Reference

```bash
bd ready                # Find available work
bd show <id>            # View issue details
bd update <id> --claim  # Claim work
bd close <id>           # Complete work
bd prime                # Refresh Beads context
```

### Rules

- Use `bd` for all task tracking; do not create markdown TODO lists.
- Run `bd prime` when Beads context is missing or stale. Codex 0.129.0+ can load Beads context automatically through native hooks; use `/hooks` to inspect or toggle them.
- Keep persistent project memory in Beads via `bd remember`; do not create ad hoc memory files.

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/core-concepts/sync-concepts.md for details and anti-patterns.
<!-- END BEADS CODEX SETUP -->
