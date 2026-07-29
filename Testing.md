# Testing

The backend is built test-first, and the Python parts have their own suites. Tests cover the happy path, the boundaries, and the failure cases, and they run on every push. This page describes the levels, the tools, and how to run them.

## Approach

Tests are written alongside the feature, often before the implementation. The aim is behaviour, not a coverage percentage: each feature gets unit tests for its logic, slice tests for its web and persistence edges, and an integration test where a mock would hide a real bug.

The team chose not to add a coverage tool. A real InfluxDB integration test caught a time-conversion bug that mocked unit tests had passed over, which is the kind of gap a coverage number would not have shown. Discipline per feature plus the CI gate does the job instead. A coverage percentage measures how much code a test touched; the properties below measure whether the test is worth keeping, which is the harder question.

## F.I.R.S.T.

The backend suite is written against the F.I.R.S.T. properties. Where they cost something, the cost is named.

**Fast.** The full suite is 268 tests across 47 classes. Everything except the InfluxDB integration tests runs without Docker in about ten seconds, because unit tests mock their collaborators (`@ExtendWith(MockitoExtension.class)` in 23 classes, 50 `@Mock` fields) and the persistence slices hit in-memory H2 rather than a server. The Testcontainers tests are the expensive part and take the backend CI job to roughly a minute and a half. That is the deliberate trade: four read-path tests pay real startup cost because a stubbed InfluxDB had already hidden a bug from us.

**Isolated.** No test depends on another, and none depends on order. H2 runs with `ddl-auto: create-drop`, so each Spring context starts on an empty schema; `@DataJpaTest` rolls its transaction back; and 21 `@BeforeEach` methods build the fixtures each test needs instead of sharing a prepared dataset. Each Testcontainers class gets its own InfluxDB container.

**Repeatable.** The suite does not care whose machine it runs on. H2 is in-memory, Testcontainers pins `influxdb:3.9.3-core` rather than following a floating tag, and `application-test.yaml` disables the InfluxDB last-cache so that a developer's running local stack cannot leak into a test or get modified by one. Where Docker is genuinely absent, `@Testcontainers(disabledWithoutDocker = true)` skips those classes instead of failing, and CI runs them with zero skipped.

**Self-validating.** Every test asserts; none asks a human to read a log. 299 `@DisplayName` annotations mean a failure report names the broken behaviour ("unresolved device: no write, no broadcast, dropped point is counted") rather than a method signature. CI turns the result into a merge gate.

**Timely.** Tests are written with the feature, often before it. The sensor registry is the clearest case: `SensorRegistryIngestIntegrationTest` encodes the claim, override, and unresolved cases that the design was created to handle, and it existed while that design was still moving.

## Backend levels

| Level | What it checks | Example |
| :--- | :--- | :--- |
| Unit | One class, dependencies mocked | `RoomServiceImplTest`, `SensorRegistryServiceImplTest`, `KeycloakRealmRoleConverterTest`, `InfluxTimeTest` |
| Web slice | A controller with the Spring MVC layer (`@WebMvcTest`) | `RoomControllerTest`, `SensorControllerTest`, `ChartControllerTest`, `AuthControllerTest` |
| Validation | Rejecting bad parameters at the controller edge | `RoomControllerValidationTest`, `SensorControllerValidationTest`, `ForecastControllerValidationTest` |
| Method security | `@PreAuthorize` enforcement per endpoint | `RoomControllerMethodSecurityTest`, `SensorControllerMethodSecurityTest`, `MetricsProviderControllerMethodSecurityTest` |
| Persistence slice | A JPA repository against H2 (`@DataJpaTest`) | `RoomRepositoryTest`, `SensorRepositoryTest` |
| Security rules | URL-level auth enforcement, including `403` for non-admins | `SecurityConfigTest` |
| Configuration | CORS defaults and overrides, cache behaviour | `CorsConfigTest`, `CorsConfigOverrideTest`, `ChartReadCacheTest` |
| Integration | The real protocol or a real database | `ReceiverIntegrationTest` (live STOMP), `OccupancyInfluxIntegrationTest`, `ChartHistoryInfluxIntegrationTest`, `ForecastInfluxIntegrationTest`, `LastCacheInfluxIntegrationTest`, `SensorRegistryIngestIntegrationTest`, `RoomSeederIntegrationTest` (Testcontainers) |
| Context | The application context loads | `AppApplicationTests` |

The registry work added the tests that matter most for the failure it was built to prevent: `SensorRegistryIngestIntegrationTest` drives a claim, an override, and an unresolved device through the real ingestion path.

## Backend tools

- **JUnit 5** as the test framework.
- **Mockito** for mocking collaborators in unit tests.
- **Spring Boot test slices.** `@WebMvcTest` for controllers, `@DataJpaTest` for repositories. In Spring Boot 4 these slices moved into their own modules, so the build pulls `spring-boot-starter-data-jpa-test` and the web MVC test starter.
- **H2** in PostgreSQL-compatibility mode backs the JPA slice tests, configured through `application-test.yaml`.
- **Testcontainers** spins up a real InfluxDB 3 for the read-path integration tests, so the actual query and time handling are exercised, not a stub.
- **spring-security-test** drives the authenticated and unauthenticated cases.
- Full Spring Boot tests mock the `InfluxDBClient` with `@MockitoBean` so they do not need a live database.

## Python tests

Two suites, both run by the Python CI workflow.

| Suite | Location | Covers |
| :--- | :--- | :--- |
| Pi sender | `raspberry/tests/` | `config.validate()` fail-fast on a missing `ROOM_ID`/`SENSOR_ID`, no silent identity defaults, and the payload mapping in `sender/processor.py` |
| Mock fleet | `docker/local/mock/tests/` | `MOCK_ROOMS` parsing (charset, capacity, duplicates), per-Pi identity in the payload, the occupancy walk staying in bounds, and the demo sender's health profiles and drop counters |

The Pi suite exists because a Pi that starts with a default id feeds a phantom room, which is exactly the trap the sensor registry was built to catch. The mock suite exists because the local stack's first impression depends on it.

## Running the tests

```bash
cd backend
./mvnw test
```

The suite runs without Docker for everything except the Testcontainers integration tests, which skip when no Docker host is present.

On a Colima Docker host, Testcontainers needs a few environment hints:

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
export TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE=/var/run/docker.sock
export JAVA_TOOL_OPTIONS=-Dapi.version=1.44
```

On standard CI Docker it runs without extra configuration.

```bash
cd raspberry
pip install -r requirements-dev.txt
python -m pytest

cd ../docker/local/mock
pip install -r requirements.txt pytest
python -m pytest
```

Frontend checks:

```bash
cd frontend
npm run lint
npm run build
```

## In CI

- **Backend CI** runs `./mvnw test` on every push and pull request that touches `backend/`, on `develop` and `main`, and uploads the Surefire reports.
- **Frontend CI** runs `npm run lint` and `npm run build` on every change to `frontend/`. A lint error or a type error fails the build.
- **Python CI** runs both pytest suites on every change to `raspberry/` or `docker/local/mock/`.

A failing job blocks the merge. See [CI/CD](CI-CD) for the full pipeline.

## Known test gaps

These are tracked rather than hidden:

- The frontend has no automated tests beyond lint and the type check that `npm run build` performs.
- The metrics pipeline has unit and slice tests but no Testcontainers integration test against a real InfluxDB, unlike occupancy, chart, and forecast.
- The STOMP converter returns `null` on malformed JSON and the message is dropped without a log line, which makes a bad payload hard to diagnose.

They appear on [Roadmap & Known Issues](Roadmap-and-Known-Issues).
