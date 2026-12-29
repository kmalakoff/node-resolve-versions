# Changelog

All notable changes to node-resolve-versions are documented here.

## [1.6.5] - 2026-12-29

### Changed

- Requires node-semvers 1.10.0 or later. Its `lts` range selects every long-term release line from Node's schedule (0.8, 0.10, 0.12, then 4 and later), so `major,lts` lists one release per supported line and includes Node 27 and later as Node adds them.

## [1.6.4] - 2026-12-28

### Fixed

- Depends on semver 5.7.3, which fixes a ReDoS in range parsing (GHSA-rfgr-cjwv-66j6).
