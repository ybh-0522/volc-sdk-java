# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is the **Volcengine Java SDK** (`volc-sdk-java`) — a client library for calling 35+ Volcengine cloud service APIs. It is a library, **not** a runnable application. The main Maven project is in `volc-sdk-java/`.

### Build

- **Java 8 is required.** The project targets `source/target = 1.8` and uses `javax.annotation.Generated` which was removed in Java 9+. The VM has OpenJDK 8 installed at `/usr/lib/jvm/java-8-openjdk-amd64`. `JAVA_HOME` is set in `~/.bashrc`.
- **Maven** (`mvn`) is the build tool. No Maven wrapper (`mvnw`) is present.
- Build: `mvn compile -DskipTests -Dgpg.skip=true` (in `volc-sdk-java/`)
- Package JAR: `mvn package -DskipTests -Dgpg.skip=true`
- Always pass `-Dgpg.skip=true` to skip GPG signing (only needed for Maven Central publishing).

### Tests

- All tests are **integration tests** that call remote Volcengine cloud APIs — there are no unit tests with mocks.
- Tests are skipped by default (`<skipTests>true</skipTests>` in `pom.xml`).
- To run tests: `mvn test -DskipTests=false -Dgpg.skip=true` — requires `VOLC_ACCESSKEY` and `VOLC_SECRETKEY` environment variables (or per-test `AK`/`SK` env vars).
- You can run a single test class: `mvn test -DskipTests=false -Dgpg.skip=true -Dtest="fully.qualified.ClassName"`

### Lint

There is no dedicated linter configured. Maven compilation with `-Xlint` can be used for basic checks. The compiler plugin version is 2.5.1.

### Key gotchas

- The `example/` and `android-example/` directories are separate projects (not submodules) that depend on the published SDK from Maven Central, not the local build. They are not part of the main build.
- The `central-publishing-maven-plugin` and `maven-gpg-plugin` in `pom.xml` are for release publishing; skip them during local dev with `-Dgpg.skip=true`.
