# SPEC-121: Versioning

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Quality

## 1. Overview

This specification defines versioning for Ria Coder releases.

## 2. Semantic Versioning

```
MAJOR.MINOR.PATCH

Examples:
1.0.0  - Initial release
1.1.0  - New features, backward compatible
1.0.1  - Bug fixes only
2.0.0  - Breaking changes
```

## 3. Version Components

| Component | Increment When |
|-----------|---------------|
| **MAJOR** | Breaking changes, removed features |
| **MINOR** | New features, backward compatible |
| **PATCH** | Bug fixes, security patches |

## 4. Release Types

| Type | Branch | Example |
|------|--------|---------|
| **Stable** | main | v1.0.0 |
| **Beta** | beta | v1.1.0-beta.1 |
| **Alpha** | alpha | v1.2.0-alpha.1 |
| **RC** | release | v1.0.0-rc.1 |

## 5. Model Versioning

Models are versioned separately:

```
RIA-1B-v1.0
RIA-8B-v1.0
RIA-64B-v1.0
RIA-128B-v1.0
```

## 6. Compatibility Matrix

| Ria Coder | Min RIA Model | Max RIA Model |
|----------|--------------|--------------|
| **1.0.x** | RIA-*-v1.0 | RIA-*-v1.x |
| **1.1.x** | RIA-*-v1.0 | RIA-*-v2.x |
| **2.0.x** | RIA-*-v2.0 | RIA-*-v2.x |

## 7. Changelog Format

```markdown
# Changelog

## [1.1.0] - 2025-06-01

### Added
- Visual selection mode
- Multi-file diff viewer
- Custom plugin system

### Changed
- Improved GQA attention performance
- Updated ratatui to 0.27

### Fixed
- File preview scroll bug
- Git stash race condition

### Deprecated
- Legacy config format (auto-migrated)
```

## 8. References

- [SPEC-120: Testing Strategy](./SPEC-120-testing-strategy.md)
- [SPEC-122: Compatibility](./SPEC-122-compatibility.md)
