---
layout: post
title: "An Introduction to Software Engineering"
description: "What they don't teach you in a CS degree: working in a team, shipping code, running it in production, and building a career"
giscus_comments: true
toc:
  sidebar: left
tags: software-engineering
citation: true
---

<!--
OUTLINE — condensed from the "An Introduction to Software Engineering" book draft
(github.com/georgerpu/intro-to-software-engineering).

Target length: ~6,000–7,000 words (a 25–30 minute read).
Word budgets are given per section. Each book part becomes one section; each book chapter
becomes a subsection of a few paragraphs. Where the book already has a finished chapter
(observability, alarms, post-mortems, work-life), keep the argument and one example,
cut the rest, and link to the book if it is ever published.
-->

## Introduction (~400 words)

- Hook: software engineering is not the same as programming. A CS degree teaches you to write programs; the job is
  writing programs _with other people_, _over time_, _in production_.
- Framing: the lifecycle of a piece of software, and of an engineer:
  1. You work in a team.
  2. The team builds software.
  3. The software has to be run and maintained, which costs more than building it.
  4. Over all of this, you are building a career.
- Who this is for: new grads, career switchers, and anyone in their first few years.
- Roadmap of the four sections below.

## Working in a Team (~800 words)

### Roles

- Who is on a software team: engineers, engineering manager, product manager, designers, TPMs, and so on.
- What each role wants from you, and how to make them your allies.
- Source: [Want an unfair advantage in your career?](https://matthewgrohman.substack.com/p/want-an-unfair-advantage-in-your)

### Disagreement

- Disagreement is normal and healthy; the goal is a better decision, not winning.
- How to disagree: disagree with ideas, not people; bring data; "disagree and commit."
- Saying no: protecting your time and the team's priorities is part of the job.
- Sources: [How to disagree at work](https://www.thecaringtechie.com/p/how-to-disagree-at-work-without-rubbing),
  [The software engineer's guide to saying "no"](https://www.thecaringtechie.com/p/software-eng-guide-to-saying-no)

## Building Software (~1,800 words)

One paragraph on the development lifecycle: requirements → design → code → review → release. Then one short subsection
per step.

### Requirements and Design

- Start from the problem, not the solution. Functional vs. non-functional requirements (latency, availability, cost).
- Non-functional requirements become the SLAs that alarms are set against later (forward link to Running Software).
- Design docs: why write one, what goes in it (context, goals / non-goals, proposed design, alternatives considered),
  and how to get it reviewed.

### Writing Code

- Clean code: optimize for the reader. Complexity is the enemy
  ([A Philosophy of Software Design](https://web.stanford.edu/~ouster/cgi-bin/book.php)).
- Follow the style guide and let formatters and linters enforce it ([Google Style Guides](https://google.github.io/styleguide/)).
- Tests: unit tests for logic, integration tests for the seams between components.
- Configuration and Infrastructure as Code: infrastructure (including alarms) belongs in version control too.

### Code Review

- Submitting: small changes, a clear description, self-review first.
- Reviewing: correctness first, then design, then style; be kind; approve with nits.
- Source: [How Google takes the pain out of code reviews](https://read.engineerscodex.com/p/how-google-takes-the-pain-out-of)

### Releasing

- CI/CD: every merged change should be deployable, and deployment should be boring.
- Feature flags decouple deploying from launching.
- Staged rollouts and canaries (keep the coal-mine canary footnote).
- Recovery: always have a "big red button" (fast rollback). Avoid manual changes to production.
- Developer experience: good tooling is a multiplier on everything above
  ([An ex-Googler's guide to dev tools](https://sourcegraph.com/blog/ex-googler-guide-dev-tools)).

## Running Software (~2,200 words)

Open with the book's operations intro: software is built in months but maintained for years, and most of its
lifetime cost is maintenance. This is the longest section because it is the least taught in school and the book's
most finished part.

### Observability

- Definition: how well you can understand a system's internal state from the outputs it emits. Instrumentation adds
  outputs.
- The four signals, one paragraph each:
  - **Logs**: human-readable events. Prefer structured logs because they are easier to query. Log errors and important
    events; never log sensitive data (PII, payment details, secrets).
  - **Metrics**: numerical time series summarized with statistics (average, percentiles like p99, sum). Measure
    dependencies, resources, and served traffic ([the four golden signals](https://sre.google/sre-book/monitoring-distributed-systems/#xref_monitoring_golden-signals)).
    Keep metrics for years.
  - **Distributed traces**: the path a request takes through services, drawn as a tree of spans. Keep one figure
    (the timeline) and a sentence on sampling.
  - **Profiles**: where the CPU time goes; flame graphs.
- Wrap-up: when to use each signal (a small table: question → signal).
- Cut: logger levels table, code cells, push vs. pull, retention details, head vs. tail sampling.

### Alarms

- Alarms turn metrics into action. Page for urgent issues, ticket for everything else; email is not an alerting
  channel.
- Anatomy of an alarm rule: threshold, datapoints to alarm, evaluation period. Keep the CPU-utilization example
  figure: it shows sensitivity vs. noise at a glance.
- One paragraph on missing data (breaching vs. not breaching).
- Composite alarms: roll alarms up so one issue causes one page.
- Canaries: alarms that roll back automatically.

### On-call

- What being on-call means, the pager, and the goal of an incident response: mitigate first, root-cause later.
- Healthy rotations: runbooks, handoffs, and a cap on how many pages a shift can have.
- (New material; the book chapter is empty. Draw on the
  [SRE book](https://sre.google/sre-book/) and [SRE workbook](https://sre.google/workbook/).)

### Post-mortems

- What a post-mortem is and when to write one (high-impact incidents only; post-mortems have an opportunity cost).
- The five parts: description (with a timeline and annotated graph), impact, root cause analysis, lessons learned,
  action items.
- Blamelessness: keep the vicious-cycle diagram. Blame leads to silence, which leads to more incidents.
- Root cause analysis: tell the 5 Whys story of the Washington monument, then show the fishbone diagram as the fix for
  "single root cause" thinking.
- Action items: split into corrective and preventative actions, each with an owner, and review them outside the team.

## Building a Career (~1,300 words)

### 80,000 Hours

- Keep the book's calculation: 40 hours/week × 45 weeks/year × 45 years ≈ 80,000 hours, 8× Gladwell's 10,000 hours.
  A career is long enough to reach ambitious goals, so it is worth being deliberate about it.

### Goals and Growth

- Decide what you want first ([bitfieldconsulting on careers](https://bitfieldconsulting.com/golang/career)).
- The engineering ladder and what "next level" actually means
  ([On career growth](https://mhlakhani.com/blog/2022/08/on-career-growth/)).
- Mentors (peers, your manager, your skip-level) vs. sponsors: mentors advise you, sponsors advocate for you
  ([What sponsorship looks like](https://larahogan.me/blog/what-sponsorship-looks-like/)).

### Switching

- When to switch teams vs. companies vs. roles, in one paragraph each. Growth usually comes in steps, not a smooth
  line.

### Work-Life Interface

- Reject "work-life balance" in favor of "work-life interface": there is one life, and work is one part of it.
- Health: eat well, exercise, sleep, take breaks, use all your vacation days (vacation is compensation) and spread
  them out.
- Happiness comes mostly from relationships. Don't sacrifice them to work.
- Close with: "Work is too big a thing to not take seriously, but it is too small a thing to take too seriously."

## Conclusion (~300 words)

- Recap the arc: team → build → run → career.
- The one idea tying it together: software engineering is a long game played with other people.
- Further reading list: the SRE book, _A Philosophy of Software Design_, The Atlantic's _How to Build a Life_.
