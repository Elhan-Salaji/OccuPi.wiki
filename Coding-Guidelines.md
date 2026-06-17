# Coding Guidelines

How OccuPi code is written: the SOLID principles as they show up in this codebase, the naming and comment habits the team keeps, and the tooling that enforces the rest. Examples point at real classes, not generic ones.

## SOLID in this codebase

### Single Responsibility

Each class does one job, and each feature package owns one slice of behaviour. In the `room` feature, `RoomController` handles HTTP, `RoomServiceImpl` holds the logic, and `RoomRepository` talks to PostgreSQL. A change to the validation rules touches the service; a change to the route touches the controller. Neither reaches the other.

### Open/Closed

The code extends without editing what already works. Adding the `forecast` feature meant adding a package, not changing `receiver` or `provider`. Security behaviour switches by Spring profile: `SecurityConfig` (prod, JWT required) and `DevSecurityConfig` (dev, open) select the rules for an environment without either editing the other.

### Liskov Substitution

Services sit behind interfaces with a single implementation each: `RoomService` / `RoomServiceImpl`, `OccupancyProviderService` / `OccupancyProviderServiceImpl`, `ForecastService` / `ForecastServiceImpl`, `SensorDataService` / `SensorDataServiceImpl`. Callers hold the interface. Spring injects the implementation, and a test injects a mock in its place. `RoomRepository` extends a Spring Data interface, so the proxy Spring generates substitutes cleanly for the contract.

### Interface Segregation

Interfaces stay narrow. `RoomRepository` extends only the Spring Data interface it needs, so it never inherits methods the room feature would not call. DTOs expose the minimum: `OccupancyResponse` carries `roomId`, `count`, `confidence`, and `timestamp`, and nothing about the internal storage model or the sensor id beyond what the UI uses.

### Dependency Inversion

Controllers and services depend on abstractions. `RoomController` depends on `RoomService`, not `RoomServiceImpl`. Configuration arrives the same way: the backend reads `KEYCLOAK_JWK_SET_URI` and the InfluxDB connection from injected properties, so the high-level code never names a concrete URL or client construction. Spring's dependency injection wires the concrete types at startup.

## Naming

Names say what a thing is. `KeycloakRealmRoleConverter` converts realm roles. `OccupancyProviderService` provides occupancy. `InfluxTime.toInstant(...)` converts InfluxDB's nanosecond time to an `Instant`. A reader should not need the implementation to know what a class or method does from its name.

- Classes are nouns; methods are verbs.
- No abbreviations that the domain does not already use. `roomId`, not `rid`.
- Test classes mirror the class under test: `RoomServiceImplTest`, `KeycloakRealmRoleConverterTest`.

## Comments

The rule: never restate the code, always capture what the code cannot say.

A comment earns its place when it records intent or a non-obvious reason. Two examples from the codebase:

- `OccupancyResponse` documents that it stays decoupled from the internal `OccupancyData` on purpose, so nobody "simplifies" it by returning the entity.
- The InfluxDB time conversion notes that InfluxDB 3 returns `time` as `BigInteger` nanoseconds rather than an `Instant`, which is the exact bug that a comment now prevents from recurring.

Skip comments that echo the line below them. If a comment is needed to explain what a variable holds, rename the variable first.

## Code documentation

Public types and methods carry Javadoc, written in English. The Javadoc states the contract a caller needs (parameters, return value, and the why) without making them read the body. The DTOs in the codebase show the standard: each `record` documents every field. This doubles as the source for generated API docs.

## Tooling

- **Frontend:** ESLint runs in CI on every frontend change (`npm run lint`), with the TypeScript and React Hooks rule sets. A lint failure blocks the build.
- **Backend:** Lombok removes boilerplate (`@Data`, `@Builder`, constructors) so the domain types stay readable. The build compiles with Java 21.
- **Both:** CI runs on every push and pull request. A red pipeline blocks merge. See [CI/CD](CI-CD) and [Testing](Testing).

## In short

| Principle | Where to see it |
| :--- | :--- |
| One job per class | `RoomController` / `RoomServiceImpl` / `RoomRepository` |
| Extend, do not edit | `forecast` added as a package; dev/prod security profiles |
| Program to interfaces | every `*Service` / `*ServiceImpl` pair |
| Narrow contracts | `OccupancyResponse`, `RoomRepository` |
| Inject, do not construct | Spring DI across controllers and services |
| Comments add the why | `OccupancyResponse`, the InfluxDB time note |
