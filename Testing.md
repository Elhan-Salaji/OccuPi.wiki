# Testing

The backend is built test-first. Tests cover the happy path, the boundaries, and the failure cases, and they run on every push. This page describes the levels, the tools, and how to run them.

## Approach

Tests are written alongside the feature, often before the implementation. The aim is behaviour, not a coverage percentage: each feature gets unit tests for its logic, slice tests for its web and persistence edges, and an integration test where a mock would hide a real bug.

The team chose not to add a coverage tool. A real InfluxDB integration test caught a time-conversion bug that mocked unit tests had passed over, which is the kind of gap a coverage number would not have shown. Discipline per feature plus the CI gate does the job instead.

## Levels

| Level | What it checks | Example |
| :--- | :--- | :--- |
| Unit | One class, dependencies mocked | `RoomServiceImplTest`, `KeycloakRealmRoleConverterTest`, `InfluxTimeTest` |
| Web slice | A controller with the Spring MVC layer (`@WebMvcTest`) | `RoomControllerTest`, `OccupancyProviderControllerTest`, `AuthControllerTest` |
| Persistence slice | A JPA repository against H2 (`@DataJpaTest`) | `RoomRepositoryTest` |
| Security rules | Auth enforcement, including `403` for non-admins | `SecurityConfigTest` |
| Integration | The real protocol or a real database | `ReceiverIntegrationTest` (live STOMP), `OccupancyInfluxIntegrationTest` (Testcontainers InfluxDB 3) |
| Context | The application context loads | `AppApplicationTests` |

## Tools

- **JUnit 5** as the test framework.
- **Mockito** for mocking collaborators in unit tests.
- **Spring Boot test slices.** `@WebMvcTest` for controllers, `@DataJpaTest` for repositories. In Spring Boot 4 these slices moved into their own modules, so the build pulls `spring-boot-starter-data-jpa-test` and the web MVC test starter.
- **H2** in PostgreSQL-compatibility mode backs the JPA slice tests, configured through `application-test.yaml`.
- **Testcontainers** spins up a real InfluxDB 3 for the read-path integration test, so the actual query and time handling are exercised, not a stub.
- **spring-security-test** drives the authenticated and unauthenticated cases.
- Full Spring Boot tests mock the `InfluxDBClient` with `@MockitoBean` so they do not need a live database.

## Running the tests

```bash
cd backend
./mvnw test
```

The suite runs without Docker for everything except the Testcontainers integration test, which skips when no Docker host is present.

On a Colima Docker host, Testcontainers needs a few environment hints:

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
export TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE=/var/run/docker.sock
export JAVA_TOOL_OPTIONS=-Dapi.version=1.44
```

On standard CI Docker it runs without extra configuration.

## In CI

- **Backend CI** runs `./mvnw test` on every push and pull request that touches `backend/`, on `develop` and `main`, and uploads the Surefire reports. A failing test blocks the merge.
- **Frontend CI** runs `npm run lint` and `npm run build` on every change to `frontend/`. A lint error or a type error fails the build.

See [CI/CD](CI-CD) for the full pipeline.

## Known test gaps

These are tracked rather than hidden:

- The forecast service test mocks the InfluxDB client, so the real query and window logic is not covered by an integration test (the same gap class that the occupancy bug came from).
- The metrics pipeline has unit tests but no integration test against a real InfluxDB.
- The STOMP converter returns `null` on malformed JSON and the message is dropped without a log line, which makes a bad payload hard to diagnose.

They appear on [Roadmap & Known Issues](Roadmap-and-Known-Issues).
