---
title: "Out of the Tar Pit"
subtitle: "Complexity, the Cost of Not Understanding Your Own System"
date: 2026-12-08
layout: default
description: "Moseley and Marks on essential vs accidental complexity: why testing is not enough, why 'business logic' is smaller than we think, and why avoid and separate should top every design review"
permalink: /architectural/out-of-the-tar-pit.html
---

# Out of the Tar Pit
*Moseley and Marks (2006) on complexity, and why "avoid and separate" should be the first design objective*

## Introduction

"You can do anything with Python." I hear some version of this regularly, usually said with some pride, and it is 100% true. According to a paper from 2006, it is also a big part of the problem with complexity.

In *Out of the Tar Pit*, Ben Moseley and Peter Marks open with a blunt claim: complexity is the single major difficulty in building large software systems. Not performance, not talent, not tooling. Complexity, meaning whatever makes a system hard to understand. Unreliability, late delivery, security holes, even poor performance all follow from it, because understanding a system is the prerequisite for avoiding every one of them.

The paper is rich enough for several posts. This one covers the first half: what complexity costs, why testing alone will not save you, and the two recommendations the authors put above everything else: **avoid** and **separate**. The second half, their proposal built on functional programming and the relational model, deserves its own post.

## TL;DR

- Complexity is what makes a system hard to understand, and it is the root cause of most other software problems
- Being able to reason about a system matters as much as testing it, probably more: better reasoning prevents bugs, better testing only finds more of them. It also means fewer tokens for your AI agent.
- "Business logic" is narrower than we usually use the term: it is what is germane to the business, not every policy check or cache we write
- Accidental complexity is sometimes worth it, usually for performance, but only when added with discipline and for a clear performance gain
- The recipe: **avoid** accidental complexity where you can, **separate** it from the essential parts where you can't
- Powerful, flexible tools get abused. Part of the job is putting the guardrails back, especially with AI agents.

## The Bill for Complexity

The paper quotes an article from The Economist (2004) that estimated software problems cost the American economy $59 billion a year.

