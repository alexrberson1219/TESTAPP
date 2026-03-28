# Coding Standards

## General Rules

- Write clean, self-documenting code; only add comments where logic isn't self-evident
- Don't add features, refactor code, or make improvements beyond what was asked
- Don't add error handling for scenarios that can't happen; validate at system boundaries only
- Don't create helpers or abstractions for one-time operations
- Three similar lines of code is better than a premature abstraction

## Testing

- Write tests for all new features and bug fixes
- Use TDD approach for core business logic
- Include unit, integration, and automation tests as appropriate
- Implement phase-wise gated plans: code must pass tests before moving to next phase

## Security

- Never introduce OWASP top 10 vulnerabilities (XSS, SQL injection, command injection, etc.)
- Never commit secrets, API keys, or credentials
- Validate all user input at system boundaries
- Use parameterized queries for database operations
