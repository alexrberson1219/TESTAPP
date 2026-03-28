# Debug Command

Systematically debug an issue using the following approach.

## Instructions

1. **Reproduce**: Understand the exact steps to reproduce the issue
2. **Locate**: Use agentic search (glob + grep) to find relevant code
3. **Diagnose**: Read the error, check assumptions, identify root cause
4. **Fix**: Apply the minimal correct fix
5. **Verify**: Run tests to confirm the fix and check for regressions

## Guidelines

- Don't retry identical actions blindly; diagnose why something failed first
- Prefer direct code search over RAG or vector databases
- Share screenshots for UI issues
- Check browser console/network logs for frontend issues
- Run terminals as background tasks for better log access
