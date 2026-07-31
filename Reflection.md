## Elhan Salaji

I started this project already knowing Spring Boot and REST APIs, which moved my attention somewhere else than last time. On the previous project I spent it on learning the framework. Here I spent it on decisions, and on the parts of a system that only show their problems once real data runs through them.

I owned three areas. The first was the backend structure. We had started a package-by-feature layout and not carried it through, so occupancy was spread across four packages and a new field in the Pi metrics touched three of them at once. I finished that cut and moved the app-wide configuration out of a package called `app` into `config` and `security`.

The second was the sensor registry, and it is the work I am happiest with. The backend used to believe whatever room id a Raspberry Pi sent. A typo in one `.env` wrote measurements under a tag that matched no room, so the dashboard stayed empty with no error anywhere and nothing to search for. I designed the model that replaced it: a device proposes a room, an administrator can correct that proposal, the correction expires when the device reports a new one, and a device nobody can resolve stays visible in the admin panel with a counter of what it lost.

The third was infrastructure. I split the Docker setup into a local stack that runs out of the box and a server stack where every value is required and nothing has a silent default, and rewrote the deploy automation to build from source with a health-gated rollback.

**Where I pushed past my comfort zone.** Keycloak was the most complex thing I touched. Realm import that only applies to an empty database, LDAP federation, the JWKS host mismatch between the internal and the public hostname, HTTPS being required where I did not expect it. The configuration looks right and then fails somewhere else entirely, which is a slow way to learn.

The hardest days were the two InfluxDB incidents, when an unbounded query pinned the server's CPU and locked us out over SSH. Technically those were not the deepest problems I worked on. They were hard because the site was down and the clock was running, and working carefully under that pressure is its own skill.

**What I would do differently.** I would distrust device input from the first line of the ingestion path. The claim-and-override model only exists because we got burned first, and it should have been the initial design rather than the repair.

I would also organize our issues better. We created labels faster than we used them, cut issues too large, and at one point stacked pull requests on top of each other, which cost us a history rewrite. That is the same lesson as last project in a new form, which is the part that bothers me.

**Where the gaps still are.** Security came too late. Seventeen hardening issues are still open, and the ingestion endpoint accepts data from anyone who can reach it. We mitigated it and moved on instead of solving it, and I would schedule that work earlier next time.

Storage is the other gap. I can make InfluxDB do what we need, but I learned its limits from an outage rather than from its documentation, and I still would not call my query and retention design good.

---

## Jan Kammerer

**What I learned**

Working on OccuPi taught me how real-world backend systems are built not just in terms of code, but in terms of decisions. I learned how to set up STOMP/WebSocket communication end to end, including supporting both SockJS and native WebSocket clients on the same endpoint. Coordinating with the sensor team (Rafail and Robin) gave me insight into how backend contracts get defined across team boundaries. Building the forecasting feature pushed me to think carefully about edge cases like missing data slots and weight accumulation bias. I also got hands-on experience with InfluxDB 3's query model and the practical value of TDD and Package by Feature architecture.

**Where the gaps still are**

A few open issues remain: running the backend container as a non-root user, proper parameter binding in InfluxDB queries instead of string interpolation, and some incomplete tests and enhancements. These reflect the reality that production-grade software always has a backlog. While working on the forecast feature, I should’ve checked in with the others more often to make sure it still matched the expectations, instead of changing things after I already thought it was finished.

**Where I pushed past my comfort zone**

Refactoring the system so that the secured profile is the default required me to think beyond "does it work" toward what happens when something is misconfigured. Coordinating with the sensor team around the WebSocket interface was also new territory, translating between hardware constraints and backend design decisions. Getting the dual-endpoint WebSocket config and STOMP authentication interceptor right took real troubleshooting. During the last few days leading up to the MediaNight, I learned to prioritize getting core functionality solid and polishing what already existed, rather than chasing things that could wait.

---

## Robin Philippi

**What I learned**

At first glance I have to admit not all that much was different from the former project "Media-Tracker". Since I took care of the frontend later on, I did still learn how to program a Raspberry Pi as my first steps for this particular project. I learned how to build a Pi image and how to set it up, but also how to build and use a Python environment, in order to keep the environment structured, clean and clear. Additionally, I learned how to use a cron job, which is honestly a fun file to use for automation, and it gives ideas/options that can be explored. Lastly, in terms of the Raspberry Pi, what stood out to me most was the integration/import of serial/pyserial, which made it possible for the program to access/monitor USB port inputs, for example, so that we could use the incoming stream from the sensor we were integrating into our system. I really liked the idea of it, to make hardware more "visible/tangible".

In terms of solely the frontend, I only had to adapt to Tailwind, really. It is a little easier than CSS classes for sure, but it can get out of hand and confusing when changing the design and layout of different divs, especially when many of them are nested into each other. Most functions and components were familiar in their basics, but especially the complexity of hooks and pages — their stacks, to be specific — gave me a struggle, so I had to rely on the given structures in order to follow and understand what and how I had to code.

In relation to issues and PRs, I got a much better grasp of the structure and the possibilities here on GitHub/GitLab. The references to other issues and functions like "closes" made it a lot more fun to work with GitHub, since it offers a sense of structure and it is fun to clear issues like some sort of quests.


**Where the gaps still are**

I think I have to enhance my overall strategy for coding altogether even more. To understand, but especially realise, what it needs in order to reach a certain goal/function, what steps it takes exactly and how to move through it. There are still many things I have yet to fathom how to reach without being entirely clueless. But it was only a minor occurrence that I truly felt that way, because I mostly had an faint idea of how to reach it, even when those ideas would turn out to be pure hard coding.

