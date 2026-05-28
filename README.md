# Valkeyry Ecosystem

> Multi-module reactive iPaaS platform built on **Spring Boot 3.3.5 + Java 21 + WebFlux + R2DBC**, plus a build-tool plugin suite (Maven Mojo + Gradle Task) and a React 18 Admin Console.

Repository: `CherryGamez/valkeyry-ecosystem` · Branch: `valkeyry-ecosystem`

---

## 1. What's in the box

```
valkeyry-ecosystem/                 ← Reactor parent (groupId: io.valkeyry, packaging: pom)
├── valkeyry-config-plugin/         ← Aggregator (pom packaging)
│   ├── plugin-core/                ← Shared core (jar, no Spring)
│   ├── maven-plugin/               ← Maven Mojo  →  goal: valkeyry-config:push
│   └── gradle-plugin/              ← Gradle plugin
├── valkeyry-ipaas/                 ← Reactive messaging engine (Spring Boot, runnable jar)
│   ├── frontend/                   ← React 18/19 Admin Console (CRA + craco + Tailwind)
│   ├── load-tests/                 ← Gatling 3.13.4 simulations
│   └── local-dev/                  ← docker-compose stack (Postgres, Valkey, RabbitMQ, Kafka, …)
└── valkeyry-config/                ← Headless schema registry (Spring Boot, runnable jar)
```

**Reactor build order** (already encoded in the parent pom):

```
plugin-core → maven-plugin → gradle-plugin → valkeyry-ipaas → valkeyry-config
```

`plugin-core` is a `test`-scope dependency of `valkeyry-config`'s integration suite, which is why it builds first.

| Module | Artifact | Packaging | Runnable? |
|---|---|---|---|
| Reactor parent | `io.valkeyry:valkeyry-ecosystem-parent:1.0.0-SNAPSHOT` | `pom` | — |
| Plugin aggregator | `io.valkeyry:valkeyry-config-plugin:1.0.0-SNAPSHOT` | `pom` | — |
| Plugin core | `io.valkeyry:valkeyry-config-plugin-core:1.0.0-SNAPSHOT` | `jar` | library |
| Maven plugin | `io.valkeyry:valkeyry-config-maven-plugin:1.0.0-SNAPSHOT` | `maven-plugin` | `mvn valkeyry-config:push` |
| Gradle plugin | `io.valkeyry:valkeyry-config-gradle-plugin:1.0.0-SNAPSHOT` | `jar` | Gradle task `valkeyryConfigPush` |
| iPaaS engine | `io.valkeyry:valkeyry-ipaas:1.0.0-SNAPSHOT` | `jar` (Spring Boot fat jar) | yes — port **8080** |
| Schema registry | `io.valkeyry:valkeyry-config:1.0.0-SNAPSHOT` | `jar` (Spring Boot fat jar) | yes — port **8081** (configurable) |
| Load tests | `io.valkeyry:valkeyry-load-tests:1.0.0-SNAPSHOT` | `jar` (Gatling) | `mvn gatling:test` |

---

## 2. Prerequisites

| Tool | Minimum version | Why |
|---|---|---|
| **JDK 21** (Temurin recommended) | 21 | `<release>21</release>` is enforced by `maven-compiler-plugin` |
| **Maven** | **3.9.0+** | Required by `valkeyry-config-maven-plugin` `<prerequisites>` |
| **Docker** | 20+ | Testcontainers integration tests + `local-dev` stack |
| **Node.js + Yarn** | Node 20+, Yarn 1.22+ | Only for the React Admin Console |

Verify:

```bash
java -version     # must print 21.x
mvn -version      # must report Java 21 + Maven 3.9+
docker info       # daemon must be running for `mvn verify`
```

---

## 3. Maven commands — cheat sheet

> All commands below assume you are at the **reactor root** (`valkeyry-ecosystem/`), i.e. the directory that contains the parent `pom.xml` with `<packaging>pom</packaging>` and 3 `<modules>`.

### 3.1 Compile everything (no tests)

```bash
mvn -DskipTests clean compile
```

Compiles all 6 leaf modules in reactor order. Use this for a fast "does the code build?" check.

### 3.2 Full package (skip tests) — produces runnable fat jars

```bash
mvn -DskipTests clean package
```

After success you'll have:

```
valkeyry-ipaas/target/valkeyry-ipaas-1.0.0-SNAPSHOT.jar           ← Spring Boot fat jar
valkeyry-config/target/valkeyry-config-1.0.0-SNAPSHOT.jar         ← Spring Boot fat jar
valkeyry-config-plugin/plugin-core/target/*.jar
valkeyry-config-plugin/maven-plugin/target/*.jar                  ← Maven plugin jar (installable)
valkeyry-config-plugin/gradle-plugin/target/*.jar
```

