---
title: No, Pimalaya is not vibecoded slop
description: Pimalaya started years before AI tools, and it uses them today. Why this puts the project in a place nobody seems to accept anymore, what AI does and does not do here, and how to judge the project.
date: 2026-12-01
---

For a few months now, I watch the open source community split in 2 camps about AI. On one side, people for whom any line touched by a model is slop, and any project using it is not worth a look. On the other side, people shipping whole apps from a prompt, without reading what comes out. Each camp has its reasons, and I do not want to argue for one or the other here.

What makes me sad is that this split **leaves no room for projects like Pimalaya**, which sit right in between.

## Where Pimalaya comes from

The first commit of [Himalaya](https://github.com/pimalaya/himalaya) dates from the 24th of December 2020, and the Vim plugin it came from is even older (see [The story behind Pimalaya](https://blog.pimalaya.org/the-story-behind-pimalaya/)). Himalaya alone counts more than 1400 commits today. Since then the project grew into a set of libs for IMAP, SMTP, JMAP, DAV and more, a family of CLIs, a standard for PIM on disk, and mobile apps on their way. [NLnet](https://nlnet.nl/) has been giving it financial support for years.

All of this started *years* before AI coding tools existed. The architecture (the split between logic and UI, the libs layering, the I/O-free coroutines) came from years of trial and error, issues and discussions with users.

I started to use AI at the end of 2025, in the middle of the NLnet plan running from 2024 to 2026. At this time I was in the middle of a huge refactor: moving every lib to I/O-free coroutines. The design was there, but the workload was too much for one person, physically and mentally, and I was ready to give up. In fact, AI *saved* the project: it helped me to get past this point, to finish the refactor, then to deliver the rest of the plan, and to move forward serenely again.

## What AI does here

I do use AI, and I do not hide it: every repository links to the [AI policy](https://github.com/pimalaya/.github/blob/master/AI_POLICY.md) of the organization. To summarize:

- It writes code, including whole libs. But a new lib is never written from scratch: it follows a precise pattern (I/O-free coroutines, a thin client, the same layering everywhere) that took months to emerge and to stabilise. A lib built in a day is the *last step* of this work, not the work itself, so judging it only from the result is not correct.
- It also handles refactors across the whole family, tests, specs and docs drafts, audits and triage drafts (each reply is read and posted by me).
- Some work runs unattended, at night. The plan is always designed beforehand, together, and everything is verified afterwards.
- For real-world tests, dedicated test accounts are used for automated scenarios, never personal ones. Other tests are done by hand, depending on the app and on the test.
- It commits and pushes under my control. Commits carry no AI trailer: the policy is the disclosure.
- It publishes packages only on my instruction, never on its own.
- Every change is read, compiled, tested and checked against the relevant RFC or spec before it lands. Tests are never adjusted to fit generated code.
- Every non-trivial change starts as a written proposal and ends as a spec update plus a log entry, in the `cairn/` folder of each repository (see [Cairn](https://github.com/pimalaya/cairn)).

Over time AI gets more autonomy, and I do not plan to hide it. But **the control, the engineering and the creator's touch stay mine**: the architecture, the algorithms, the decisions, and the final word on what gets in.

Is it always right? Definitely not. But its mistakes are mostly about the *form*: a wrong configuration, a breaking change nobody asked for, that kind of thing. It is very rarely wrong on the *substance*, because the algorithms always come from me. AI writes the code faster than I would, it does not decide what the code should do.

## Websites and texts

The [Pimalaya website](https://pimalaya.org), this blog and the [packages page](https://pkg.pimalaya.org) are built by AI. Texts follow the same rule: **the content comes from me, AI shapes the form**, and I read everything before it goes out. This post is no exception.

I would love to write this blog myself, I like to keep the community informed about what I do. I just never had the time for it. AI makes it possible now: it is not perfect, but it lets me continue my work while keeping you informed.

## What slop actually is

To me, slop is not "code a model touched". Slop is code nobody understands, nobody reviewed, nobody tests and nobody will maintain next year. A project made of slop has no history, no design, no spec, and no maintainer able to answer an issue without asking the model first.

Pimalaya has 5 years of history, specs that other people can implement ([pimdir](https://github.com/pimalaya/pimdir) for example), libs that follow the RFCs, and a maintainer who knows why each piece is where it is. AI changed how fast I can move, not who decides what gets in.

## How to judge it

Here my only request: judge the project on *what it does*, not on the tools used to build it. Read the code, read the history, read the specs, try the tools. If you find slop, open an issue and I will take it seriously, this is what the issue tracker is for.

And if you still do not want to use a project that touches AI at all, I respect that. I just would like it to be a decision based on *facts*, not on a first look at a landing page.

So no, Pimalaya is not vibecoded slop. Don't judge a book by its cover.
