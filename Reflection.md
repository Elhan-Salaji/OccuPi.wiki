# Reflection

One section per contributor, each answering the same three questions:

1. **What did you learn?**
2. **Where are the gaps still?**
3. **Where did you push past your comfort zone?**

Write in the first person and be concrete. A named library, a specific bug, or a decision you got wrong says more than a paragraph about "valuable experience". The project-level view of what the team would do differently lives on [Roadmap & Known Issues](Roadmap-and-Known-Issues#what-we-would-do-differently).

> **Status:** each section below is written by that person and is theirs to fill in. Tracked as #77.

---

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

_(to be written)_

**Where the gaps still are**

_(to be written)_

**Where I pushed past my comfort zone**

_(to be written)_

---

## Thu Duong

**What I learned**

_(to be written)_

**Where the gaps still are**

_(to be written)_

**Where I pushed past my comfort zone**

_(to be written)_

---

## Rafail Borowski

**What I learned**

_(to be written)_

**Where the gaps still are**

_(to be written)_

**Where I pushed past my comfort zone**

_(to be written)_
