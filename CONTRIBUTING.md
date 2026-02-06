# Contributing to Projects

Thank you for your interest in contributing! This document outlines the process and guidelines for contributing to our open source projects.

## Code of Conduct

This project adheres to our [Code of Conduct](https://github.com/lu-creative-tech/oss-standards/blob/main/CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior using [GitHub Discussions](https://github.com/lu-creative-tech/oss-standards/discussions).

## How Can I Contribute?

### Reporting Bugs

Before creating a bug report:
- Check the [existing issues](https://github.com/lu-creative-tech/oss-dotnet-relayr/issues)
- Ensure you're using the latest version
- Collect relevant information (version, OS, error messages, reproduction steps)

**Use the following template** when creating an issue:

```markdown
**Describe the bug**
A clear description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '...'
3. See error

**Expected behavior**
What you expected to happen.

**Environment:**
- OS: [e.g., Ubuntu 22.04]
- Version: [e.g., 2.1.0]
- Runtime: [e.g., Node.js 18.x]

**Additional context**
Add any other context about the problem.
```

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. Provide:
- Clear use case and motivation
- Specific proposal or examples
- Why this benefits the broader community

### Pull Requests

1. **Fork the repository** and create your branch from `main`
2. **Make your changes** following our coding standards
3. **Add tests** for new functionality, if applicable
4. **Update documentation** as needed
5. **Ensure tests pass** and code is properly formatted
6. **Submit your pull request**

## Development Setup

### Local Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/oss-dotnet-relayr.git
cd project

# Add upstream remote
git remote add upstream https://github.com/lu-creative-tech/oss-dotnet-relayr.git

```

**Standards**:
- Follow language-specific style guides
- Write clear, self-documenting code
- Add comments for complex logic
- Keep functions small and focused
- Use meaningful variable and function names

## Git Workflow

### Branch Naming

- Feature: `feature/short-description`
- Bug fix: `fix/issue-number-short-description`
- Documentation: `docs/short-description`
- Refactoring: `refactor/short-description`

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
type(scope): subject

body

footer
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples**:
```
feat(api): add user authentication endpoint

Implements JWT-based authentication with refresh tokens.
Includes rate limiting and session management.

Closes #123
```

```
fix(parser): handle edge case in date parsing

Previously crashed on ISO8601 dates without timezone.
Now defaults to UTC when timezone is missing.

Fixes #456
```

### Pull Request Process

1. **Update your branch** with latest upstream changes:
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Push to your fork**:
   ```bash
   git push origin feature/your-feature
   ```

3. **Open a pull request** on GitHub with:
   - Clear title describing the change
   - Reference to related issues
   - Description of what changed and why
   - Screenshots for UI changes, if applicable
   - Any breaking changes highlighted

4. **Address review feedback**:
   - Respond to all comments
   - Make requested changes
   - Push updates (no force-push during review)

5. **Squash commits** if requested before merge

### PR Review Criteria

Your PR will be reviewed for:
- ✅ Code quality and style compliance
- ✅ Documentation updates
- ✅ No breaking changes (or properly documented/versioned)
- ✅ Performance implications considered
- ✅ Security implications reviewed

### README Updates

Update README.md when:
- Adding new features
- Changing configuration options
- Modifying installation steps
- Adding new dependencies

## Getting Help

Via [GitHub Discussions](https://github.com/lu-creative-tech/oss-standards/discussions)

## Recognition

Contributors are recognized in:
- CONTRIBUTORS.md file in each project
- Release notes

Thank you for contributing! 🎉