The biggest gap for me is to not just remember or understand my code, but to be able to reproduce it on my own. It was a lot of fun setting up the Pi and supporting the frontend, but I'd like to be able to do it without much thinking and envision it step by step almost instantly. Especially when it comes to hooks and when to shift a function into a separate component to make it more global, hence reducing redundancy. To solidify acquired knowledge and reproduce it is the gap I'd like to work on over the holidays for sure.

My biggest issue still, and one I'd like to avoid, is the handling of Git in general. Not that I will run away from it, but when mishaps like committing/merging to the wrong branch or merge conflicts happen - which are bound to happen at some point, of course - it is a drag. Full of uncertainty when trying to fix something, not trusting anything, because the entire project could go a little closer to the edge if handled incorrectly. Or at least that is what it feels like when handling said issues with commands, even with the help of AI. I tried to be as aware of the usage as I could, but even the AI mistook my words and acted on its own, when I had prompted it not to do anything alone, but at least with me, à la human-in-the-loop.

**Where I pushed past my comfort zone**

Clearly saying from the get-go that I wanted to take care of the Raspberry Pi. I had hardly heard of said hardware and was excited to play with it and set it up on my own. Since I didn't know a thing about it, I wasn't sure where the limits would lie and what to expect. Thankfully, I formed a quick understanding of it and grasped ideas rather quickly on how to use it and how to stay true to the agreed-upon architecture, but also on setting it up in a future-oriented way, so that I could react to sudden changes appropriately, because some aspects were still intangible/uncertain.

---

## Thu Duong

**What I learned**

Coming primarily from a UI/UX and accessibility background with less prior traditional coding experience, this project was a great opportunity for me to experience the full development pipeline from a frontend perspective. Since there was very little UI/UX design work required in the project itself, my main focus was on building the user interface, bringing our designs to life using React, TypeScript, and Tailwind CSS. Having direct visual feedback made me feel much more confident compared to working on a few backend structures.

I also got to dive much deeper into GitHub than in previous projects. Working intensively with issue tracking, pull requests, and code reviews gave me a real appreciation for its workflow, especially coming from my previous experiences with GitLab. Additionally, I integrated AI tools into my learning process as a tutor. Treating AI as a learning companion rather than a shortcut taught me that effective prompting is a skill in itself and that having a critical human eye to truly understand, review, and evaluate generated code is essential.

**Where the gaps still are**

The biggest gap for me remains the connection between the frontend and backend, as well as managing complex state logic independently. While it was great when my teammates explained how the backend worked behind the scenes, setting up backend dependencies felt overwhelming at times. I also struggled with time management and found it difficult to stick to our planned milestones, especially while balancing other demanding courses.

Additionally, I often felt hesitant and uncertain when handling Git workflows. The fear of committing or merging incorrectly and causing conflicts made working with repository rules stressful, particularly during crunch times leading up to MediaNight. Switching between my macOS laptop and Windows desktop also introduced unexpected hurdles with Docker setups that couldn't be resolved immediately.

**Where I pushed past my comfort zone**

Pushing past my comfort zone meant jumping straight into writing production React and TypeScript code instead of staying in my usual design sphere. Even when complex frontend state or logic felt heavy, I pushed through and got it working. This was also where I learned to rely on my team: pushing past my comfort zone was only possible because my teammates were there to explain backend structures and support me when things got stuck. Without their help, navigating these technical challenges would have been significantly more difficult. Balancing OccuPi alongside several other demanding, time-intensive projects this semester was a real challenge under strict deadlines, but successfully contributing functional code to a live team project was extremely rewarding.

---

## Rafail Borowski

**What I learned**

The biggest thing I took away from this project was working with software that is physically tied to a piece of hardware and not just numbers I made up myself. The radar sensor sends its data over a serial port as a raw binary stream, and at first that was just a wall of bytes to me. I had to learn how to actually read it: find the magic word that marks where a frame starts, unpack the header, and then walk through the TLV blocks to pull out the things we cared about, like the tracked targets and the point cloud. Going from "these are meaningless bytes" to "this byte is a position, this one is a velocity" was the point where it clicked for me. I also learned how fragile that connection can be. If the buffer overflows or a byte gets lost, you're suddenly reading garbage, and you have to detect that and resync instead of just trusting the data. That whole mindset of not trusting your input was new to me.

**Where the gaps still are**

Where I still notice a gap is in finding my own way through a problem without leaning too hard on the internet or AI. When I got stuck, my first reflex was too often to look up a ready answer instead of sitting with the problem and reasoning it out myself. Sometimes that's efficient, but I noticed it can stop me from really understanding why something works. I get a solution that runs, but I couldn't have come up with it on my own. I'd like to get better at trusting my own thinking first and only reaching for outside help once I've actually tried, so that the understanding sticks with me instead of just the code. Also I could have saved a lot of times if I looked more into the User Guide of the Sensor.

**Where I pushed past my comfort zone**

Building the visualizer was where I went furthest outside my comfort zone. Up to that point I had mostly worked on the data side, and turning that data into something you can actually see, points and tracked people rendered live in the correct coordinate frame, was a different kind of challenge for me. I had to get the coordinate transforms right so that the points and the target circles actually lined up in the same room frame, and there was a lot of trial and error before it looked correct. It was uncomfortable because for a long time it just looked wrong and I wasn't sure I could get it there, but pushing through that and ending up with something visual and working was probably the part of the project I'm most proud of.
