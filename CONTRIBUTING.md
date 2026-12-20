# Contributing to WTFDeadline

## Code Quality and Formatting

All contributors must follow the shared code formatting standards.

### Tools

| Tool           | Purpose                    |
| -------------- | -------------------------- |
| EditorConfig   | Consistent editor settings |
| Prettier       | Code formatting            |
| Husky          | Git hook management        |
| lint-staged    | Formatting staged files    |
| GitHub Actions | Automated quality checks   |

### Initial Setup

After cloning the repository, run:

```bash
npm ci
```

This installs the required dependencies and initializes Git hooks.

### Formatting Commands

Format the repository:

```bash
npm run format
```

Check formatting without modifying files:

```bash
npm run format:check
```

Format a specific file:

```bash
npx prettier --write path/to/file
```

### Pre-commit Hooks

Husky automatically runs lint-staged before each commit. Supported staged files are formatted using Prettier.

Contributors should not bypass pre-commit hooks during normal development.

### Continuous Integration

GitHub Actions checks formatting on pull requests targeting `main` and `develop`.

Contributors must resolve formatting failures before merging.

### Upcoming Quality Tools

- Ruff for Python formatting and linting.
- ESLint for JavaScript and React linting.

These tools will be configured when the respective application environments are established.
