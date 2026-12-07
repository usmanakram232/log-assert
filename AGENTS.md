# AGENTS.md — log-assert

Agent instructions for this repository. Read before touching any file.

---

## What this project is

`log-assert` is a **JUnit 5 test-utility library** for Java/Quarkus projects. It captures log
records from **JBoss Log Manager** in-memory during a test and exposes them via a fluent
**AssertJ-style DSL**. Published to Maven Central as `io.github.usmanakram232:log-assert`.

This is a **library** that runs inside other people's test suites. Every design decision must
account for executing in someone else's process. The README carries an **experimental** banner —
APIs may change between minor versions.

---

## Build & test commands

Use the Maven wrapper (`./mvnw`) — it downloads and pins Maven 3.9.16 automatically, no PATH
setup required, and matches CI exactly.

```bash
./mvnw test                              # compile + run all tests
./mvnw test -Dtest=LogsAssertTest         # single test class
./mvnw test -Dtest='LogsAssertTest#hasSize_*'   # single test method
./mvnw fmt:format                        # apply Google Java Format
./mvnw fmt:check                         # verify formatting, no writes
./mvnw package                           # + sources & javadoc jars
```

**Full local verification — this is exactly what CI runs:**

```bash
./mvnw --batch-mode verify fmt:check -P '!release'
```

The `-P '!release'` is **required** for `verify`. Without it Maven activates GPG signing and
Central publishing, which fail unless a GPG key and `settings-central.xml` are present.

Expected result:

```
Tests run: <N>, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

Run `./mvnw test` **and** `./mvnw fmt:check` before every commit — CI fails on format violations.
Don't hardcode the test count in docs or commit messages; it drifts every time coverage grows.

### Two non-obvious build behaviours

- **Surefire injects `java.util.logging.manager=org.jboss.logmanager.LogManager`.** Tests only
  pass under the JBoss LogManager. If you run tests outside Maven (IDE, bare `java`), set this
  system property or capture silently fails.
- **Javadoc runs with `doclint=all,-missing`.** Malformed `@link`/`@param` tags **break the
  build** at `package`/`verify`, not just warn. Missing docs are tolerated; broken syntax is not.

---

## Package layout

```
src/main/java/io/github/logassert/
│
├── core/                   Pure-Java API — no framework dependencies
│   ├── LogCaptor.java      interface, extends AutoCloseable
│   ├── LogEntry.java       record — level, loggerName, formattedMessage, throwable, MDC
│   └── ThrowableInfo.java  record — immutable Throwable snapshot (className, message, cause)
│
├── assertj/                The public assertion DSL — main user entrypoint
│   ├── LogCaptorAssertions.java  static assertThat(LogCaptor) / assertThat(List<LogEntry>)
│   ├── LogsAssert.java           collection-level: filters (atLevel, atLevelAtLeast,
│   │                             fromLogger, containingMessage, withMdcEntry) + hasSize/
│   │                             isEmpty/isNotEmpty + narrowing single()/first()/last()
│   └── LogEntryAssert.java       single-entry: hasFormattedMessage*, hasRawTemplate,
│                                 hasLevel, hasLoggerName, hasMdcEntry, hasThrowable*
│
├── jboss/                  JBoss Log Manager adapter
│   ├── LogCaptorHandler.java   JUL Handler — LogRecord → LogEntry, feeds LogCaptorStore
│   ├── LogCaptorImpl.java      install/uninstall handler on root logger, delegate to store
│   └── LogCaptorStore.java     ring-buffer (ConcurrentLinkedDeque + AtomicInteger, cap 10_000)
│
└── junit5/                 JUnit 5 extension + annotations
    ├── LogCaptorExtension.java  BeforeAll/AfterAll/BeforeEach/AfterEach/TestWatcher
    ├── InjectLogCaptor.java     field injection annotation
    ├── EchoLogs.java            re-attach console handlers for one test
    ├── FailOnUncheckedError.java  fail if ERROR entries remain after test
    ├── PrintLogsOnFailure.java    dump captured logs to stderr on failure
    └── LogCaptorConfigurationException