### 3.3 Install plugins into your local `~/.m2` (required to use `valkeyry-config:push`)

```bash
mvn -DskipTests clean install
```

This installs every module — most importantly the `valkeyry-config-maven-plugin` — into `~/.m2/repository`, so any other Maven project on your machine can declare it.

### 3.4 Run unit tests only (fast, no Docker)

```bash
mvn test
```

Runs Surefire across all modules. ~53 unit tests total across `plugin-core`, `valkeyry-ipaas`, and `valkeyry-config`.

### 3.5 Run unit + integration tests (Testcontainers — **Docker daemon must be running**)

```bash
mvn verify
```

Spins up Postgres, Valkey/Redis, RabbitMQ, Kafka, and Vault containers via Testcontainers for the integration suites.

### 3.6 Build a single module (and its dependencies)

```bash
# Only valkeyry-ipaas, plus anything it needs from the reactor
mvn -pl valkeyry-ipaas -am -DskipTests clean package

# Only valkeyry-config
mvn -pl valkeyry-config -am -DskipTests clean package

# Only the plugin suite
mvn -pl valkeyry-config-plugin -am -DskipTests clean install
```

Flags:
- `-pl` (`--projects`) → target a specific module
- `-am` (`--also-make`) → build its upstream reactor dependencies too

### 3.7 Skip a specific module from the reactor

```bash
mvn -pl '!valkeyry-config-plugin/gradle-plugin' -DskipTests clean package
```

### 3.8 Run the Spring Boot apps directly via Maven (no jar needed)

```bash
# iPaaS engine (port 8080) — disable security for a quick local smoke test
ALLOW_ANONYMOUS=true mvn -pl valkeyry-ipaas -am spring-boot:run

# Schema registry (port configured in its application.yml)
mvn -pl valkeyry-config -am spring-boot:run
```

### 3.9 Run after `package` — production-style

```bash
java -jar valkeyry-ipaas/target/valkeyry-ipaas-1.0.0-SNAPSHOT.jar
java -jar valkeyry-config/target/valkeyry-config-1.0.0-SNAPSHOT.jar
```

For local dev without OIDC/RBAC:

```bash
ALLOW_ANONYMOUS=true \
java -jar valkeyry-ipaas/target/valkeyry-ipaas-1.0.0-SNAPSHOT.jar
```

Smoke test:

```bash
curl -s http://localhost:8080/actuator/health
# {"status":"UP"}
```

### 3.10 Use the published Maven plugin in a downstream project

After `mvn install` (§3.3), in any other project's `pom.xml`:

```xml
<plugin>
  <groupId>io.valkeyry</groupId>
  <artifactId>valkeyry-config-maven-plugin</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <executions>
    <execution>
      <phase>deploy</phase>
      <goals><goal>push</goal></goals>
    </execution>
  </executions>
</plugin>
```

Then run:

```bash
mvn valkeyry-config:push     # parses valkeyry-config.yaml, ingests into the registry
mvn deploy                   # also triggers push (bound to deploy phase)
```

### 3.11 Run Gatling load tests

The `load-tests` module is **standalone** (not in the reactor — it has its own `groupId`/`artifactId`). Build the iPaaS engine first and have it running on `http://localhost:8080`, then:

```bash
# Run all simulations
mvn -f valkeyry-ipaas/load-tests/pom.xml clean gatling:test

# Run one simulation by class
mvn -f valkeyry-ipaas/load-tests/pom.xml gatling:test \
    -Dgatling.simulationClass=io.valkeyry.loadtests.PublishSimulation

# Point at a non-default URL
mvn -f valkeyry-ipaas/load-tests/pom.xml gatling:test \
    -Dipaas.base-url=http://staging.example.com
```

HTML reports land under `valkeyry-ipaas/load-tests/target/gatling/`.

### 3.12 Useful build flags

```bash
mvn -T 1C clean package -DskipTests        # parallel build, 1 thread per core
mvn dependency:tree -pl valkeyry-ipaas     # inspect resolved deps
mvn versions:display-dependency-updates    # list outdated deps
mvn -o clean package                       # offline build (uses cached ~/.m2)
mvn -X clean package                       # debug logging
```

---

## 4. End-to-end local stack (compose + Spring + React)

### Step 1 — Boot infra dependencies

```bash
cd valkeyry-ipaas/local-dev
docker compose up -d
./bootstrap-vault.sh        # injects dummy S3 creds into Vault dev
```

Brings up: Postgres 16, Valkey 8, RabbitMQ, Kafka, ActiveMQ, MinIO, Vault dev, Prometheus, Grafana, Tempo, Ollama, AI-Bridge. See `LOCAL_SETUP.md` for the full port/credential matrix.

