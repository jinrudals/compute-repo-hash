# Changelog

## [1.0.3] - 2026-12-11

### Fixed
- Pass action inputs through environment variables instead of interpolating them into the shell script.
- Write the state-hash marker so cache hits can detect previously seen repository states.

### Changed
- Clarify that caching detects repeated states but does not skip repository API requests.
- Update usage examples to reference `v1.0.3`.

[1.0.3]: https://github.com/jinrudals/compute-repo-hash/compare/v1.0.2...v1.0.3
