# Contributing to log-assert

Thank you for your interest in contributing! This document covers everything you need to get started.

---

## Prerequisites

| Tool | Minimum version |
|------|----------------|
| Java | 21 |

No other tools required — this repo ships a Maven wrapper (`./mvnw`) that downloads and pins
Maven 3.9.16 automatically. GPG is only needed for publishing releases (maintainers only).

---

## Build & test

```bash
# Clone
git clone https://github.com/usmanakram232/log-assert.git
cd log-assert

# Compile and run all tests
./mvnw test

# Full build (includes sources + javadoc jars)
./mvnw package

# Auto-format source code (Google Java Format)
./mvnw fmt:format

# Check formatting without modifying files
./mvnw fmt:check
```

Full local verification — this is exactly what CI runs:

```bash
./mvnw --batch-mode verify fmt:check -P '!release'
```

The `-P '!release'` flag is required for `verify`/`release:prepare` — without it Maven activates
GPG signing and Central publishing, which fail unless a GPG key and `settings-central.xml` are
present. Plain `./mvnw test` and `./mvnw package` do not need the flag.

Tests must pass before every commit — `BUILD SUCCESS` with `Failures: 0, Errors: 0, Skipped: 0`.
(The exact test count changes as coverage grows; don't hardcode it in commit messages or docs.)

---

## Code style

This project uses **Google Java Format** enforced by `fmt-maven-plugin`.

- Run `./mvnw fmt:format` before committing — CI will fail on format violations.
- Java 21: use `switch` expressions, records, `var` where they improve clarity.
- No Lombok. No code generation.
- `Optional` in return positions instead of `null` (except `LogCaptorStore` internals).
- Every public method must have a Javadoc comment.

---

## Branch & commit conventions

- Branch from `main` with a prefix: `feat/`, `fix/`, `chore/`, `docs/`
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/):
  ```
  fix(assertj): correct hasSize singular grammar
  feat(assertj): add atLevelAtLeast filter method
  chore: bump assertj 3.26.3 → 3.27.7
  ```

---

## Pull request checklist

Before opening a PR, verify:

- [ ] `./mvnw test` → `BUILD SUCCESS`, 0 failures
- [ ] `./mvnw fmt:check` → `BUILD SUCCESS`
- [ ] New public methods have Javadoc
- [ ] New behaviour has corresponding tests (both happy path and failure path with exact message assertions)
- [ ] No new `compile`-scope non-optional dependencies without discussion

---

## What to work on

See [open issues](https://github.com/usmanakram232/log-assert/issues) — issues labelled `good first issue` are a good starting point.

Some known enhancements tracked for future versions:
- `@EchoLogs` integration test coverage
- Annotation inheritance tests for all four annotations
- `module-info.java` for JPMS support
- Logback adapter (`logback-classic` backend)

---

## Project structure

```
src/main/java/io/github/logassert/
├── core/          Pure-Java API — no framework dependencies
├── assertj/       Fluent AssertJ-style DSL — main user entrypoint
├── jboss/         JBoss Log Manager adapter
└── junit5/        JUnit 5 extension + annotations

src/test/java/     Mirror packages — one test class per production class
```

See `AGENTS.md` for the full package contract and domain language glossary.

---

## Reporting bugs

Please open a [GitHub issue](https://github.com/usmanakram232/log-assert/issues/new) with:
1. Minimal reproducible test case
2. Expected vs actual behaviour
3. Java version (`java -version`), JBoss Log Manager version, Quarkus version (if applicable)
