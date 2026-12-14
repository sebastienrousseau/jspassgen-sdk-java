<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Development

The single entry point for working on `jspassgen-sdk-java`: the
toolchain, every CI gate reproduced locally, the test layout and the
release model. [CONTRIBUTING.md](CONTRIBUTING.md) covers the
pull-request etiquette.

## Toolchain

| Tool | Version | Why |
| :--- | :--- | :--- |
| JDK | 17 or newer (CI: Temurin 17 and 21; `mise.toml`: 21) | The build floor is `maven.compiler.release` 17 |
| Maven | 3.10.2 via `./mvnw` (SHA-256 checked) | Any 3.9.0+ works |
| GNU Make | any | The task runner |
| OSV-Scanner | 2.7.1 (CI: `OSV_VERSION` in `audit.yml` and `release.yml`) | `make audit` |
| Node.js | 24.23.0, with npm 11.21.3 (CI: 22) | `npx markdownlint-cli2` in `make docs-lint` |
| codespell | 2.4.3 (CI: actions-codespell v2.4.3) | `make docs-lint` |
| REUSE | 6.3.0 (CI: reuse-action v6.0.0, image `fsfe/reuse:6`) | `make docs-lint` |
| lychee | 0.24.2 (CI: lychee-action v2.9.0) | `make docs-lint` |
| uv | 0.13.12 | How mise installs codespell and REUSE |
| Optional | `actionlint` | The workflow lint |

`mise install` installs every tool above except GNU Make and
`actionlint`, at these versions; `make check`, `make docs-lint` and
`make audit` then need nothing else on the `PATH`. A pin in `mise.toml`
moves with its CI counterpart.

## Every CI gate, locally

