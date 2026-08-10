# Known Limitations

This page records current repository constraints that affect setup, maintenance, and release claims.

## Platform and implementation scope

- The active implementation targets macOS 26 with Swift 6.3 and Apple networking, crypto, security, and Darwin APIs.
- The C99 tree is a planned skeleton. It has no protocol source, build system, command-line tools, or tests.
- The C++23 tree is a planned skeleton. It has no protocol source, build system, command-line tools, or tests.
- Real client and server network sessions support packet transport. Frame transport is limited to lower-level conformance scenarios.

## Repository tooling

- No dedicated lint command is defined.
- No dedicated formatter command is defined.
- No database, migration, Docker, background worker, scheduler, or production deployment workflow is present.
- `swift build` is the available build and type-checking command.

## Package differences

The root `Package.swift` is the public package. `Swift/Package.swift` additionally includes test support and library smoke executables. Shared module changes may require edits to both manifests, but the product sets are intentionally different.

## Time-sensitive evidence

The external interoperability matrix documents proof from 20 June 2026. It demonstrates the tested revisions and environment on that date; it does not replace a fresh run for a new release or a current compatibility claim.

## Changes requiring deliberate review

Obtain explicit project-owner review before:

- broadening certificate trust or local self-signed behavior
- changing security reporting or public log redaction
- changing release artifact or reproducibility requirements
- changing the CI platform or supported Swift/macOS baseline
- treating C99 or C++ work as implemented rather than planned
- introducing a production deployment model
