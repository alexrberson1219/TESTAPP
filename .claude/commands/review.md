# Code Review Command

Perform a thorough code review of the current changes.

## Instructions

1. Run `git diff` to see all current changes
2. Check for:
   - Security vulnerabilities (OWASP top 10)
   - Bug risks and edge cases
   - Code quality and consistency with existing patterns
   - Test coverage for new/modified code
   - Performance implications
3. Provide actionable feedback organized by severity

## Output Format

```
## Critical (must fix)
- [issue]

## Important (should fix)
- [issue]

## Suggestions (nice to have)
- [suggestion]

## Summary
[overall assessment]
```
