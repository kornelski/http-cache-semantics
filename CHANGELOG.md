# Changelog

Notable changes for each package version are listed here. Dates are based on the version bump commits.

## 4.3.0 - 2026-10-04

### Added

- Expose the cached response status through `CachePolicy.status()` and include it in `evaluateRequest()` responses.
- Add JSDoc type declarations for TypeScript consumers.

### Fixed

- Handle `Vary: *` consistently and avoid inherited JavaScript properties affecting `Vary` matching.

## 4.2.0 - 2025-02-03

### Added

- Add `evaluateRequest()` to report cached responses and required revalidation together, including stale-while-revalidate behavior.

### Fixed

- Correct `min-fresh`, stale-while-revalidate, and stale-if-error request evaluation.
- Preserve cache policy options when creating a policy after revalidation.
- Round `timeToLive()` to integer milliseconds.

## 4.1.1 - 2023-01-27

### Maintenance

- Update the Mocha development dependency. No runtime behavior changed.
