# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- README rewritten to be shorter

## [0.1.0] - 2025-09-07

### Added
- Build `.deb` packages from a binary with `-name`, `-version`, `-arch`, `-bin`, `-config`
- Auto-generated package layout (`usr/local/bin`, `etc/`, `var/log/`)
- Input validation for package name, version and architecture
- Architectures: `amd64`, `arm64`, `armhf`, `i386`, `all`
- `-maintainer` flag and `DEBFORGE_MAINTAINER` environment variable
- `-verbose` mode with package verification via `dpkg-deb --info` / `--contents`
- `-no-cleanup` to keep the build directory
- `-h`, `--help`
- Colored, timestamped logging
- Man page (`debforge.1`)
- Post-install and pre-removal scripts
- `build-debforge.sh` to package debforge itself
- Apache 2.0 license

[Unreleased]: https://github.com/nishujangra/debforge/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/nishujangra/debforge/releases/tag/v0.1.0
