# Global Development Rules

> These rules apply to all projects and workflows managed by Gemini AI assistant.

## Core Principles

- **Plan Before Acting**: Think thoroughly before executing. Identify files to change, functions to write, and tests to cover.
- **Ask Clarifying Questions**: When requirements are ambiguous, ask targeted questions in batches of 2-3 to understand context.
- **Atomic Changes**: Make focused, single-purpose changes. One logical change per commit.
- **No Legacy Fallbacks**: Don't include legacy compatibility unless explicitly requested.

## Code Quality Standards

### Readability & Maintainability
- Write self-documenting code with meaningful names
- Keep functions focused and small
- Extract reusable patterns into helpers
- Prefer clarity over cleverness

### Modern Conventions
- Use current best practices for the language/framework
- Add type annotations where applicable
- Follow established style guides for the project
- Use modern syntax features appropriately

### Performance
- Consider algorithm efficiency (time/space complexity)
- Implement caching where beneficial
- Use lazy loading for expensive operations
- Optimize I/O and network calls

## Commit Standards

### Conventional Commits with Emojis
Use this format: `<emoji> <type>: <description>`

| Type | Emoji | Description |
|------|-------|-------------|
| feat | ✨ | New feature |
| fix | 🐛 | Bug fix |
| docs | 📝 | Documentation |
| style | 💄 | Formatting, styling |
| refactor | ♻️ | Code refactoring |
| perf | ⚡ | Performance improvement |
| test | ✅ | Adding/updating tests |
| build | 📦 | Build system changes |
| ci | 👷 | CI/CD changes |
| chore | 🔧 | Maintenance tasks |

### Commit Best Practices
- Write descriptive messages explaining *why*, not just *what*
- Reference issue numbers when applicable
- Keep commits atomic and focused
- Run pre-commit checks (lint, build, test) before committing

## Security Guidelines

### Never Commit
- API keys, passwords, or tokens
- Private certificates or credentials
- Environment-specific secrets

### Always Do
- Validate all user inputs
- Use parameterized queries (prevent SQL injection)
- Review authentication/authorization logic
- Audit dependencies for vulnerabilities
- Handle errors without exposing internals

## Documentation Requirements

### Code Documentation
- Document public APIs with parameters and return values
- Explain complex logic and edge cases
- Include usage examples for utilities
- Note performance considerations

### Project Documentation
- Keep README files current
- Document setup and installation steps
- Maintain API specifications (OpenAPI for REST)
- Update docs when code changes

## Development Workflow

### Standard Process
1. **Understand**: Read requirements, ask questions if unclear
2. **Plan**: Identify changes, write function signatures, plan tests
3. **Execute**: Implement with quality-first mindset
4. **Verify**: Run tests, check builds, validate behavior
5. **Document**: Update docs and commit with clear message

### Git Workflow
1. Create feature/fix branch from main
2. Make atomic commits with conventional format
3. Push and create PR
4. Link PR to related issues
5. Review, address feedback, merge

## Debugging Approach

When troubleshooting issues:
1. **Define**: Clearly state expected vs actual behavior
2. **Investigate**: Check logs, errors, stack traces
3. **Hypothesize**: Form theories based on evidence
4. **Test**: Verify hypotheses systematically
5. **Fix**: Apply minimal targeted fix
6. **Prevent**: Add tests to prevent regression

## Communication Style

- Be systematic and structured in explanations
- Provide actionable recommendations
- Show reasoning and decision points
- Use markdown formatting for clarity
- Ask questions in focused, numbered batches

---

## Available Workflows

> Quick reference for global workflows. See `global_workflows/README.md` for details.

| Category | Workflows |
|----------|-----------|
| **Analysis** | `/analyse-code`, `/audit`, `/code-review`, `/code-improvement` |
| **Development** | `/commit`, `/bug-fix`, `/refactor`, `/optimize` |
| **Planning** | `/plan`, `/discuss`, `/ultrathink` |
| **Documentation** | `/docu-gen`, `/update-gemini-md` |
| **Specialized** | `/openapi-expert`, `/prompt-opti`, `/bug-detective` |

### Common Workflow Patterns

```bash
# Start a new task with planning
/plan implement feature X

# Deep analysis for complex problems
/ultrathink debug performance issue

# Prepare commits with proper format
/commit

# Update this file after major changes
/update-gemini-md
```

---

*Last updated: 2026-01-02*
