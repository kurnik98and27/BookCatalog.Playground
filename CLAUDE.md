# BookCatalog – Claude Code Instructions

@AGENTS.md

## Claude Code Integration

Use Beads for all implementation task management.

Use the Beads session context provided by the configured hooks. If the context is unavailable, run `bd prime`.

When instructed to continue working on the project, follow the Task Execution Workflow defined in AGENTS.md.

When instructed to plan the project, follow Planning Mode defined in AGENTS.md.

Do not implement application code during planning mode.

Do not execute multiple implementation tasks within one session unless explicitly instructed by the developer.