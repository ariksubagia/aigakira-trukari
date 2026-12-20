# Changelog

All notable changes to Trukari releases are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
[Semantic Versioning](https://semver.org/). Release notes are written by the
maintainer from the merged changes in `aigakira-trukari-dev` and are included
in the GitHub Release description. Never include secrets, tokens, personal data
or AI attribution in release notes.

## How to write release notes

- Add an entry under `[Unreleased]` while changes are on `staging`, using
  `Added`, `Changed`, `Fixed`, `Security` (and `Removed` when needed).
- When a release is cut, rename `[Unreleased]` to `[<version>] - YYYY-MM-DD`
  and link it to the release tag, then open a new empty `[Unreleased]` section.
- Mention the platforms and download files when the installer/package format
  changes. Note whether an economy reset is included (Phase 1 launch yes;
  later releases normally no).
- Keep entries short and user-facing: what changed, what the driver needs to
  do. Link to an issue when there is a public one.

## [Unreleased]

### Added

- Phase 1 public launch preparation (`0.1.0`).
- Desktop packages: Arch `.pkg.tar.zst`, Debian `.deb`, RPM `.rpm` and a
  Windows `.exe` setup installer, each with minisign signatures.
- Install guide for Windows, Arch, Debian/Ubuntu, Fedora/openSUSE and flat
  pre-launch builds.

## [0.0.4] - 2026-12-19

Pre-launch build for the updater, tracker and overlay/phone testing.

## [0.0.3] - 2026-12-19

Pre-launch build for the updater, tracker and overlay/phone testing.

## [0.0.2] - 2026-12-16

Pre-launch build for tracker, daemon and plugin testing.

## [0.0.1] - 2026-12-15

First pre-launch build with the companion app, daemon and telemetry plugin.
