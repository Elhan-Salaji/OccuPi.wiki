An account of how we used AI tools on OccuPi: which tool for which task, what we let it do, what it got wrong, and which habits we built around it.

## Which tools, and for what

We worked with Claude, mostly through Claude Code, the CLI that runs in the terminal and has access to the repository. For quick questions away from the code we also used web chats.

That choice changed the working relationship more than we expected. A browser chat only knows what you paste into it, so it answers about a version of your code that lives in the prompt. Claude Code reads the actual files, runs the test suite, and starts the Docker stack, so a claim about our code can be checked against our code in the same session. Most of the mistakes further down were caught that way rather than in review, and several of them would have survived a browser conversation.

## How we used it while writing code

We treated the tool as a tutor that happens to be available at two in the morning. That helps most when you are reading rather than writing: understanding what a teammate's class does, working out why a test fails, or getting a second opinion on an error message that says little. Asking costs nothing and nobody has to be awake for it.

We tried not to paste generated code straight in. Taking a working block you do not understand buys an hour today and costs a day the first time it breaks, and on a graded project the point is to learn the stack, not to ship the most code. So the rule we settled on: implement what you can explain. That rule is most visible in the frontend, where most of the React work was written as a back-and-forth rather than a handover: the assistant explained a step, we typed it ourselves, and pasted the result back to be checked. If we could not explain it, we asked until we could, or wrote it ourselves.

The exception is bulk work with no thinking in it. Generating test data is the clearest case, and OccuPi has more of that than most projects: the simulated Pi fleet in `docker/local/mock/` and the demo seed in `deploy/seed-demo-data.py` exist to produce realistic occupancy curves, over-capacity spikes, gaps in the history, and a room whose last reading is three days old. The frontend's mockData.ts is the small version of the same idea, and let the room list be built before the API returned anything. Shaping that by hand would have taken days and taught us nothing. Scaffolding falls in the same category: DTOs, controller skeletons, the arrange-act-assert frame of a test class. We wrote the boundary and failure cases ourselves, because those are the ones that catch bugs.

Using terminal-integrated tools like Claude Code also introduced unexpected CLI behavior. While resolving git merge conflicts, the tool occasionally attached automated Co-authored-by trailers to commits autonomously. While we aimed to keep git metadata strictly human-authored, it highlighted the importance of closely monitoring CLI tools when they execute commands directly in the local workspace.

## Documentation and research

For documentation we wrote the first draft ourselves, often as half-finished notes rather than sentences, and used the tool to suggest a structure or a different phrasing. Working from our own rough version keeps the content ours and the text readable. Starting from a generated draft tends to produce something that sounds fluent and says nothing.

For research we looked at the official documentation first. That habit came from being burned: an assistant will answer a question about a database's internals with the same confidence whether or not it knows the answer. When the documentation stayed unclear, asking helped us find the right term to search for, which was often the actual blocker.

## Where it went wrong

The failures clustered around things the tool could not check against our code, our dependency versions, or a running system.

A project handoff drafted with assistance described backend packages, `occupancy/` and `sensor/`, that did not exist. The real layout split that work across `receiver/`, `database/`, and `provider/`. A code audit caught it by reading the source. Anyone trusting that document would have gone looking for files nobody had written. We later refactored to almost exactly the described shape for our own reasons (#307), which does not make the document less wrong when it was written.

Spring Boot 4 moved the test slices into separate modules and ships Jackson 3. Suggestions based on older versions kept arriving, and the compiler rejected them. Keycloak and Nginx settings were worse, because they compile fine and fail in ways that look like something else: a health endpoint moving under `/auth`, a JWKS host mismatch, a realm refusing plain HTTP because `sslRequired` was left at the server value. Only running the stack exposed those.

The Raspberry Pi had the hardware version of the problem. How to read the TI sensor — the magic word that starts a frame, the TLV blocks behind the header — lives in TI's user guide and in the device's own behaviour, and an assistant will answer questions about it with no way to check itself. A parser that does not skip past the TLVs it ignores drifts out of sync, and the symptom is not a crash but a person count that is quietly wrong (#104). Only the sensor could settle that. The frontend's failures were smaller, and one was about the tool's own output: asked to work through four review comments, it worked through three and treated the fourth as solved in passing by a refactor it had suggested itself. It was caught because the person holding both lists counted them.

The most expensive gap was silence. InfluxDB 3 Core never compacts its parquet files and refuses queries that would open too many of them. Nothing warned us. We found both limits the hard way, once when an unbounded query pinned the server's CPU and took the machine down including SSH (#273), and once when the dashboard broke as soon as enough history existed (#294). Every read-window cap in the backend traces back to those two days. A tool that does not know something does not say so; it says something else.

## What we got out of it, and what it cost

The speed-up on mechanical work was real, and so was the speed-up on unfamiliar APIs, where the useful part was usually the vocabulary rather than the code. Instant feedback shortened the loop between writing something wrong and finding out.

The risks are the mirror image. Having a tutor at hand makes it easier not to ask a teammate, which is worse for the project than a slow answer would have been. Late at night the temptation to accept working code you have not read is strongest exactly when your judgement is weakest. And a confident wrong answer costs more than no answer, because you stop looking.

Our defences ended up being ordinary engineering. A person read every change before it merged. The backend is built test-first, so a wrong suggestion that compiles still has to pass real tests, and an InfluxDB integration test caught a time-conversion bug that mocked code had hidden. When a document and the code disagreed, we ran the system and believed the system. The Pi and the frontend have thinner test suites and got the cruder version of that: the sensor visualizer and someone walking around the room, and the browser. We also kept prompts specific rather than firing off vague questions repeatedly, which is both more effective and less wasteful, given that every query has an energy cost we do not see.

Except for a few automatically generated commit trailers left by Claude Code during local conflict resolution, the commits, pull requests, and this wiki reflect our own authorship. The work and final decisions remain fully ours, including the parts an assistant helped draft or troubleshoot.

## In short

We used Claude, mostly Claude Code in the terminal, for scaffolding, test data, first drafts of documentation and configuration, and as a tutor for reading code and debugging. It saved real time on repetitive work. It also invented a package layout, suggested outdated framework APIs, produced plausible configuration that failed in subtle ways, and stayed quiet about the storage limits that later took our server down. We implemented what we could explain, reviewed everything by hand, and let the test suite and the running system settle disagreements.
