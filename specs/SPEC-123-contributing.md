# SPEC-123: Contributing

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Quality

## 1. Overview

This specification defines contribution guidelines for Ria Coder.

## 2. Contribution Types

| Type | Description | Process |
|------|-------------|---------|
| **Bug fix** | Fix existing issue | PR with test |
| **Feature** | New functionality | RFC + PR |
| **Documentation** | Docs, examples | Direct PR |
| **Plugin** | New plugin | Plugin registry |
| **Spec** | Specification change | Spec PR |

## 3. Pull Request Requirements

| Requirement | Description |
|------------|-------------|
| **Tests** | New/updated tests |
| **Documentation** | Updated docs |
| **Changelog** | Entry in CHANGELOG.md |
| **Spec update** | If behavior changes |

## 4. Code Style

```bash
# Format code
cargo fmt

# Check linting
cargo clippy -- -D warnings

# Run tests
cargo test
```

## 5. Commit Message Format

```
type(scope): description

Types: feat, fix, docs, style, refactor, test, chore
Scopes: tui, agent, tools, safety, context, core
```

## 6. Review Process

| PR Type | Required Reviews | Additional |
|---------|-----------------|-----------|
| **Bug fix** | 1 reviewer | - |
| **Feature** | 2 reviewers | Spec approval |
| **Breaking change** | 2 reviewers + maintainer | Migration plan |
| **Spec change** | 2 reviewers | Community notice |

## 7. Getting Started

```bash
# Fork and clone
git clone git@github.com:your/ria-coder.git

# Set up development environment
cargo build
cargo test

# Create feature branch
git checkout -b feature/my-feature

# Make changes, commit, push
git push origin feature/my-feature

# Open pull request
```

## 8. References

- [SPEC-120: Testing Strategy](./SPEC-120-testing-strategy.md)
- [SPEC-121: Versioning](./SPEC-121-versioning.md)
