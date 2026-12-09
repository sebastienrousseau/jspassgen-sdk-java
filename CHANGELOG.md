<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to the jspassgen suite's `0.0.x` versioning:
each release moves by `0.0.1`, in lockstep with the suite.

## [0.0.26] - Unreleased

In lockstep with the jspassgen suite's 0.0.26.

### Added

- `docs/adr/README.md`, the index of this SDK's architecture decision
  records, which `GOVERNANCE.md` already named but did not exist. It
  has no record yet and points to the suite-wide records.
- The README's Security section links the project's [OpenSSF Best
  Practices entry](https://www.bestpractices.dev/projects/17855), which
  reached the passing level on 2026-12-09.

### Changed

- Dependabot waits 7 days after a release before it proposes an update
  (`cooldown` `default-days: 7` on every ecosystem in
  `.github/dependabot.yml`), the minimum release age applied to every
  dependency. Security updates are not delayed.
- `mise.toml` pins every tool `make docs-lint` and `make audit` call,
  at the versions CI runs: OSV-Scanner 2.7.1, codespell 2.4.3, REUSE
  6.3.0, lychee 0.24.2, and Node.js 24.23.0 (npm 11.21.3) for
  markdownlint, with uv 0.13.12 to install codespell and REUSE. After
  `mise install`, `make check docs-lint audit` passes with no global
  tool versions. Before, both targets failed unless every tool was
  installed outside the repository (a mise shim with no version set
  stops with "No version is set for shim"). JDK 21 and `./mvnw` are
  unchanged; so is the library.
- The version is 0.0.26 in `pom.xml`, `Jspassgen.VERSION`,
  `CITATION.cff`, the README install snippet and `VERSION` note, and
  the `SECURITY.md` and `SUPPORT.md` support tables, which list 0.0.26
  as in development while 0.0.25 stays the latest release. The
  library's behaviour is unchanged.

## [0.0.25] - 2026-12-08

In lockstep with the jspassgen suite's 0.0.25.

### Fixed

- The release notes' checksums list `SHA256SUMS` itself, so every
  asset attached to a release has its SHA-256 in the notes. The 0.0.23
  and 0.0.24 notes omitted it; the 0.0.24 notes were corrected.
- OpenSSF Scorecard's Fuzzing check finds the Jazzer fuzz tests. Its
  file scan skips every path under `src/test/`, so it never saw
  `SecureRandomSourceFuzzTest` and scored the project as not fuzzed,
  although the 0.0.23 entry below said it would recognise them.
  `SecureRandomSourceFuzzTest` and `FuzzedRandom` move to
  `src/fuzz/java`, which `pom.xml` adds to the test compilation and to
  PMD; their inputs stay in `src/test/resources`, and every `mvn test`
  still replays them. Scorecard 5.6.0 run locally scores Fuzzing 10
  with this layout, 0 without it.

### Changed

- `./mvnw` runs Maven 3.10.2 instead of 3.10.1, checked against its
  SHA-256 (cross-checked with the SHA-512 Maven Central publishes).
  The library itself is unchanged.
- The README logo loads from cloudcdn.pro
  (`jspassgen/v1/logos/jspassgen.svg`) instead of
  raw.githubusercontent.com, as jspassgen's README does from 0.0.25.
- CI actions: `github/codeql-action` (init, analyze, upload-sarif)
  4.39.3 to 4.39.5, `actions/setup-node` 7.1.0 to 7.2.0 and
  `ossf/scorecard-action` 2.5.0 to 2.6.0, each pinned by commit SHA
  (Dependabot #15).
- The version is 0.0.25 in `pom.xml`, `Jspassgen.VERSION`,
  `CITATION.cff`, the README install snippet and text, and the
  `SECURITY.md` and `SUPPORT.md` support tables, where 0.0.25 is the
  latest release and 0.0.24 is superseded. The library's behaviour is
  unchanged.

## [0.0.24] - 2026-11-21

In lockstep with the jspassgen suite's 0.0.24.

### Added

- Releases carry their SLSA build provenance. The release workflow
  attests every release file with `actions/attest-build-provenance`,
  signed through Sigstore and stored as a GitHub attestation, and
  attaches the bundle, listed in the release checksums, as
  `jspassgen-sdk-java-<version>.intoto.jsonl`. Check a download with
  `gh attestation verify <file> --repo sebastienrousseau/jspassgen-sdk-java`.
  This answers the OpenSSF Scorecard Signed-Releases check.

### Changed

- The version is 0.0.24 in `pom.xml`, `Jspassgen.VERSION`,
  `CITATION.cff`, the README install snippet and the `SECURITY.md` and
  `SUPPORT.md` support tables. The library's behaviour is unchanged.

## [0.0.23] - 2026-11-20

In lockstep with the jspassgen suite's 0.0.23.

### Added

- `.github/CODEOWNERS`: the maintainer owns every file, so the main
  ruleset's required review has a code owner to request.
- Jazzer fuzz tests (`SecureRandomSourceFuzzTest`, test scope
  `com.code-intelligence:jazzer-junit` 0.30.0): with the argument and
  every random byte chosen by the fuzzer, `randomInt` stays in
  `[0, max)`, redraws exactly the draws at or above the largest
  multiple of `max` below 2^32 and returns the accepted draw modulo
  `max`; `bytes(n)` returns exactly the `n` drawn bytes; both reject a
  bound below 1 before drawing. Every `mvn test` replays the committed
  inputs, so CI runs them on Java 17 and 21; `JAZZER_FUZZ=1` fuzzes
  (`DEVELOPMENT.md`). This is the Jazzer integration OpenSSF Scorecard's
  Fuzzing check recognises for Java.

### Changed

- The version is 0.0.23 in `pom.xml`, `Jspassgen.VERSION`,
  `CITATION.cff`, the README install snippet and the `SECURITY.md` and
  `SUPPORT.md` support tables. The library's behaviour is unchanged.

## [0.0.22] - 2026-11-18

The repository's first version, at the first jspassgen suite version.

### Added

- `RandomSource`, the Java form of jspassgen's `RandomGeneratorPort`:
  `bytes(n)` and `randomInt(max)`, both rejecting values below 1 with
  `IllegalArgumentException`.
- `SecureRandomSource`, backed by `SecureRandom`, with an unbiased
  `randomInt` by rejection sampling over 32-bit draws.
- `Jspassgen.VERSION`.
- Unit tests: exact draws through a scripted generator, a chi-squared
  uniformity test, a modulo-bias test and the error cases; JaCoCo at
  100 % line and branch coverage.
- The build (`./mvnw` with pinned Maven and trusted checksums, PMD
  complexity ceilings, `make check`), CI on Java 17 and 21, CodeQL,
  DCO, docs lint, OSV-Scanner audit, OpenSSF Scorecard, Dependabot and
  the community and policy documents.
- The release workflow (`.github/workflows/release.yml`): on a signed
  annotated `v<version>` tag it checks the tag
  (`scripts/verify-release-tag`), runs `make check` and `make audit`,
  builds the jar, sources and Javadoc jars with `SHA256SUMS`, publishes
  them GPG-signed to Maven Central through the Central Portal after a
  maintainer approves the `maven-central` environment, and drafts the
  GitHub release. The `release` Maven profile and
  `make release-dry-run` hold the publication build; normal builds are
  unchanged.

### Fixed

- `make release-dry-run` starts from a clean `target/`. After
  `make check`, stale Javadoc pages were packed into the Javadoc jar,
  so the release run's checksums did not match the publish job's
  rebuild and the first `v0.0.22` run stopped before uploading.

### Not included

- Generators, validation and entropy: jspassgen's conformance kit
  shipped in jspassgen 0.0.21, but no generator is ported here yet, so
  the kit is not replayed.
- `conformance/`, `ci/core.ref`, examples, benchmarks, fuzz targets, the
  demo and the rendered manual.
