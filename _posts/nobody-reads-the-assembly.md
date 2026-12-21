---
title: "Nobody Reads the Assembly"
excerpt: "Every time programming moved up a layer, people kept reading the layer below. Then they stopped."
coverImage: "/assets/blog/nobody-reads-the-assembly/cover-clean.png"
date: "2026-12-21T09:00:00.000Z"
author: { name: "Juan Francisco Figueredo", picture: "/assets/blog/authors/juan-francisco-figueredo.png" }
ogImage: { url: "/assets/blog/nobody-reads-the-assembly/cover-clean.png" }
---

## The tab next to the diff

This week I scrolled past [a post about GitHub](https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/) letting a pull request carry an artifact tab: a Markdown or HTML page that explains, in human terms, what the change does. It sits next to the diff, not inside it.

It looks like a small feature. I think it is a signal. When the platform where code review was born starts giving the explanation its own tab, it is telling us where the reviewer's eyes are going. They are moving off the code.

We have been here before. Every time programming moved up a layer, there was a period when people kept reading the layer below. Then they stopped. Nobody reads the assembly anymore.

## The ladder
Each generation of programming hid the one below it, and each time the people who wrote the new layer stopped reading the old one.

| Generation | You write | Machine produces | You stopped reading |
| --- | --- | --- | --- |
| 5GL | Specs, context, checks | Code, via an agent | The code itself |
| 4GL | SQL, query languages | Procedural plans | Loops over rows |
| 3GL | C, Java, Python | Assembly | Registers and jumps |
| 2GL | Assembly | Machine code | Opcodes in hex |
| 1GL | Machine code | Nothing; you are the compiler | Nothing yet |

Each rung hides the one beneath it. The top rung is where the source code lives now.

Every step up was resisted the same way. Real programmers wrote assembly. Real programmers managed their own memory. Real programmers did not trust a query planner. Each time, the resistance was not wrong about the risks. It was wrong about where the work had moved.

## The new source code
In a 5GL world the source code is everything you hand the agent before it writes a line. The code it writes is closer to a build output.

That source has four parts:

- The spec. What should be true when the work is done, stated so a machine can check it.
- The context. What the agent must know about the system it is changing: intent, decisions, history, the traps. [The Ghost in the Machine](/posts/ghost-in-the-machine) and [Putting Your Context to Work](/posts/putting-your-context-to-work) cover how we package it.
- The checks. Tests, data assertions, linters and quality gates that decide whether the output is acceptable.
- The evals. How we know the agent, the skill or the harness got better or worse over time.

If that is the source, then the skill of programming moves with it. Writing a good spec, shaping context and designing a check that cannot be fooled is the craft now. Typing the loop is not.

## Code review becomes evidence review
The reviewer's question changes from "is line 37 right?" to "did this change prove what it claims?" A made-up example shows the difference.

An agent rewrites the deduplication step in an orders pipeline.

![A comparison of diff review and evidence review: a non-unique join ships after a diff review, while two failing business-rule rows reveal the duplicate order in the evidence review.](/assets/blog/nobody-reads-the-assembly/evidence-review.png)

An illustrative example. Every name and number is made up.

The reviewer reads four lines, opens the two failing rows, sees the same order twice, and sends it back. That takes thirty seconds and no code.

The pattern behind it is simple, and none of it is new on its own:

- A written review checklist the agent reads before it opens the merge request.
- One script that runs every check the merge request must pass.
- A verify step before commit that produces the evidence block.
- The same checks in CI, so the evidence is not self-reported.

What is new is treating the evidence as the thing reviewed and the diff as the thing consulted. In [The Spec Was Perfect. The Data Disagreed.](/posts/the-spec-was-perfect) I argued for testing a spec's premises against live data before building. This is the same idea at the other end: accept the result on evidence, not on a read.

## The mechanic trap
The hardest part of this shift is not technical. It is identity.

Picture an engineer who asks the agent for four lines, reads them, fixes one by hand, and asks for the next four. It works. The output is good. But it is hand-tuning the compiler's assembly, and it caps the whole team at the speed of one person reading.

![Speedometer from 0 to 1,000: Using agents as a personal productivity tool gets you to 100 miles an hour. The goal is 1,000. You cannot get there by reading faster.](/assets/blog/nobody-reads-the-assembly/speed.png)

I do not think the people who work this way lack skill. Most of them have ten or twenty years of being good at exactly that loop, and the loop is who they are at work. Letting go of it feels like losing the craft. It is not. The craft moved up a layer, the same way it did for the people who stopped writing assembly.

### What the role becomes
Maybe "developer" is the wrong word now. The job looks more like coordinating agents and making them better.

The [playbook](https://www.agentic-sdlc.org/playbook) already names some of these roles, the Agentic Architect and the Agent Coach. In day-to-day terms, the work becomes:

- Decomposing. Cutting a problem into pieces an agent can finish and prove.
- Shaping context. Deciding what the agent must know, and what it must not be distracted by.
- Designing checks. Writing the evidence a change has to produce, so a reviewer can trust it without reading it.
- Improving the harness. Turning every failure into a better spec, skill or check, so it does not happen twice.

None of that is less technical than writing code. Most of it is harder.

## Where we still read the code
A higher layer does not mean no visibility. It means seeing through evidence, and evidence has gaps. We still open the diff when:

- The checks are weak. If no check covers it, the diff is the only evidence there is. The fix is a better check, not a habit of reading everything.
- The data is the risk. Code that compiles and passes tests can still be wrong about the data underneath it. That is where premises get tested against live data before anyone trusts the output.
- The change is hard to undo. Writes to production, deletes, migrations and anything a customer sees get a human read, every time.

Compiler engineers still read assembly. Most of us just stopped needing to. The same will be true here: a few people will read the code on purpose, and everyone else will read the evidence.

We did not stop being engineers when we stopped reading assembly. We will not stop this time either. But we will stop being typists, and the sooner we accept that, the sooner we get past 100 miles an hour.

