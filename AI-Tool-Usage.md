# AI Tool Usage

An honest account of how the team used AI coding assistants on OccuPi: where they helped, where they got things wrong, and how we kept responsibility for the code. This is a working record, not a disclaimer.

## Which tool

The team used **Claude**, mostly through **Claude Code**, the CLI that runs in the terminal with access to the repository. No other assistant was part of the workflow.

That choice shaped how the tool was used. A browser chat gets pasted snippets and answers about code it cannot see. Claude Code reads the actual files, runs the tests, and starts the stack, so a wrong claim about our code can be checked against our code in the same session. Most of the errors listed further down were caught that way rather than in review.

| Area | What the assistant did |
| :--- | :--- |
| Backend | Drafted DTOs, controller skeletons, repository interfaces, and first versions of test classes |
| Tests | Produced the arrange-act-assert scaffolding; we added the boundary and failure cases |
| Infrastructure | Drafted Compose stacks, the Nginx vhost, the GitHub Actions workflows, and Keycloak realm settings |
| Edge | Helped with the TLV parsing details and the threading around the send queue |
| Documentation | Drafted README sections, ADRs, and these wiki pages, then edited for accuracy |
| Debugging | Read stack traces and failing tests, especially around Spring Boot 4 changes |

Who used it for which part of the work belongs in each person's own account on the [Reflection](Reflection) page, not in a table someone else fills in.

## Where assistants helped

- **Boilerplate and scaffolding.** DTOs, Lombok-annotated models, controller skeletons, and repository interfaces follow a repeating shape. An assistant drafted these quickly, and we adjusted the fields and contracts by hand.
- **Tests.** Generating the first version of a test class (arrange, act, assert with Mockito) was faster with assistance. We then added the boundary and failure cases that matter, like the `403` for a non-admin, the empty-forecast case, and the unresolved-device path through ingestion.
- **Configuration.** Docker Compose stacks, the Nginx reverse-proxy rules, the GitHub Actions workflows, and the Keycloak realm settings are fiddly and easy to get subtly wrong. Assistants helped draft them, and we verified each against a running stack.
- **Documentation.** Drafts of these wiki pages, the diagrams, and the README started with assistance and were edited for accuracy and tone.
- **Debugging and review.** Pasting a stack trace or a failing test often surfaced the cause faster, especially around Spring Boot 4 changes.

## How we used them

The workflow stayed the same regardless of the tool: an assistant produced a draft, a team member read it line by line, and nothing merged without passing the tests and CI. We treated assistant output as a suggestion from a fast but unreliable colleague, never as finished work.

## Where it went wrong

The failures clustered around things the assistant could not verify against our actual code, our exact dependency versions, or a running system.

- **Invented structure.** A project handoff drafted with assistance described backend packages, `occupancy/` and `sensor/`, that did not exist at the time. The real layout then split that work across `receiver/`, `database/`, and `provider/`. A code audit caught it by reading the source. A reader who trusted the document would have looked for files that were never there. The irony is that the team later refactored to almost exactly the described shape, for its own reasons (#307), which does not make the document any less wrong when it was written: it described a codebase nobody had built yet.
- **Hallucinated or outdated APIs.** Spring Boot 4 moved the test slices into separate modules and ships Jackson 3. Assistants trained on older versions suggested imports and annotations that no longer apply. The compiler and the tests caught these.
- **Plausible but wrong config.** Suggested Keycloak and Nginx settings often looked right and failed in subtle ways: a health endpoint moving under `/auth`, a JWKS host mismatch, a realm that refuses plain HTTP because `sslRequired` was left at the server value. Only testing against the running stack exposed them.
- **Confident answers about a database's internals.** InfluxDB 3 Core does not compact its parquet files and refuses queries that would open too many. No assistant warned us. We found both limits after the dashboard broke and, separately, after an unbounded query took the server down (#273, #294). Behaviour that is not in the training data does not become uncertain in the answer; it just goes unmentioned.

The pattern: assistants are confident, and confidence is not correctness. Every wrong answer above looked reasonable.

## Our responsibility

The code is the team's. We own every line, including the lines an assistant drafted.

- **Review.** A person read and understood every change before it merged.
- **Tests as the safety net.** The backend is built test-first, so a wrong suggestion that compiles still has to pass real tests. The InfluxDB integration test, for instance, caught a time-conversion bug that mocked code had hidden.
- **Verification against reality.** A full audit ran the stack and checked the system's real behaviour against what the documents claimed, which is how the invented packages were found. The same habit produced the rule that a claim from a device is not trusted until the backend resolves it.
- **No hidden attribution.** Commits, pull requests, and this wiki carry no AI co-author trailers. The work stands as ours.

## Potential and risk, in short

The potential is speed on mechanical work and a faster path through unfamiliar APIs. The risk is misplaced trust: an assistant will invent a package, an endpoint, or a config value with the same confidence it uses for correct ones, and it stays silent about the operational limits it never learned. Tests, review, and checking against a running system are what make the speed safe to use.

## In one paragraph

The team used Claude, mostly through Claude Code in the terminal, for scaffolding, first test drafts, container and CI configuration, documentation drafts, and debugging. It saved real time on mechanical and repetitive work and on unfamiliar APIs. It also invented a package layout that did not exist, suggested Spring Boot APIs from older versions, produced Keycloak and Nginx settings that looked right and failed in subtle ways, and said nothing about the InfluxDB limits that later took the server down. Every line it wrote was read by a person before it merged, the test suite had to pass, and the running system was the final arbiter. The code is ours, including the parts an assistant drafted.
