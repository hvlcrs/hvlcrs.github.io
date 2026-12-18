---
title: "Programming Is Dead. Long Live Software Engineering."
description: "Why the shift from writing code to designing a reliable software factory changes what engineers do, how teams measure progress, and where human judgment matters."
date: 2026-12-18
tags: ["dev", "management"]
---

For most of my career, writing code felt like the job. I started with a problem, worked out the rules, and turned them into instructions a computer could follow. Programming was how I made software real. It also shaped how I judged progress: a good day meant a lot of code written and a difficult feature completed.

AI coding tools are changing that picture. They can produce working code, tests, migrations, and explanations in less time than I can write the first draft. Yet the important change is not typing speed. When producing code becomes fast, the slow parts of software development become easy to see.

We notice unclear goals, weak feedback, review queues, integration problems, and risks that nobody owns. The center of gravity is moving from programming to software engineering.

## Programming is dead. Long live software engineering.

I do not mean that programming is gone. Someone still needs to understand a system, reason about its behavior, and read the code it depends on. The phrase is a provocation, but it points to a real change.

Programming is one activity inside a larger job. Software engineering also includes understanding the problem, choosing constraints, designing the system, testing assumptions, releasing changes, and operating the result. We used to spend most of our time on one part of that work. New tools reduce the cost of that part and expose the others.

The programmer is not dead. The idea that programming is the whole job is dying. Long live software engineering.

## Code is cheap

Generating code feels like progress because code is visible. A large pull request looks like a large amount of work. That was a useful signal when writing every line took time. It is a poor signal now.

Code is cheap to create, but it is not cheap to own. Every line adds a dependency, a failure mode, a security surface, or maintenance work. A small change in the right place can be better than a thousand generated lines. The expensive questions sit around the code:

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

The comparison is not perfect. Software changes while it is used, and its raw material is often an unclear idea rather than a fixed specification. Still, the lesson is useful. Do not optimize one worker or one tool while the rest of the line is idle.

## The human becomes the bottleneck

When code arrives faster, it piles up in front of the next constraint. A product owner may be slow to resolve an ambiguous requirement. One engineer may be the only person who understands a critical system. A review or security approval may wait in a queue. Production changes may need coordination that cannot be automated.

Teams may respond by pushing people to work faster. That treats a system problem as a personal failure. In many cases, the faster the coding stage becomes, the more clearly it exposes an old bottleneck somewhere else.

Human attention is not a defect. People hold context, make judgments, and accept responsibility. Some decisions need human ownership. The goal is to place that attention where it matters. Automated tests can handle routine details. Clear requirements can remove repeated clarification. Better observability can shorten investigation. The engineer who understands an unusual risk can focus on that risk, not on formatting or commit messages.

## From reading code to looking at results

My own review process has changed. I used to open a change and start with the code. I looked for clean names, simple abstractions, and familiar patterns. I still care about those things because bad code creates future cost. But I now start with the result the change promises.

I read the code to test its reasoning against that result. Was the requirement understood correctly? Do the tests cover the behavior that matters? Is the design safe under expected load? What happens when a dependency is slow or returns bad data? Could a user see the problem before our monitoring does?

This shift does not put code review behind the result. It changes the reason for reading code. I am not looking only for instructions. I am looking for evidence that the system will do what we intended and fail in a way we can manage.

## Designing the software factory

These are the practices I value most as code becomes cheap:

- Define the outcome before production starts. A useful change has clear acceptance criteria, known constraints, and explicit non-goals.
- Automate routine testing according to risk. Formatting and basic tests can run everywhere. Complex data, security, performance, and recovery behavior need stronger tests.
- Keep changes small and reversible. Smaller changes are easier to review, test, release, and roll back when evidence shows a problem.
- Observe real behavior. Logs, metrics, traces, and user feedback tell the team whether the factory made the right product.
- Reserve human checks for decisions that need judgment. Architecture, privacy, security, unclear goals, and serious operational risk deserve attention. A blanket approval for every small change does not.
- Measure flow and ownership, not activity. Track lead time, rework, failed changes, incidents, and recovery time. Make sure every important system has an owner.

No team can copy another team's factory without modification. A medical system, a game, and an internal reporting tool have different risks. A good factory makes those risks visible and adds controls where the cost of failure is high.

## The engineer's role becomes more important

We do not know what software development will look like in five years. Tools will change, and some tasks that seem central today will disappear into automation. Predictions about the final shape of the industry are likely to be wrong.

What seems clearer is the engineer's role in building the factory. Engineers understand how systems fail. They know which tests give real confidence, when a shortcut creates hidden cost, and which production signals show that users are in danger. They can choose tools, define standards, improve platforms, and teach a team how to work with new capabilities.

That work has more leverage than writing another feature by hand. It also requires deeper engineering knowledge. Generated code can be plausible and still be wrong. A system can pass its tests and fail in production. The engineer needs enough skill to question the output and enough judgment to know which evidence matters.

I used to judge a good day by how much code I wrote. Now I ask whether the team can deliver a correct change faster, with less risk, and with better feedback. Code still matters. The factory around it decides what that code can become.

Programming is dead as the whole identity of the job. Long live software engineering.
