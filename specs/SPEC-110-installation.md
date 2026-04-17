# SPEC-110: Installation

**Version**: 1.0  
**Status**: Approved  
**Last Updated**: 2025-04-09  
**Category**: Deployment

## 1. Overview

This specification defines installation methods for Ria Coder.

## 2. Installation Methods

### 2.1 Cargo Install

```bash
cargo install ria-coder
```

Requirements:
- Rust 1.75+
- Build essentials (gcc, make)

### 2.2 Pre-built Binary

```bash
curl -sL https://riallm.org/install.sh | sh
```

Downloads platform-specific binary to `~/.local/bin/ria`.

### 2.3 Package Managers

```bash
# macOS
brew install ria-coder

# Arch Linux
pacman -S ria-coder

# Nix
nix-env -iA nixpkgs.ria-coder
```

## 3. Post-Installation

```bash
# Verify installation
ria coder --version
# ria-coder 1.0.0

# Download default model
ria model download ria-8b-q4_k_m

# Initialize config
ria init
```

## 4. Model Management

```bash
# List available models
ria model list

# Download model
ria model download ria-8b-q4_k_m

# Remove model
ria model remove ria-1b

# Check model integrity
ria model verify ria-8b-q4_k_m
```

## 5. Uninstallation

```bash
# Cargo
cargo uninstall ria-coder

# Manual
rm ~/.local/bin/ria
rm -rf ~/.ria-coder/
```

## 6. System Requirements

| Component | Minimum | Recommended |
|----------|---------|-------------|
| **OS** | Linux 20.04+ | Linux 22.04+ |
| **CPU** | 4 cores | 8+ cores |
| **RAM** | 8 GB | 16+ GB |
| **Storage** | 10 GB | 50 GB |
| **GPU** | None | 6+ GB VRAM |
| **Terminal** | 80×24 | 120×40+ |

## 7. References

- [SPEC-111: Requirements](./SPEC-111-requirements.md)
- [SPEC-112: Quick Start](./SPEC-112-quick-start.md)
