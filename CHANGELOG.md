# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

### Fixed

- Return a failed verification result for invalid response objects, non-boolean `success` fields, and nonnumeric or non-finite scores.
- Report exceptions from HTTP requests and response handling, including custom HTTPX hooks, through `VerificationResult.error`.

## [1.0.1] - 2026-12-26

### Fixed

- Use a valid PyPI classifier for asyncio support.
- Include `py.typed` so type checkers recognize the package's inline annotations.

## [1.0.0] - 2026-08-28

### Added

- Synchronous and asynchronous hCaptcha token verification clients.
- Typed request parameters and structured verification results.

### Fixed

- Validate injected HTTP client session types at construction.
- Validate local score threshold values at construction.
