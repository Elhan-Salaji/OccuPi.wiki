# AI Tool Usage

An honest account of how the team used AI coding assistants on OccuPi: where they helped, where they got things wrong, and how we kept responsibility for the code. This is a working record, not a disclaimer.

> Fill in the exact assistants and versions your team used in the table at the end. The account below describes the practice; the specifics are yours to complete.

## Where assistants helped

- **Boilerplate and scaffolding.** DTOs, Lombok-annotated models, controller skeletons, and repository interfaces follow a repeating shape. An assistant drafted these quickly, and we adjusted the fields and contracts by hand.
- **Tests.** Generating the first version of a test class (arrange, act, assert with Mockito) was faster with assistance. We then added the boundary and failure cases that matter, like the `403` for a non-admin and the empty-forecast case.
- **Configuration.** Docker Compose overlays, the Nginx reverse-proxy rules, the GitHub Actions workflows, and the Keycloak realm settings are fiddly and easy to get subtly wrong. Assistants helped draft them, and we verified each against a running stack.
- **Documentation.** Drafts of these wiki pages, diagrams, and the README started with assistance and were edited for accuracy and tone.
- **Debugging and review.** Pasting a stack trace or a failing test often surfaced the cause faster, especially around Spring Boot 4 changes.

## How we used them

The workflow stayed the same regardless of the tool: an assistant produced a draft, a team member read it line by line, and nothing merged without passing the tests and CI. We treated assistant output as a suggestion from a fast but unreliable colleague, never as finished work.

## What worked

For mechanical, well-specified tasks the speed-up was real. Writing twenty similar test methods, converting a model to a DTO, or remembering the exact Nginx directive for a WebSocket upgrade went faster with assistance, and the result was easy to check.

## Where it went wrong

The failures clustered around things the assistant could not verify against our actual code or our exact dependency versions.

- **Invented structure.** A project handoff drafted with assistance described backend packages (`occupancy/`, `sensor/`) that do not exist. The real layout splits that work across `receiver/`, `database/`, and `provider/`. A code audit caught it by reading the source. A reader who trusted the document would have looked for files that were never there.
- **Hallucinated or outdated APIs.** Spring Boot 4 moved the test slices into separate modules (`@DataJpaTest`, `@WebMvcTest`) and ships Jackson 3. Assistants trained on older versions suggested imports and annotations that no longer apply. The compiler and the tests caught these.
- **Plausible but wrong config.** Suggested Keycloak and Nginx settings often looked right and failed in subtle ways (a health endpoint moving under `/auth`, a JWKS host mismatch). Only testing against the running stack exposed them.

The pattern: assistants are confident, and confidence is not correctness. Every wrong answer above looked reasonable.

## Our responsibility

The code is the team's. We own every line, including the lines an assistant drafted.

- **Review.** A person read and understood every change before it merged.
- **Tests as the safety net.** The backend is built test-first, so a wrong suggestion that compiles still has to pass real tests. The InfluxDB integration test, for instance, caught a time-conversion bug that mocked code had hidden.
- **Verification against reality.** A full audit ran the stack and checked the system's real behaviour against what the documents claimed, which is how the invented packages were found.
- **No hidden attribution.** Commits, pull requests, and this wiki carry no AI co-author trailers. The work stands as ours.

## Potential and risk, in short

The potential is speed on mechanical work and a faster path through unfamiliar APIs. The risk is misplaced trust: an assistant will invent a package, an endpoint, or a config value with the same confidence it uses for correct ones. Tests, review, and checking against a running system are what make the speed safe to use.

## Tools used

| Tool | Used for | By |
| :--- | :--- | :--- |
| _(fill in)_ | _(scaffolding, tests, docs, config, debugging)_ | _(team member)_ |
