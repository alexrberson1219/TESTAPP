# Workflow Patterns

## Context Engineering

- Keep context focused; offload tangential research to subagents
- Use `/compact` proactively before hitting 50% context usage
- Start fresh sessions for unrelated tasks rather than overloading one session
- Label sessions descriptively when running multiple Claudes in parallel

## Planning

- Use plan mode for any change touching 3+ files
- Break large features into incremental, shippable units
- Write specs reducing ambiguity before delegating to agents
- Prototype extensively rather than over-documenting upfront

## Review

- Deploy a second Claude for staff-engineer-level plan review
- Use cross-model approaches for QA and implementation review
- Use `/code-review` for multi-agent PR analysis
- Run test-time compute with separate contexts to detect bugs

## Debugging Workflow

1. Read the error message carefully
2. Search for similar patterns in the codebase (glob + grep)
3. Share screenshots for UI issues
4. Use browser MCP tools for console/network debugging
5. Run terminals as background tasks for log visibility