Optional Keycloak for OIDC validation:

```bash
docker compose --profile auth up -d keycloak
```

### Step 2 — Build & run the iPaaS engine

```bash
cd ../..                                                   # back to reactor root
mvn -pl valkeyry-ipaas -am -DskipTests clean package
ALLOW_ANONYMOUS=true \
java -jar valkeyry-ipaas/target/valkeyry-ipaas-1.0.0-SNAPSHOT.jar
```

Backend is now on **http://localhost:8080** · OpenAPI at `/v3/api-docs` · Swagger UI at `/swagger-ui.html`.

### Step 3 — Run the schema registry (optional, separate terminal)

```bash
mvn -pl valkeyry-config -am -DskipTests clean package
java -jar valkeyry-config/target/valkeyry-config-1.0.0-SNAPSHOT.jar
```

### Step 4 — Run the React Admin Console

```bash
cd valkeyry-ipaas/frontend
yarn install
yarn start                  # http://localhost:3000
```

Default local logins (LDAP-mock): `admin/admin` (ADMIN role), `operator/operator` (OPERATOR role).

### Step 5 — Tear down

```bash
cd valkeyry-ipaas/local-dev
docker compose down -v
```

---

## 5. Testing

| Goal | Command | Needs Docker? |
|---|---|---|
| Unit tests only (fastest) | `mvn test` | No |
| Single module unit tests | `mvn -pl valkeyry-ipaas test` | No |
| Integration tests (Testcontainers) | `mvn verify` | **Yes** |
| Integration tests, single module | `mvn -pl valkeyry-config -am verify` | **Yes** |
| Run a single test class | `mvn -pl valkeyry-ipaas test -Dtest=PublishControllerTest` | depends |
| Run a single test method | `mvn -pl valkeyry-ipaas test -Dtest=PublishControllerTest#publishesSuccessfully` | depends |
| Gatling load tests | `mvn -f valkeyry-ipaas/load-tests/pom.xml gatling:test` | No (but iPaaS must be running) |
| Skip tests during build | append `-DskipTests` (skips run) or `-Dmaven.test.skip=true` (skips compile too) | — |

Surefire is used for unit tests; **Failsafe** runs in the `integration-test`/`verify` phases for `*IT.java` classes.

---

## 6. Container images

Each Spring Boot module ships a `Dockerfile`:

```bash
# Build iPaaS image
docker build -t valkeyry-ipaas:local valkeyry-ipaas/

# Build schema-registry image
docker build -t valkeyry-config:local valkeyry-config/
```

Kubernetes manifests and Helm charts live in `deploy/k8s/` and `deploy/helm/` respectively.

---

## 7. Troubleshooting

| Symptom | Fix |
|---|---|
| `mvn -version` shows Java < 21 | Set `JAVA_HOME` to a JDK 21 install; re-open shell |
| `Plugin requires Maven version 3.9.0` | Upgrade Maven (`brew upgrade maven` / `winget upgrade Apache.Maven`) |
| `Cannot find symbol` errors in IDE only | Enable annotation processing for **Lombok** in your IDE |
| `mvn verify` hangs / fails pulling images | Ensure Docker is running and has internet; `docker pull postgres:16` to warm cache |
| `401 Unauthorized` from `/api/v1/...` | Start the iPaaS jar with `ALLOW_ANONYMOUS=true`, or configure OIDC / LDAP |
| `mvn valkeyry-config:push` "plugin not found" | Run `mvn install` at reactor root first so the plugin is in `~/.m2` |
| Gatling reports "Connection refused" | Start `valkeyry-ipaas` on `localhost:8080` before `gatling:test` |
| Port 8080/5432/6379 already in use | Stop the conflicting service or edit `local-dev/docker-compose.yaml` |

For deeper local instructions, environment variables, and per-feature walkthroughs, see [`LOCAL_SETUP.md`](LOCAL_SETUP.md) and (on Windows) [`WINDOWS_GUIDE.md`](WINDOWS_GUIDE.md).

---

## 8. Quick-reference: most common commands

```bash
# Day-to-day dev loop
mvn -DskipTests clean package                                          # build all jars
ALLOW_ANONYMOUS=true java -jar valkeyry-ipaas/target/valkeyry-ipaas-1.0.0-SNAPSHOT.jar

# Run tests
mvn test                                                               # unit only
mvn verify                                                              # + integration (needs Docker)

# Work on one module
mvn -pl valkeyry-config -am -DskipTests clean package
mvn -pl valkeyry-config -am spring-boot:run

# Install plugins so downstream projects can use mvn valkeyry-config:push
mvn -DskipTests clean install

# Load tests
mvn -f valkeyry-ipaas/load-tests/pom.xml gatling:test
```

---

**License:** Apache License 2.0
