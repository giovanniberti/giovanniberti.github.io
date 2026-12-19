---
title: "Sofware Quality in the age of LLMs"
date: 2026-12-19
image: clock.jpg
categories: [llms, software-quality, product]
draft: true
---

Let me begin by saying that I have a _mild_ obsession with software quality.
In my experience, great products can only stem from excellent engineering, and excellent engineering cannot happen without engineers always keeping at the front of their mind how they can make a system more understandable, maintainable, simple, flexible, scalable, testable, and observable. All of these properties look technical (because they are), but are the difference between long-term product success and failure.

What they induce is quick **and** effective product change: understandability, simplicity and maintainability are about understanding _what_ your product does and will do, scalability and flexibility are about _who_ is the target for your product, and testability and observability are the _how_ your product does what it should do (and spotting drifts between the two).
And software quality is where all of this starts (but not where it ends[^1]).
Unfortunately, AI has been ruining my days recently[^2].

Much of the discourse I'm seeing around coding agents (with a few [exceptions](https://mariozechner.at/posts/2026-03-25-thoughts-on-slowing-the-fuck-down/)) is around "speed", "removing bottlenecks", "1000x productivity". To me, this is completely backwards, as for software production:
1. either most of your problems were low value-add, and AI being able to solve them for you made that visible, or
2. you were being bottlenecked by a lack of understanding of your product, and AI lets you push to prod skipping the understanding part, or
3. you were writing unmaintainable code that required changing 20 different places for each and every feature or is very hard to understand, and AI is a very fast typer and can work with unintelligible code at computer speed.

Large scale refactors or code migrations don't come into this picture as they're not really software production but software (re)organization: they don't fundamentally change your product although they may still be high value.
I won't comment on the third point (I personally mentored people on code maintainability and believe that everyone can reach a very high bar if the culture is there[^3]), and for the first point there will always be some low-value-add work that will need to be done and be ok to delegate to an agent.

But the second point, which I feel is the crucial one, is where I'm completely at odds with most of the industry right now.
For most business software, code is a formalization of a business process. This may be as "simple"[^4] as a payment (what we're formalizing is two people exchanging pieces of paper) or as complex as finding the cheapest flight combination from city A to destination B. It is not a coincidence that we have a special name ("model" or "domain") for the core entities that form the language of the process we're formalizing: this is how we talk in code about the business at hand.
Now, there are a billion ways to formalize a given process (even if you restrict yourself to a single programming language), but all of it (even whether something warrants a name or not) amounts to emphasizing what's important and ignoring what isn't. For example: do we care about order for this collection of elements? Is `X` a first-class concept? Should `A` depend on `B` or not?[^5]
Here's the kicker: only when you have a deep understanding of your problem space you can know which is which! And only then you can map it into code in a way that takes into account the _language_ of the problem. When you have all of that, you have enough context to decide how to get the software quality properties I talked about in the beginning.

AI can be a great help in building this understanding, but it cannot replace it. And whether or not business people and engineers get it, how and how much you're willing to invest in software quality is a business decision. If AI is making business judgement calls for you, then why bother?

> Featured photo by [Lucas Santos](https://unsplash.com/photos/black-and-gold-chronograph-watch-huRn8ECqADI)


[^1]: There's also what I like to call _process_ quality, which looks at how the wider organization manages the SDLC pipeline from idea to production, and how other processes adjacent to software production are handled (e.g. performance reviews, operational work, oncall, etc.). A few easy questions on these may be: how is oncall alarm frequency being reduced? How frequently is automation being implemented for routine operational work? For non-routine work, is observability increasing to make it more amenable to automation (or at least make it easier for human operators and agents)? How is performance evaluated and what is being done to increase it?

[^2]: I'm ignoring on purpose the social and environmental implications of LLMs and their industry. In a ~~perfect~~  better world, we would have pushed for local models being deployed widely and most high-end laptops would have the capabilities and hardware to deliver a DevEx comparable to using AI agents from LLM providers as we do today.

[^3]: Culture mostly boils down on shared values e.g. what is a "good" rollback rate, what's a sustainable frequency of a piece of code needing rework, how important is is being able to provide clarity to colleagues and stakeholders, etc.

[^4]: as a first order mental model

[^5]: I'm getting very abstract here, I know.
