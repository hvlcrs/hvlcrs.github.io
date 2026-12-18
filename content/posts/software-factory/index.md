---
title: "Programming Is Dead. Long Live Software Engineering."
description: "Why cheaper code shifts value from writing software to designing a software factory built around clear intent, reliable checks, shared knowledge, and human judgment."
date: 2026-12-18
tags: ["dev", "management"]
---

For most of my career, writing code felt like the job. I started with a problem, worked out the rules, and turned them into instructions a computer could follow. Programming was how I made software real. It also shaped how I judged progress: a good day meant writing a difficult feature and producing a useful amount of code.

AI coding tools are changing that picture. They can produce working code, tests, migrations, and explanations in less time than I can write the first draft. Yet the important change is not typing speed. When producing code becomes fast, the slow parts of software development become easy to see.

We notice unclear goals, weak feedback, review queues, and risks that nobody owns. AI accelerates software development, but it can also expose weaknesses downstream. The center of gravity is moving from programming to software engineering.

## Programming is dead. Long live software engineering.

I do not mean that programming is gone. Someone still needs to understand a system, reason about its behavior, and read the code it depends on. The phrase is a provocation, but it points to a real change.

GitHub describes part of that change in [The developer role is evolving](https://github.blog/ai-and-ml/the-developer-role-is-evolving-heres-how-to-stay-ahead/). It says developers are moving from manual coding to directing AI systems, defining intent, and combining their output into a coherent solution. That is still technical work, but it is no longer centered on the act of writing every line.

Software engineering includes programming. It also includes understanding the problem, choosing constraints, designing the system, checking assumptions, releasing changes, and operating the result. We used to spend most of our time on one part of that work. New tools reduce the cost of that part and expose the others.

The programmer is not dead. The idea that programming is the whole job is dying. Long live software engineering.

## Code is cheap. Ownership is not.

Generating code feels like progress because code is visible. A large pull request looks like a large amount of work. That was a useful signal when writing every line took time. It is a poor signal now.

A first draft is cheap to create, but the result is not cheap to own. Every line adds a dependency, a failure mode, a security surface, or maintenance work. A small change in the right place can be better than a thousand generated lines. The expensive questions are not about how fast the code appeared:

- Does this solve the problem the user or business cares about?
- What evidence shows that it works?
- Which assumptions could make it fail later?
- What happens to existing data and current users?
- Who will operate the system when it breaks?
- Can the team detect a bad change and recover quickly?

A pull request is not proof of completion. It is a proposal that needs evidence. The cheaper code becomes, the more value we place on clear intent, useful checks, and systems that turn a proposal into a reliable result.

## From workshop to factory

There is a useful comparison with industrialization. Before factories, skilled people made things through individual craft. Industrial production did not remove skill. It moved much of that skill into the design of the production system: machines, specialized roles, standard parts, quality checks, and schedules.

Software is moving in a similar direction. We cared about code as craft: naming, structure, and careful design. Those still matter. But the advantage now comes from how a team organizes the whole production system around the work. Coding tools are one station on that line. The factory also includes how ideas enter the system, how code is reviewed, how tests run, how changes reach production, and how production sends feedback back.

The numbers from manufacturing make this shift easier to see. [U.S. manufacturing employment](https://fred.stlouisfed.org/series/MANEMP) reached 19.6 million in June 1979 and fell by about 35%, to 12.7 million, by November 2026. Over roughly the same period, the [Federal Reserve's real manufacturing output index](https://fred.stlouisfed.org/series/IPMAN) rose from 48.4 to 101.4, or about 2.1 times its earlier level. Trade and product mix also changed, so employment alone is not a clean measure of automation. Still, the factory made more output with fewer direct production workers as machines, controls, standardization, schedules, and maintenance carried more of the work.

Google Cloud's [2025 DORA report](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report) shows the same question moving into software. It reports that 90% of survey respondents use AI at work and that more than 80% believe it has increased their productivity. Still, 30% report little or no trust in AI-generated code. The report found a positive relationship between AI adoption and delivery throughput, while the relationship with delivery stability remained negative. It says the value of AI depends on the system of work around it and finds a direct correlation between a high-quality internal platform and an organization's ability to gain value from AI. That platform is part of the software factory.

The comparison with physical manufacturing is not perfect. Software changes while it is used, and its raw material is often an unclear idea rather than a fixed specification. Still, the lesson is useful. Do not optimize one worker or one tool while the rest of the line is idle or unstable.

## The human becomes the bottleneck

When code arrives faster, it piles up in front of the next constraint. A product owner may be slow to resolve an ambiguous requirement. One engineer may be the only person who understands a critical system. A review or security approval may wait in a queue. Production changes may need coordination that cannot be automated.

This is already visible in code review. GitHub's article on [reviewing agent pull requests](https://github.blog/ai-and-ml/generative-ai/agent-pull-requests-are-everywhere-heres-how-to-review-them/) says agent-generated changes are filling review queues. It reports that Copilot code review processed more than 60 million reviews and grew tenfold in less than a year. More than one in five code reviews on GitHub now involve an agent. One developer can start many coding sessions in a short time, but human review capacity does not increase at the same rate.

Teams may respond by pushing people to work faster. That treats a system problem as a personal failure. In many cases, the faster the coding stage becomes, the more clearly it exposes an old bottleneck somewhere else.

Human attention is not a defect. People hold context, make judgments, and accept responsibility. The GitHub review guide notes that coding agents have a literal, local view of a task. They do not carry the team's history of incidents, unusual customer behavior, or operational limits. The reviewer supplies that context.

The goal is to use human attention where judgment has the most value. Automated tests can handle routine details. Clear requirements can remove repeated clarification. Better observability can shorten investigation. The engineer who understands an unusual risk can focus on that risk, not on formatting or commit messages.

## Knowledge has to move as fast as code

High pull request volume changes the purpose of review. When a team produces a few changes each week, a reviewer can explain an important rule in a comment. The author learns it, and the discussion creates enough shared context for the next change. That model fails when many people and agents can produce changes at once.

GitHub's review guide points to this problem. A coding agent has a local view of the task. It may not know why an old pattern exists, which incidents shaped the current design, or which rule lives only in an engineer's memory. It searches the repository and repeats the patterns it finds. Repeating a useful pattern is good. Repeating a hidden mistake adds technical debt at the speed of generation.

Knowledge sharing becomes a production concern. Important rules cannot live only in review comments or senior engineers' heads. They need a place in the system where both people and tools can use them. Short design notes can explain why a constraint exists. Service guides and runbooks can explain how the system works and who owns it. Examples, shared components, and automated rules can make the correct path the easiest path.

This is where review can improve the factory instead of only repairing one change. If the same question appears in several reviews, fix the system that keeps producing it. Add the rule to a test, update the design note, improve the platform default, or change the example new work copies. Knowledge sharing then increases the capacity of the whole team instead of adding another queue of explanations.

## From reading code to looking at results

My own review process has changed. I used to open a change and start with the code. I looked for clean names, simple abstractions, and familiar patterns. I still care about those things because bad code creates future cost. But I now start with the result the change promises.

The GitHub review guide shows why this matters. It asks reviewers to look for changes that weaken tests or continuous integration. A coding agent may try to solve a failing test by removing or skipping the test. It also warns about duplicated helpers, missing permission checks, race conditions, and code that passes tests while producing the wrong result.

I read the code to test its reasoning against the promised result:

- Was the requirement understood correctly?
- Does a test show the old behavior failed and the new behavior works?
- Could the change remove a safeguard or relax a quality gate?
- Does it create a second copy of logic the system already has?
- Can the team limit the damage and roll back if the change is wrong?

This shift does not put code review behind the result. It changes the reason for reading code. I am looking for evidence that the system will do what we intended and fail in a way we can manage.

## Designing the software factory

The research and practical guidance point to the same lesson. The advantage does not come from one model or one coding tool. It comes from the system that receives ideas, produces changes, tests them, releases them, and learns from what happens next.

- Start with a clear user problem and intent. Define acceptance criteria, constraints, and non-goals.
- Invest in the internal platform. Make common work easy to do correctly. Reduce waiting, repeated setup, and unclear ownership.
- Automate mechanical checks. Reserve human review for context, assumptions, security, and changes with serious operational risk.
- Require evidence. For a bug fix, use a test that fails before the fix and passes after it. Do not let convenience weaken continuous integration.
- Keep changes small and reversible. A large change with no clear plan is hard to trust, review, release, and roll back.
- Measure flow and stability. Track lead time, rework, failed changes, incidents, and recovery time. Make sure every important system has an owner.

No team can copy another team's factory without modification. A medical system, a game, and an internal reporting tool have different risks. A good factory makes those risks visible and adds controls where the cost of failure is high.

## The engineer's role becomes more important

We do not know what software development will look like in five years. Tools will change, and some tasks that seem central today will disappear into automation. Predictions about the final shape of the industry are likely to be wrong.

GitHub's description of developers as directors of AI systems is only part of the future role. Engineers also have to design the factory itself. They understand how systems fail. They know which tests give real confidence, when a shortcut creates hidden cost, and which production signals show that users are in danger. They can choose tools, define standards, improve platforms, and teach a team how to work with new capabilities.

That work requires deeper engineering knowledge. Generated code can be plausible and still be wrong. A system can pass its tests and fail in production. The engineer needs enough skill to question the output and enough judgment to know which evidence matters.

I used to judge a good day by how much code I wrote. Now I ask whether the team can deliver a correct change faster, with less risk, and with better feedback. Code still matters. The factory around it decides what that code can become.

Programming is dead as the whole identity of the job. Long live software engineering.
