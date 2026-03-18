# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is the **Volcengine SDK for Java** — a client-side Java library for ByteDance's Volcengine cloud platform (30+ services: VOD, Live, ImageX, IAM, SMS, MaaS, VikingDB, etc.). It is **not** a server application; it makes HTTP API calls to remote Volcengine endpoints.

### Build system

- **Maven** (`pom.xml` in `volc-sdk-java/`). No Maven wrapper is included; Maven must be installed system-wide.
- **JDK 8** is required. The project sets `maven.compiler.source=1.8` / `maven.compiler.target=1.8`. On JDK 9+, `javax.annotation.Generated` is missing, causing compilation failures. Use `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64` for all Maven/Java commands.

### Key commands

All commands run from `/workspace/volc-sdk-java/`:

| Task | Command |
|------|---------|
| Compile | `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 mvn compile -DskipTests -Dgpg.skip=true` |
| Install to local repo | `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 mvn install -DskipTests -Dgpg.skip=true` |
| Run a specific test | `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 mvn test -DskipTests=false -Dgpg.skip=true -Dtest=<TestClassName>` |
| Run all tests | `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64 mvn test -DskipTests=false -Dgpg.skip=true` |

### Important gotchas

- **`-Dgpg.skip=true`** must be passed to every `mvn` invocation; the POM configures the `maven-gpg-plugin` for release signing, which fails without GPG keys.
- **`<skipTests>true</skipTests>`** is set in the POM by default. Override with `-DskipTests=false` when you want to run tests.
- **All tests are integration tests** that call live Volcengine API endpoints. They require valid `VOLC_ACCESSKEY` and `VOLC_SECRETKEY` environment variables (or `~/.volc/config`). Without credentials, tests that catch exceptions internally will still pass, but tests that assert on API responses will fail.
- The `example/` directory is a **separate Maven project** depending on the published SDK artifact from Maven Central (not a local module reference). Build it separately if needed.
- The `android-example/` directory uses Gradle and targets Android; it is not part of the standard development workflow.
- There is **no linter** configured in this project. The closest equivalent is `mvn compile` which validates Java compilation.
