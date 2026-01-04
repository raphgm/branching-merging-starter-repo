# Contributing Guidelines

Thank you for contributing to the Branching and Merging Starter Repository! This document provides guidelines and rules for contributing to this project.

## 🌿 Branch Naming Conventions

Following a consistent branch naming convention helps keep the repository organized and makes it clear what each branch is for.

### Branch Name Format

```
<type>/<short-description>
```

### Branch Types

- **feature/** - New features or enhancements
  - Example: `feature/add-modulo`
  - Example: `feature/calculator-ui`

- **bugfix/** - Bug fixes
  - Example: `bugfix/division-by-zero`
  - Example: `bugfix/test-timeout`

- **hotfix/** - Urgent fixes for production issues
  - Example: `hotfix/security-patch`
  - Example: `hotfix/critical-error`

- **docs/** - Documentation changes
  - Example: `docs/update-readme`
  - Example: `docs/api-documentation`

- **refactor/** - Code refactoring without changing functionality
  - Example: `refactor/simplify-calculator`
  - Example: `refactor/extract-helpers`

- **test/** - Adding or modifying tests
  - Example: `test/add-edge-cases`
  - Example: `test/integration-tests`

- **chore/** - Maintenance tasks, dependency updates
  - Example: `chore/update-dependencies`
  - Example: `chore/configure-linter`

### Branch Naming Rules

✅ **DO:**
- Use lowercase letters
- Use hyphens to separate words
- Keep it short but descriptive
- Use the appropriate prefix

❌ **DON'T:**
- Use spaces or special characters
- Make it too long (max 50 characters)
- Use vague names like `fix` or `update`
- Include issue numbers alone (use descriptive names)

### Examples

**Good:**
```
feature/add-square-root
bugfix/handle-negative-numbers
docs/update-installation-guide
refactor/extract-validation
```

**Bad:**
```
new-feature
fix
my_branch
FEATURE/ADD/SOMETHING
```

## 💬 Commit Message Conventions

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification for commit messages.

### Commit Message Format

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Commit Types

- **feat:** A new feature
- **fix:** A bug fix
- **docs:** Documentation changes
- **style:** Code style changes (formatting, missing semicolons, etc.)
- **refactor:** Code refactoring
- **test:** Adding or updating tests
- **chore:** Maintenance tasks

### Commit Message Rules

✅ **DO:**
- Start with a type prefix
- Use present tense ("add" not "added")
- Keep the first line under 72 characters
- Use lowercase for the description
- Be specific and descriptive

❌ **DON'T:**
- Use past tense
- End with a period
- Be vague ("updated stuff")
- Write long descriptions in the subject line

### Commit Message Examples

**Good:**
```
feat: add modulo function to calculator
fix: handle division by zero error
docs: update README with setup instructions
test: add edge cases for multiply function
refactor: simplify error handling logic
```

**Bad:**
```
Updated code
Fixed bug
Changes
WIP
asdf
```

### Detailed Commit Messages

For complex changes, add a body to explain the "why":

```
feat: add power function to calculator

The calculator now supports exponentiation using Math.pow().
This was requested by users who need to perform scientific
calculations.

Closes #123
```

## 🔄 Pull Request Process

1. **Create a branch** following the naming conventions above
2. **Make your changes** in small, focused commits
3. **Write or update tests** for your changes
4. **Ensure all tests pass** locally before pushing
5. **Push your branch** to GitHub
6. **Create a Pull Request** with:
   - A clear title describing the change
   - A description of what changed and why
   - References to any related issues
7. **Wait for CI** to complete successfully
8. **Request a review** from a maintainer or peer
9. **Address feedback** if any changes are requested
10. **Merge** once approved and CI passes

## 🧪 Testing Requirements

- All new features must include tests
- Bug fixes should include tests that would have caught the bug
- All tests must pass before merging
- Aim for high code coverage (>80%)

## 📝 Code Style Guidelines

- Use clear, descriptive variable names
- Add comments for complex logic
- Follow existing code formatting
- Keep functions small and focused
- Use meaningful function names

## ✅ Pull Request Checklist

Before submitting a PR, ensure:

- [ ] Branch name follows conventions
- [ ] Commit messages follow conventions
- [ ] All tests pass locally
- [ ] New tests added for new features
- [ ] Documentation updated if needed
- [ ] No merge conflicts with main
- [ ] CI pipeline passes

## 🚫 What NOT to Do

- Don't commit directly to `main`
- Don't push broken code
- Don't commit sensitive information (passwords, API keys)
- Don't include large binary files
- Don't mix multiple unrelated changes in one PR
- Don't force push to shared branches

## 🤝 Code Review Guidelines

When reviewing PRs:

- Be constructive and respectful
- Ask questions rather than making demands
- Explain the "why" behind suggestions
- Approve when changes meet requirements
- Test the changes locally if needed

## 📞 Getting Help

If you have questions about contributing:

- Check existing issues and PRs
- Read the README.md
- Ask your instructor or teaching assistant
- Open an issue for discussion

## 🎓 Learning Goals

Remember, the goal of this repository is to learn Git workflows. Don't worry about making mistakes - that's part of learning! Focus on:

- Understanding the workflow
- Following conventions
- Writing clear commits
- Collaborating effectively

Thank you for contributing! 🎉
