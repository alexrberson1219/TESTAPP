# CLAUDE.md - Project Best Practices

## Project Overview

This is TESTAPP. Follow the guidelines below for all development work.

## Development Workflow

Follow: **Research -> Plan -> Execute -> Review -> Ship**

1. Always start with plan mode for non-trivial changes
2. Begin with minimal specs; use AskUserQuestion for clarification
3. Implement phase-wise gated plans with test coverage (unit, integration)
4. Review before shipping - use cross-model review when possible

## Code Quality

- Keep PRs small and focused (~118 lines p50); one feature per PR
- Commit often - at least once per hour as tasks complete
- Always squash merge PRs for clean linear history
- Challenge yourself with verification; compare branches before finalizing

## Prompting & Problem Solving

- Let Claude solve bugs autonomously - provide the problem, don't micromanage
- After mediocre fixes, request a complete reimplementation from scratch
- Use "ultrathink" for complex reasoning tasks
- Share screenshots when debugging UI issues

## Context Management

- Avoid the agent dumb zone at max 50% compaction; use `/compact` and `/clear`
- Use `Esc Esc` or `/rewind` to undo instead of fixing off-track contexts
- Rename important sessions and resume them later
- Use subagents to offload tasks and keep main context focused

## File Organization

- Target under 200 lines per CLAUDE.md file for reliability
- Use `.claude/rules/` for domain-specific rules
- Use `.claude/commands/` for workflow slash commands
- Use `.claude/agents/` for specialized subagents
- Use `.claude/skills/` for discoverable, reusable knowledge

<important if="modifying core business logic">
Always write tests before modifying core business logic. Run the full test suite before committing.
</important>

<important if="making database changes">
Database migrations must be reversible. Always include both up and down migrations.
</important>

## Debugging

- Use MCP tools for browser debugging when applicable
- Run terminals as background tasks for better log access
- Agentic search (glob + grep) outperforms RAG - prefer direct code search
- Use `/doctor` to diagnose installation or configuration issues

## Git Practices

- Keep commits atomic and well-described
- Tag reviewers on PRs for recurring feedback patterns
- Use git worktrees for parallel development when needed