Put that in context. There were about 757,000 software developers employed in the US in 2004 ([U.S. Bureau of Labor Statistics, via FRED](https://fred.stlouisfed.org/data/LEU0254477200A)), which puts the cost at about $78,000 per developer, per year, in 2004 dollars. Roughly a second salary for every developer, paid to fix problems. And this was when the industry was much smaller, and software was a much smaller slice of GDP than it is now.

For anyone who owns a P&L, that number is the cost of not understanding our own systems. It shows up as incidents, slipped roadmaps, bugs, regressions, and R&D hours spent on rework instead of features.

## Understanding Beats Testing

The authors describe two main ways we try to understand a system:

- **Testing**: from the outside, as a black box. We observe how it behaves in specific situations.
- **Informal reasoning**: from the inside. We read the code and reason about what it does.

They are clear about which one matters more:

> Of the two informal reasoning is the most important by far.

Their argument is economic as much as technical: "improvements in informal reasoning will lead to less errors being created whilst all that improvements in testing can do is to lead to more errors being detected." A test with one set of inputs tells you nothing about a different set of inputs, and you can never test all of them. Dijkstra again (he keeps showing up on this blog, and for good reason):

> testing is hopelessly inadequate....(it) can be used very effectively to show the presence of bugs but never to show their absence.

The authors' conclusion: "Rely on testing at your peril." To be clear, they are not saying "don't test". They recommend using testing and reasoning together. The point is that testing is not a complete strategy. If the only way to know what your system does is to run it and see, you are already in the tar pit.

### Even More Relevant with AI Agents

This matters even more in the 2020s. A system you can reason about is also a system an AI agent can reason about. Code that is simple to understand, encapsulated, and built from pure functions (which the paper covers in its second half) is cheaper to change for humans and agents alike, and agents generate code fast enough to make an incomprehensible system incomprehensible faster. I have seen agent-written code become so brittle that a rewrite was the only conceivable way to extend it.

A short aside: the *Accelerate* metrics (lead time for changes, time to detect and restore, change failure rate) are still strong indicators of team performance. Every one of them depends on people (and, increasingly, AI agents) understanding the code. You cannot restore a service quickly if nobody knows what it does.

## What "Business Logic" Actually Means

In the industry we use "business logic" loosely. A policy check, a retry wrapper, a cache in front of a slow service: all of it ends up described as "business logic" in a design doc. The paper uses the term more precisely. Essential logic is what "expresses what is sometimes termed the 'business' logic": what must be true about the problem, independent of how the computer gets there.

Business logic is literally what is germane to the business. The paper's worked example is an estate agency (real estate): properties, offers, and the commission an agent earns based on the sale price band. My go-to example from the same domain is computing a mortgage payment. That is essential. It is, in a way, the whole point of the software. The cache that makes the mortgage page load in 50ms is not business logic, it is accidental complexity we take on for speed.

The authors define the line with a thought experiment. Imagine an ideal world with no performance concerns, and a language and infrastructure that give you everything you need. Any state or control flow you could drop in that world is **accidental**. What remains is **essential**. They then sort complexity into four types:

![Types of complexity within a system (Moseley and Marks, Table 2)](tar_pit_complexity_table.png)

And they lay out the architecture that follows from it:

![Recommended architecture: arrows show static references (Moseley and Marks, Figure 1)](tar_pit_architecture.png)

The arrows are the interesting part. Essential state references nothing. Essential logic references only essential state. Accidental state and control can reference both, but nothing references it. In practical terms, you could delete every cache, index and optimization, and the system would still be correct, "albeit possibly unacceptably slowly."

## Complexity Is the Price of Performance

Not all accidental complexity is bad. The paper acknowledges "accidental but useful" complexity, mostly added for performance. A cache is accidental by definition, and I would not ship many services without one.

The risk is in how it gets added. The authors warn about accidental complexity "particularly when introduced in an undisciplined manner," and they are blunt about designing for performance first:

> there can be no comparison between the difficulty of improving the performance of a slow system designed for simplicity and that of removing complexity from a complex system which was designed to be fast (and quite possibly isn't even that because of myriad inefficiencies hiding within its complexity).

The practical read is: adding complexity for performance is a fine trade, as long as you make it on purpose, keep it in its own box, and can remove it without changing the meaning of the system. Adding it in an undisciplined way is how a system ends up both complex and slow (I have the scars to prove it).

## Avoid and Separate

The authors' recommendations fit in two words:

- **Avoid**: "the overriding aim must be to avoid state and control where they are not absolutely and truly essential."
- **Separate**: what you can't avoid, keep apart from the rest of the system.

They are honest that this is not new: "There is nothing particularly profound in these recommendations, but they are worth stating because they are emphatically not the way most software is developed today." Twenty years later, that sentence still holds.

This is where the paper intersects beautifully with the earlier posts on this blog. Dijkstra's [layered architecture](the-structure-of-the-multiprogramming-system.html) is about separating responsibilities so each layer can be reasoned about on its own. Parnas's [information hiding](on%20the%20criteria%20to%20be%20used%20in%20decoposing%20systems%20into%20modules.html) is about hiding the decisions likely to change, and not designing the system as a flow chart. Moseley and Marks give the same idea a sharper edge: separate the essential from the accidental, and make the dependencies only go one way.

"Separate" is really a call for changeability. In the architecture above, changes to accidental state and control can never require a change to the essential logic. You can swap a cache, add an index, or rewrite the performance layer without touching what the business cares about. That is coordination cost you never pay. In Parnas's terms: when you design a system as a flowchart, you ignore the dependency arrows above and spread the same complexity through every step. No separation, no avoidance.

The authors also explain why this has to be the top design objective, not just one consideration among many:

> complexity breeds complexity and one or two early "compromises" can spell complexity disaster in the long run.

## Power Corrupts

This is my favorite section of the paper:

> in the absence of language-enforced guarantees (i.e. restrictions on the power of the language) mistakes (and abuses) will happen.

Their example is garbage collection: it is good precisely because it takes away the power of manual memory management. And the conclusion: "the more powerful a language (i.e. the more that is possible within the language), the harder it is to understand systems constructed in it."

Python is a good example. It is very powerful, with few guardrails: anything can be patched, wrapped, or reached into at runtime. "You can do anything with Python" is true, and that is exactly the problem. I am seeing examples of this regularly, and I don't think we should be upset that we got corrupted. It is what happens when the tool allows it.

The paper was written before AI agents that will just... write some code. An agent will happily use every bit of power the language gives it, and reproduce every Stack Overflow answer it learned from, encapsulation optional. So part of the developer role now is to put guardrails in place: type checking, linters, module boundaries that are enforced rather than suggested, and architecture rules the tooling checks for us. Restricting power on purpose is not bureaucracy. It is how we keep the system understandable.

## What to Do Monday Morning

- **Put back a guardrail.** Pick one: stricter type checking, an import rule between modules, a lint rule against monkey patching. Enforce it in CI where you can; otherwise in your agent instructions, in PR reviews, and in how the team talks about code. Not in a wiki page. (My favorite: pure functions with no side effects that return a `Result<T, E>` instead of raising exceptions.)
- **Don't rely on tests alone.** In code review, ask "can I reason about what this does?" before asking "is it covered?"
- **Check the arrows.** Does your essential logic import the cache, the queue client, or the retry library? That is a dependency going the wrong way.
- **Make performance complexity removable.** For every cache or optimization, ask: if I deleted it, would the system still be correct, just slower? If not, it is not separated.

## Related Papers

- [The Structure of the "THE"-Multiprogramming System](the-structure-of-the-multiprogramming-system.html)
- [On the Criteria to be Used in Decomposing Systems into Modules](on%20the%20criteria%20to%20be%20used%20in%20decoposing%20systems%20into%20modules.html)
- Moseley, B., & Marks, P. (2006). [Out of the Tar Pit](https://curtclifton.net/papers/MoseleyMarks06a.pdf)