| CI job | Local command | What it checks |
| :--- | :--- | :--- |
| CI / Lint and format | `scripts/verify-release-versions` and `make format-check size lint` | Versions agree; no tabs, trailing spaces or CRLF; library within 100 columns; 500 lines per file; `javac -Xlint:all -Werror`; PMD ceilings |
| CI / Build, unit tests and coverage (Java 17, 21) | `make check` | `mvn verify`: unit tests, JaCoCo 100 % line and branch, PMD; Javadoc with doclint |
| Dependency audit | `make audit` | CycloneDX SBOM scanned by OSV-Scanner |
| Docs lint | `make docs-lint` | markdownlint, codespell, REUSE, lychee (offline) |
| CodeQL, Scorecard, DCO | (GitHub only) | Static analysis, supply-chain posture, `Signed-off-by` on every commit |
| Release / Check the tag, run the gate, build the jars (on a `v*` tag) | `scripts/verify-release-tag v<version>` and `make check audit release-dry-run` | The tag (see [Release model](#release-model)), every gate, the release build |

Not present yet, because they would have nothing to run: a conformance
job (the kit ships in jspassgen 0.0.21, but no generator is ported here
to run it) and a docs deployment (no rendered manual). The Jazzer fuzz
tests need no job of their own: every `mvn test`, so every CI test
job, replays their committed inputs ([Fuzzing](#fuzzing)).

## Tests

The unit tests are in `src/test/java`; the fuzz tests and their helper
are in `src/fuzz/java`, which `pom.xml` adds to the test compilation and
to PMD ([Fuzzing](#fuzzing)).

| Location | What |
| :--- | :--- |
| `SecureRandomSourceTest` | Range and error cases, exact draws through `ScriptedRandom`, the rejection path, chi-squared uniformity (p = 1e-6) and a modulo-bias check |
| `ScriptedRandom` | A `SecureRandom` that returns scripted bytes, for exact draws |
| `SecureRandomSourceFuzzTest` | Jazzer `@FuzzTest`s: `randomInt` is rejection sampling over the fuzzer's draws (in range, every rejected draw at or above the limit, the result the accepted draw modulo `max`); `bytes` returns exactly the drawn bytes; both reject bounds below 1 without drawing |
| `FuzzedRandom` | A `SecureRandom` that returns the fuzzer's bytes (zeros once they run out) and records them |

### Fuzzing

The fuzz tests use [Jazzer](https://github.com/CodeIntelligenceTesting/jazzer)'s
JUnit integration. In a plain `mvn test` (regression mode) each
`@FuzzTest` runs once on an empty input and once on each file under
`src/test/resources/com/jspassgen/SecureRandomSourceFuzzTestInputs/<method>/`.
To fuzz one method, set `JAZZER_FUZZ=1` and select it:

```sh
JAZZER_FUZZ=1 JAZZER_MAX_DURATION=60s ./mvnw -B test \
  -Dtest='SecureRandomSourceFuzzTest#randomIntIsRejectionSampling' -Djacoco.skip=true
```

The generated corpus goes to `.cifuzz-corpus/` (ignored by git). A
crashing input is written next to the committed ones; fix the cause and
commit the input, so it is replayed from then on.

The fuzz test sources sit in `src/fuzz/java` rather than `src/test/java`
because OpenSSF Scorecard's Fuzzing check skips every file under
`src/test/`; there it finds the Jazzer integration. Their inputs stay in
`src/test/resources`, where Jazzer reads and writes them. No
ClusterFuzzLite job runs them: this library parses no input it does not
control, and every CI test job replays the committed inputs.

### Coverage and complexity

JaCoCo fails `mvn verify` below 100 % line and 100 % branch coverage of
`src/main`, with no exclusions. PMD enforces cyclomatic 10, cognitive 15
and 60 statements per method on main and test code; `make size`
enforces 500 lines per file. Halstead difficulty (ceiling 30) has no
maintained Java tool in the build and is not measured.

## Release model

- Versions are `0.0.N` and move by `0.0.1` in lockstep with the jspassgen
  suite; `pom.xml` is the source of truth.
- Work happens on `feat/v<next-version>`, the only pull request into
  `main`.

`.github/workflows/release.yml` releases a pushed `v<version>` tag to
Maven Central. The first release is the suite's first lockstep version,
0.0.22.

1. On `feat/v<version>`: move the version in `pom.xml` and its
   restatements, and date the `CHANGELOG.md` heading. Merge the release
   pull request into `main` once CI is green.
2. Tag `main` with a signed annotated tag, check it, and push it:
   `git tag -s v<version> -m "jspassgen-sdk-java v<version>"`, then
   `git verify-tag v<version>` (`KEYS.asc`) and
   `scripts/verify-release-tag v<version>`.
3. The `check` job runs `scripts/verify-release-tag`, which refuses a
   tag that is not annotated, not signed, not on the checked-out commit,
   whose message is not exactly `jspassgen-sdk-java v<version>`, or
   whose version disagrees with `pom.xml` or any file that restates it.
   It then runs `make check` and `make audit`, builds the jar, sources
   and Javadoc jars with `make release-dry-run` (unsigned, nothing
   uploaded), and writes `SHA256SUMS`. CI cannot verify the signature
   itself; step 2 does.
4. The `publish-central` job waits for a maintainer to approve the
   `maven-central` environment. It skips a version already on Maven
   Central; otherwise it rebuilds the jars, checks them against
   `SHA256SUMS` (the build is reproducible through
   `project.build.outputTimestamp`), signs them with GPG and uploads
   them through the Central Portal plugin (`-Prelease deploy`), then
   waits until the version is on repo1.maven.org.
5. The `github-release` job drafts the GitHub release
   `jspassgen-sdk-java <version>` with the jars and `SHA256SUMS`. The
   maintainer writes the Highlights and publishes the draft.

The `release` Maven profile holds everything publication needs (the
sources, Javadoc, GPG and Central Portal plugins), so `make check` and
normal builds do not touch it and need no key. `make release-dry-run`
runs it locally: it builds the Central bundle in
`target/central-publishing/` and uploads nothing; set `GPG_KEYNAME` to
sign as well.

Maven Central has no OIDC trusted publishing, so the `maven-central`
environment holds four secrets: `CENTRAL_TOKEN_USERNAME` and
`CENTRAL_TOKEN_PASSWORD` (a Central Portal user token),
`GPG_PRIVATE_KEY` (the ASCII-armoured OpenPGP key that signs the
artifacts) and `GPG_PASSPHRASE`. Before the first release the
maintainer verifies the `com.jspassgen` namespace at Sonatype Central
(a DNS TXT record on jspassgen.com), generates the user token, and
publishes the OpenPGP public key to a keyserver Central reads (for
example keys.openpgp.org). That key signs Maven artifacts only; commits
and tags stay SSH-signed (`KEYS.asc`).