```

`assertj/` depends on `core/`. Keep `core/`, `jboss/`, and `junit5/` decoupled — cross-package
coupling between those three is a review reject (see `REVIEW.md`).

---

## Extension lifecycle quirks

Facts that are easy to break and expensive to rediscover:

- **`@ExtendWith(LogCaptorExtension.class)` is fine for plain JUnit 5, but Quarkus needs
  `@RegisterExtension static LogCaptorExtension ext = LogCaptorExtension.create();`** — Quarkus
  re-initialises the log manager, so the extension must be installed via a static field. The
  `create()` factory exists solely to enable this. `beforeAll` emits a
  `LogCaptorConfigurationException` telling the user to switch when installation fails.
- **The self-test probe is load-bearing.** `beforeAll` logs `__log_assert_self_test__` at SEVERE
  and asserts it round-trips through the store. It is the only proof the handler is actually
  attached. Never remove it.
- **Console handlers are detached, not silenced.** `beforeAll` removes every root
  `StreamHandler`/`ConsoleHandler` and re-attaches them in `afterAll`. `@EchoLogs` re-attaches
  for a single test. Any new lifecycle code must preserve the remove/re-attach pairing in a
  `try/finally` — leaking a detached handler silences the user's whole suite.
- **Field injection uses `setAccessible(true)` guarded against `InaccessibleObjectException`.**
  Keep that guard; it is what makes the library survive strong module encapsulation.
- **Concurrent execution warns, never fails.** If `@Execution(CONCURRENT)` is detected the
  extension prints to `System.err` and continues. Entry isolation is explicitly not guaranteed.

---

## Non-negotiable constraints

| # | Invariant |
|---|-----------|
| 1 | **No network I/O.** No HTTP, DNS, or socket of any kind — ever, for any reason. |
| 2 | **No file-system writes** outside what JBoss Log Manager itself does. |
| 3 | **No `Runtime.exec()` / `ProcessBuilder`** anywhere in `src/main/`. |
| 4 | **No `System.exit()`, `Runtime.halt()`, `Thread.stop()`** — never kill the test runner. |
| 5 | **No hardcoded secrets** in source or git. |
| 6 | **No SNAPSHOT dependencies** in released artifacts (`requireReleaseDeps` enforces at release). |
| 7 | **`LogCaptorStore` thread-safety**: `append`, `snapshot`, and `clear` are all `synchronized`. Change the concurrency model only by updating all three together. |
| 8 | **Every public API method needs a Javadoc comment.** |
| 9 | **`settings-central.xml` must never be committed.** It holds a Central Portal token; it is gitignored — keep it that way. |
| 10 | **No new static mutable state.** Store state is instance-scoped; keep it that way. |
| 11 | **Never write to `System.out` in production code.** `System.err` is allowed only for the two documented cases: the concurrent-execution warning and `@PrintLogsOnFailure`. |
| 12 | **Never silently swallow exceptions** — propagate as `LogCaptorConfigurationException` with a diagnostic message. |

Do not add any dependency that is not `optional` or `test` scope without explicit approval.
`slf4j-api` is the only hard runtime dependency; assertj, junit-jupiter-api, and jboss-logmanager
are `<optional>true</optional>` because users supply them. There is no Quarkus dependency:
Quarkus users bring their own `quarkus-junit` (`quarkus-junit5` before 3.31).

---

## Testing rules

- Every public method on `LogCaptor`, `LogsAssert`, and `LogEntryAssert` needs at least one test.
- Every error path (bad input, misconfiguration) needs a test asserting the exact exception type
  and a message substring.
- Tests live in mirror packages under `src/test/java/`.
- `LogCaptorExtensionTest` drives the extension through the **JUnit Platform Launcher** with
  nested inner test classes. Its reported Surefire count (12) is lower than its `@Test` count —
  that is expected, the inner classes run inside launcher invocations. Use this pattern for any
  test that verifies the extension's own lifecycle.
- Never mock `LogCaptorStore`, `LogCaptorHandler`, or `LogCaptorImpl` — instantiate them directly.
- Never add test-only methods or fields to production classes.

---

## Code style

- **Google Java Format** via `com.spotify.fmt:fmt-maven-plugin`. Run `./mvnw fmt:format` before committing.
- Java 21 — `switch` expressions, records, `var` where they improve clarity.
- No Lombok, no code generation beyond the JDK.
- Prefer `List.copyOf()` over `Collections.unmodifiableList()`.
- Prefer `Optional` in return positions over `null` — except inside `LogCaptorStore` internals
  for performance.
- Every `synchronized` method must document in Javadoc *why* synchronization is needed.
- Tag new public API with `@since`.

---

## Git & release workflow

- Branch from `main`, prefix `feat/`, `fix/`, `chore/`, `docs/`. Never force-push `main`.
- Conventional Commits: `type(scope): description` (e.g. `feat(assertj): add atLevelAtLeast`).
- CI (`.github/workflows/ci.yml`) runs on push and PR to `main`, Java 21 only.

**Do not hand-edit `<version>` in `pom.xml` and do not create release tags manually.**
The version is a `-SNAPSHOT` managed by `maven-release-plugin`, which bumps versions, tags
`v@{project.version}`, and pushes. Releases are:

```bash
./mvnw release:prepare -s settings-central.xml   # verify + fmt:check, tag, bump, push
./mvnw release:perform -s settings-central.xml   # GPG sign + publish to Central Portal
```

`autoPublish` is `false` — the Central Portal deployment must be released manually in the UI.
Full detail in `RELEASING.md`.

---

## Related files

- `REVIEW.md` — the review rubric applied to changes here (architecture, logic, naming, tests, errors).
- `CONTRIBUTING.md` — contributor-facing version of the build/style rules.
- `RELEASING.md` — full release runbook, GPG key management, rollback.
