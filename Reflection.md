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

On first notice I have to admit not all too much was that different from the former project "Media-Tracker". As I took care of frontend later on, I did still learn how to programm a Raspberry Pi as my first steps for this particular project. I learned how to build Pi Image, how to set it up but also to build and use a python environment, in order to keep the environment structured, clean and clear. 
Additionally, I learned how to use a cron job, which is honestly a fun file to use for automation and it gives ideas/ options that can be explored. Lastly, in terms of raspberry pi, what mostly stood out to me was the integration/ import of serial/pyserial, which made it possible for the programm to gain access/ monitor usb port inputs for example, so that we could use the incoming stream from the sensor we were integrating into our system. I liked the idea of it really, to make "hardware more visible/ tangible". 

In terms of solely Frontend, I only had to adapt to Tailwind really. It is a little easier than css classes for sure, but can get out of hand and confusing when changing the design and layout of different divs, especially when there are many nested into each other. 
Most functions and components were familiar in their basics, but especially the complexity of hooks and pages, their stacks to be specific, gave me a struggle, whereas I had to rely on given structures in order to follow and understand what and how I have to code. 

In relation to issues and PRs, I fathomed a quite better structure and the possibilities here on github/gitlab. The references to other issues and function like "closes" made it a lot more fun to work with github, since it is offering a sense of structure and it makes fun, to clear issues like some sort of quests. 


**Where the gaps still are**

I think I have to enhance my overall strategy for coding altogether even more. To understand, but especially realise what it needs in order to reach a certain goal/ function, what steps it takes exactly and how to move through it. There are still many things I have yet to fathom how to reach them without being entirely clueless. But that was only a minor occurence when I truly felt that way, because I mostly an idea how to reach it, even when those ideas would turn out in pure hard coding.  

The biggest gap for me is to not just remember or understand my code, but being able to reproduce it on my own. It was a lot of fun setting up the pi and supporting the frontend, but Id like to be able to do it with not much thinking and envision it step by step almost instantly. Especially when it comes to hooks and when to shift a function into a separat component, to make it more global, hence its redundancy. To solidify acquired knowledge and reproduce it, is the gap Id like to work on over the holidays for sure. 

**Where I pushed past my comfort zone**

Clearly saying from the get-go that I want to take care of the raspberry pi. I had hardly heard of said hardware and was excited to play and setting it up on my own. Since I didnt know a thing about it, I wasnt sure where the limits would lie and what to expect. Gladly, I formed a quick understanding of it and grasped ideas rather quickly, on how to use it and stay true to the made out architecture, but also setting it up future oriented, so that I can react to sudden changes appropiately, because some aspects were still intangible/ unsure. 

My biggest issue still, and one Id like to avoid is the handling of git in general? Not that I will run away from it, but when mishaps like commit/merge to the wrong branch or merge conflicts happen, which are bound to happen at some point of course, it is a drag. Full of uncertainty when trying to fix something, not trusting anything because the entire project could go a little more to the edge if handled incorrectly. Or atleast that is what it feels like when handling said issues with commands. Even with the help of AI. I tried to be as much as I can aware of the usage, but even AI mistook my word and acted on its own, when I prompted it not to do anything alone, but atleast with me a lá Human-in-the-loop.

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
