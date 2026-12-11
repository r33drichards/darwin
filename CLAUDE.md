# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains a nix-darwin configuration for managing a macOS system using Nix flakes. It includes:

- **System configuration** (`configuration.nix`): MacOS system-level packages and services
- **Home Manager configuration** (`home.nix`): User-level packages and dotfiles
- **Custom utilities**: AWS role assumption tool and shell scripts

## Essential Commands

### Building and Activating System Configuration

```bash
# Rebuild and switch to new configuration (preferred method)
sudo darwin-rebuild switch --flake .#rws-MacBook-Air

# Alternative: Apply system configuration from local flake
nix run nix-darwin -- switch --refresh --flake .

# Alternative: Apply specific host configuration
sudo nix --extra-experimental-features 'nix-command flakes' run nix-darwin -- switch --refresh --flake .#rws-MacBook-Air

# Apply from remote (GitHub)
nix run nix-darwin -- switch --refresh --flake github:r33drichards/darwin
```

### Development

```bash
# Enter development shell
nix develop

# Format Nix files
nixfmt <file.nix>
# or
nixpkgs-fmt <file.nix>
```

## Architecture

### Flake Structure

The flake defines the nix-darwin system for `rws-MacBook-Air` in `darwinConfigurations` and a Go development shell in `devShells`.

### Key Files

- `flake.nix` defines the system and development shell outputs.
- **configuration.nix**: System-level configuration including nix-darwin settings, Linux builder VM setup for cross-platform builds, and system packages
- `home.nix` configures user packages and links Codex and the SSH configuration into the home directory.
- **assume-aws-role.nix**: Defines the `aar` command-line tool for assuming AWS roles

### Linux Builder

The configuration includes a Linux builder VM (`nix.linux-builder`) that enables building Linux packages on macOS. This is configured with:
- 40GB disk, 8GB RAM, 6 cores
- Support for nixos-test, kvm, big-parallel features
- Ephemeral mode (recreated on each build)

### Custom Packages

Custom packages are built using `writeShellApplication` (e.g., `assume-aws-role.nix`) and imported into system packages via `let...in` bindings.

## Managing Dependencies

- Use nix for managing Rust dependencies and running cargo (per user global CLAUDE.md)
- System packages go in `configuration.nix`'s `environment.systemPackages`
- User packages go in `home.nix`'s `home.packages`
- Lock file updates: `nix flake update`

## Special Considerations

- Flake experimental features are enabled system-wide
- Home Manager links files using `home.file.<name>.text = builtins.readFile ./path`
- System requires macOS (aarch64-darwin architecture)
