# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed
- `bitwarden-wofi`: the root level passes `-D search_only_from=N` to wofi. A
  wofi build that supports the option shows only the commands and folders
  until you start typing; stock wofi ignores it and behaves as before.

### Fixed
- `bitwarden-wofi`: a `wofi` wrapper that closes the menu on a click outside
  can exit with status `3`; the whole menu then closes instead of going one
  level back.
- `rbw-rofi-menu`: the delete confirmation dialog was empty because
  `</dev/null` overrode the piped options, so a delete could never be confirmed.

### Changed
- Release tags no longer use the `v` prefix (`v1.5.0` → `1.5.0`).

### Added
- CI (ShellCheck, Python and JSON syntax), pre-commit config, Dependabot for
  GitHub Actions (pinned to a commit SHA), `.gitignore`, `SECURITY.md` and
  this changelog.

## [1.5.0] - 2026-12-09

### Changed
- New `bin/bitwarden-wofi` frontend (wofi instead of walker + elephant):
  folders, search across the whole vault and a per-entry action menu (copy
  username/password/TOTP, edit, delete). Reads `rbw list` fresh on every open;
  nothing is cached on disk and no daemon needs restarting.
- Prompts for generating/adding entries and confirming deletes use wofi. When
  adding an entry you choose "Bez složky" / "Nová složka…" explicitly.
- `pinentry-rbw` is now a wrapper that turns fullscreen off while the password
  prompt is open; the former wrapper is `pinentry-rbw-orig`.
- README rewritten for wofi, including upgrade steps from 1.0.0.

### Removed
- `bitwarden-generate-menus`, `wait-for-elephant` and the elephant/walker
  systemd drop-ins.

## [1.0.0]

- First release (walker + elephant frontend).

