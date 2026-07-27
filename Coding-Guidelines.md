# Coding Guidelines

How OccuPi code is written: the SOLID principles as they show up in this codebase, the naming and comment habits the team keeps, and the tooling that enforces the rest. Examples point at real classes, not generic ones.

## SOLID in this codebase

### Single Responsibility

Each class does one job, and each feature package owns one slice of behaviour. In the `room` feature, `RoomController` handles HTTP, `RoomServiceImpl` holds the logic, and `RoomRepository` talks to PostgreSQL. A change to the validation rules touches the service; a change to the route touches the controller. Neither reaches the other.

The `sensor` feature splits the same way along two audiences: `SensorRegistryService` resolves a claim during ingestion, `SensorAdminService` serves the admin panel's corrections.

### Open/Closed

The code extends without editing what already works. Adding the `forecast` and `chart` features meant adding packages, not changing ingestion. Security behaviour switches by Spring profile: `SecurityConfig` (prod, JWT required) and `DevSecurityConfig` (dev, open) select the rules for an environment without either editing the other.

### Liskov Substitution

Services sit behind interfaces with a single implementation each: `RoomService` / `RoomServiceImpl`, `SensorRegistryService` / `SensorRegistryServiceImpl`, `ChartService` / `ChartServiceImpl`, `ForecastService` / `ForecastServiceImpl`, `SensorDataService` / `SensorDataServiceImpl`. Callers hold the interface. Spring injects the implementation, and a test injects a mock in its place. `RoomRepository` and `SensorRepository` extend a Spring Data interface, so the proxy Spring generates substitutes cleanly for the contract.

### Interface Segregation

Interfaces stay narrow. `RoomRepository` extends only the Spring Data interface it needs, so it never inherits methods the room feature would not call. DTOs expose the minimum: `OccupancyResponse` carries `roomId`, `count`, `confidence`, and `timestamp`, and nothing about the internal storage model or the sensor id.

### Dependency Inversion

Controllers and services depend on abstractions. `RoomController` depends on `RoomService`, not `RoomServiceImpl`. Configuration arrives the same way: the backend reads the Keycloak JWKS URI and the InfluxDB connection from injected properties, so the high-level code never names a concrete URL or constructs a client. Spring's dependency injection wires the concrete types at startup.

## Package structure

Packages cut by domain, not by technical layer. A feature package holds its ingestion, its persistence, and its read API together, so a new field in the Pi metrics touches one directory instead of three.

```
com.occupi
├── common/     InfluxTime, TimeSlots
├── config/     CORS, caching, WebSocket, InfluxDB client, global exception handler
├── security/   SecurityConfig, DevSecurityConfig, KeycloakRealmRoleConverter
└── feature/
    ├── authentication/  userinfo endpoint
    ├── chart/           history and week pattern
    ├── forecast/        occupancy prediction
    ├── metrics/         Pi health: ingestion, persistence, read API
    ├── occupancy/       counts: ingestion, persistence, read API
    ├── room/            room metadata CRUD and the seeder
    └── sensor/          the sensor registry
```

Cross-feature imports point at `config` and `common` only. The single edge between features is `chart` calling `RoomService` for capacities and the room list. The two documented exceptions, and the reasoning behind the cut, are in `backend/docs/decisions.md`.

Adding a feature means adding a package under `feature/`, not adding entries to three layer directories.

## Naming

Names say what a thing is. `KeycloakRealmRoleConverter` converts realm roles. `SensorRegistryService` resolves the registry. `InfluxTime.toInstant(...)` converts InfluxDB's nanosecond time to an `Instant`. A reader should not need the implementation to know what a class or method does from its name.

- Classes are nouns; methods are verbs.
- No abbreviations that the domain does not already use. `roomId`, not `rid`.
- Test classes mirror the class under test: `RoomServiceImplTest`, `SensorRegistryServiceImplTest`.
- Domain terms keep one meaning across layers. A *claim* is what the Pi reports, an *override* is the admin correction, and the *effective room* is what wins. Those three words mean the same thing in the ADR, the entity, the DTO, and the panel.

## Comments

The rule: never restate the code, always capture what the code cannot say.

A comment earns its place when it records intent or a non-obvious reason. Three examples from the codebase:

- `OccupancyResponse` documents that it stays decoupled from the internal `OccupancyData` on purpose, so nobody "simplifies" it by returning the entity.
- The InfluxDB time conversion notes that InfluxDB 3 returns `time` as `BigInteger` nanoseconds rather than an `Instant`, which is the exact bug that a comment now prevents from recurring.
- `config.py` on the Pi explains why `ROOM_ID` and `SENSOR_ID` have no defaults: the old silent defaults produced phantom rooms on a typo.

Skip comments that echo the line below them. If a comment is needed to explain what a variable holds, rename the variable first.

## Code documentation

Public types and methods carry Javadoc, written in English. The Javadoc states the contract a caller needs (parameters, return value, and the why) without making them read the body. The DTOs show the standard: each `record` documents every field. This doubles as the source for the generated OpenAPI docs.

## Configuration

No environment-dependent literal belongs in code. Every such value is an explicit `${ENV:local-default}` property, the defaults produce a working local setup, and deployments override through their `.env` ([ADR 0001](Architecture-Decision-Records#adr-0001-configuration-through-environment-variables)). Where two consumers need the same value, they share one property rather than each holding a copy: the CORS origins feed both the HTTP config and the WebSocket handshake from `occupi.cors.allowed-origins`.

## Tooling

- **Frontend:** ESLint runs in CI on every frontend change (`npm run lint`), with the TypeScript and React Hooks rule sets. `npm run build` type-checks with `tsc -b` before bundling. Either failure blocks the build.
- **Backend:** Lombok removes boilerplate (`@Data`, `@Builder`, constructors) so the domain types stay readable. The build compiles with Java 21.
- **Python:** the Pi sender and the mock fleet each carry a pytest suite that runs in CI.
- **All areas:** CI runs on every push and pull request, and a red pipeline blocks the merge. See [CI/CD](CI-CD) and [Testing](Testing).

## In short

| Principle | Where to see it |
| :--- | :--- |
| One job per class | `RoomController` / `RoomServiceImpl` / `RoomRepository` |
| Extend, do not edit | `chart` and `forecast` added as packages; dev/prod security profiles |
| Program to interfaces | every `*Service` / `*ServiceImpl` pair |
| Narrow contracts | `OccupancyResponse`, `RoomRepository` |
| Inject, do not construct | Spring DI across controllers and services |
| Comments add the why | `OccupancyResponse`, the InfluxDB time note, the Pi's missing defaults |
| Configuration outside code | `${ENV:default}` properties, one shared origin list |
