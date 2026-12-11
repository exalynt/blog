+++
date = '2026-12-11T10:00:00-07:00'
draft = false
title = 'Why No One Can Say Exactly What Custom Software Will Cost'
tags = ['software-engineering', 'estimates', 'pricing']
summary = "The hardest part of building software is deciding precisely what to build, and much of that only becomes clear once people try it. Fixed quotes and hourly billing leave one side holding that risk. Sharing it one week at a time works better."
+++

Anyone considering custom software usually knows exactly what they want it to do, and wants to know what it will cost before spending a dollar. Engineers hear that question all the time, and it's a fair one. But a clear goal hides a lot of questions about how the software should behave in the everyday moments people handle without thinking. Some of the answers already live in someone's habits, some have never been decided, and some only show up once people try it. Finding them is the hardest part of building software, and it shapes how a project should be budgeted, and who should carry the risk when the plan changes.

## Knowing the Goal Isn't the Same as Knowing What to Build

Imagine a small hair salon owned by Rosa. Kim runs the front desk and answers the phone from nine to seven, and every morning there are a few voicemails from people who wanted an appointment the night before. Rosa calls a software engineer with a clear goal: "I want my customers to book online, even after we close."

Picture one of those customers, Maya, once the site is live. It's been too long since her last cut, and she's been wondering about trying highlights. One evening, she opens the salon's website and taps Thursday at 2:00. The screen says she's booked.

Now ask everyone what happens on Thursday at two. Maya expects to walk out looking different. Rosa expects a filled chair. The stylist, if anyone asked, would want to know whether this is a thirty-minute trim or an afternoon of color. Everyone agrees on the goal. Nobody has said what the appointment promises.

{{< figure src="/images/salon-cast.webp" alt="An illustration of a small, bright hair salon. From left to right: Sam, with curly, overgrown hair, an olive jacket, and a backpack, stands by the door looking at a phone. Rosa, the owner, stands with her arms crossed in a black apron with scissors in the pocket, her silver-streaked hair in a bun. Maya, with long dark hair and a gray sweater, sits in an armchair holding her phone, chin on her hand, looking thoughtful. Kim, in a coral cardigan, sits at the front desk on the phone with an appointment book open." caption="From left: Sam, Rosa, Maya, and Kim. The salon and everyone in it are fictional." >}}

## Some Answers Already Live in How People Work

Before anything gets built, Rosa and the engineer sit beside Kim and listen to her book appointments over the phone.

The first caller wants a trim. Kim checks which stylists are in on Thursday, finds one with half an hour open, and books it. A few checks, done in seconds, and she never mentions any of them to the caller.

Then a caller says they want a cut, "and maybe something different." This time Kim asks a question: "Just a cut, or color too?" If it's color, she books the stylist for most of the afternoon instead of half an hour. For one caller, 2:00 means thirty minutes in the chair. For the other, it means the stylist's whole afternoon.

{{< figure src="/images/salon-kim-phone.webp" alt="An illustration of Kim, the receptionist, in a coral cardigan, smiling as she talks on a corded phone, one hand resting on an open appointment book." caption="Kim asks about color whenever a caller hints at something new. She's never written that rule down." >}}

Ask Kim about it afterward, and she might be a little surprised it needs explaining. Of course you ask about color. Rosa may never have noticed it either. The rule lives in Kim's habits, not on paper, and software can't follow a rule until someone notices it. That's why Rosa and the engineer watch her work.

## Some Answers Don't Exist Until Someone Decides

Some questions don't have an answer anywhere in the salon yet.

On the phone, Kim can hear "maybe something different" and ask a follow-up. A website can't hear anything. Two customers who want very different things see the same Thursday at 2:00, and both can tap it.

That leaves Rosa and the engineer with a question neither can answer alone. Should customers be able to book color online, or should someone talk with them first?

The engineer can lay out the options, but the call is Rosa's, and she has never had to make it. Kim has been settling it one call at a time, with the customer on the line to clear things up. Rosa's honest answer is: "I don't know yet. I think most people just want a cut. Let's start there."

An honest guess she's willing to test is a far better start than a confident one. It's also what Fred Brooks was getting at in [No Silver Bullet](https://cs.calvin.edu/courses/cs/262/kvlinden/references/brooksNoSilverBullet.html) when he wrote that _"the hardest single part of building a software system is deciding precisely what to build."_[^brooks] Rosa knew what to build. _Precisely_ is the hard part. Few people ever have to think through their problem in that much detail, and Brooks argued that nobody can fully pin down what a system should do _"before trying some versions of the product."_

## The Rest Shows Up When People Try It

Starting with cuts is reasonable, so the next question is how to test it cheaply. The tempting move is to connect every stylist's calendar and every service on the menu, and launch. If the guess is wrong, all that wiring gets built around the wrong promise.

Instead, the engineer builds {{< sidenote "one working booking screen" >}}At Exalynt, we'd label a screen like this a Prototype, the first of our four [stability levels](https://readme.exalynt.com/how-it-works/stability-levels/). The label is part of what keeps early tests fast and cheap: everyone knows the screen is there to answer a question, not to be relied on yet.{{< /sidenote >}}: pick a day, pick a half-hour time, get a confirmation, not yet tied into the rest of the salon. Kim asks two regular customers, Sam and Maya, to try it while she, Rosa, and the engineer watch.

Sam picks Thursday at 2:00 and says, "Great, just a trim before my trip."

Maya picks the same time and says, "Perfect. And I'll ask about highlights while I'm there."

Both understood the screen, but only Sam's plan fits in thirty minutes.

{{< figure src="/images/salon-trial.webp" alt="A two-panel illustration. On the left, Sam, with curly brown hair and an olive jacket, smiles while tapping a tablet. On the right, Maya, with long dark hair, holds a tablet showing a calendar and twirls a lock of her hair, looking up as if picturing a new color." caption="Same screen, same time, two different plans: a quick trim for Sam, an afternoon of highlights for Maya." >}}

Now Rosa's first answer has something to push against. After talking it through with the engineer, Rosa makes the call: customers book cuts online, and anyone who wants color starts with a short call from Kim. That choice didn't exist on day one, and no amount of questioning would have found it.

The engineer reworks the screen around that choice. Before showing any times, it asks Kim's question: "Just a cut, or color too?" Sam chooses a cut and sees: "Your haircut is Thursday at 2:00." Maya chooses color, asks for a call from Kim, and sees when to expect it.

Keeping those promises also takes work nobody had listed on day one. Maya's request has to reach Kim wherever she already looks first thing in the morning. And because people still book by phone, the website has to check again before it confirms. Otherwise a caller and Sam could both claim the last Thursday opening, and one of them would find out at the front desk.

When Rosa and the engineer go over the reworked screen together, it looks nothing like what she described on day one, and neither of them could have written it down then. Every piece of it is something they worked out together along the way.

{{< figure src="/images/salon-checkpoint.webp" alt="An illustration of the engineer, seen from behind in glasses and a navy sweater, pointing at a booking calendar on a laptop. Rosa, in her black apron, rests her chin on her hand, weighing a decision, while Kim, in her coral cardigan, looks on with a smile." caption="Rosa, Kim, and the engineer go over the reworked booking screen together." >}}

## So Who Carries the Risk When the Plan Changes?

Each of those discoveries changed the work, and none of them was in anyone's plan on day one. That's what one of the [Agile principles](https://agilemanifesto.org/principles.html) means by welcoming changing requirements, even late in development.[^agile] It's also why nobody could have honestly put a number on Rosa's project up front. There are three common ways to buy software like this, and each one puts that risk somewhere different.

### Quotes

{{< subhead >}}Every assumption baked in{{< /subhead >}}

A quote offers to do agreed work for a stated price. To write one, the engineer has to settle every open question before building anything, so every assumption and unknown gets baked into the agreement. For the salon, that would have meant a fixed price built on "most people just want a cut," the guess the trial overturned.

That's how a quote can burn both sides. The owner gets exactly what was agreed, and what was agreed is a stack of assumptions and decisions made before anyone watched a customer use the software. The owner can pay the full price for something that doesn't fit how customers actually behave, and fixing it means going back to negotiate scope. The engineer, meanwhile, has promised a price for work nobody fully understood. If it takes longer or costs more than expected, the engineer eats the difference, and a careful one prices that risk in from the start.

### Hourly Billing

{{< subhead >}}A blank check{{< /subhead >}}

Open-ended hourly billing goes the other way. The engineer bills for every hour worked until the owner says stop, so changing direction is easy: each new discovery just becomes more hours.

That flexibility takes a whole lot of trust, because it's close to a blank check. The owner pays for every hour, including the ones that go into dead ends, and the meter runs whether the work is going well or not. If the project takes longer or costs more than expected, the owner eats the difference. It doesn't serve the engineer well either. Hourly billing pays for time, not results, so an experienced engineer who solves a problem quickly earns less than one who takes longer to solve the same problem.

### Exalynt's Capacity Model

{{< subhead >}}Sharing the risk one week at a time{{< /subhead >}}

A quote locks in day-one assumptions and leaves overruns with the engineer. Hourly billing leaves overruns with the owner. Exalynt's capacity model is built to [share the risk](https://readme.exalynt.com/how-it-works/sharing-risk/).[^exalynt-risk] We sell engineering capacity in fixed-price weekly blocks.[^exalynt-capacity] Before each week, the owner knows its price and agrees with the engineer on a useful goal for it, such as "put a working booking screen in front of two customers."

{{< figure src="/images/capacity-blocks.webp" alt="Three figures of a person, filled with blue a quarter of the way, half of the way, and all the way. They are labeled Flex, about 10 hours, about a quarter of a week; Core, about 20 hours, about half a week; and Dedicated, about 40 hours, about a full week." caption="Exalynt's three block sizes. The hours give a sense of scale. They aren't billed or tracked." >}}

That solves what goes wrong with a quote. The [Agile Manifesto](https://agilemanifesto.org/) values _"customer collaboration over contract negotiation,"_[^manifesto] and weekly blocks put that into practice. Nothing has to be decided before anyone knows enough to decide it. The owner's first guess gets tested in the first week instead of written into a contract, and when customers change the plan, nobody renegotiates. What everyone learned simply becomes the goal for the next week. On the engineer's side, a fixed price covers one week, not the whole project's unknowns, so Exalynt can absorb extra effort inside a block.

It also solves what goes wrong with hourly billing. There's no blank check: the owner risks only the week they bought, and if the work inside it takes more effort than planned, Exalynt absorbs it. When experience saves time, Exalynt keeps that benefit, so the engineer is rewarded for solving problems well, not for taking longer.

Each block has a fixed price, and what the whole project costs depends on the decisions that come after it. The owner can stop after any week and keep everything built so far.

## Budgeting Without a Fixed Total

That leaves the question every owner starts with: does this belong in the budget at all? A total promised on day one would be built on guesses, but the owner still deserves to know whether the project is within reach before spending the first dollar. That's what an estimate is for, and I think every engineer owes one to the people they work for. The engineer gives a rough cost and number of weeks for the work as it's understood today, with the assumptions written beside them. For the salon, one of those assumptions was Rosa's first answer, that most customers just want a cut.

Robert C. Martin puts it this way in _The Clean Coder_: _"An estimate is not a number. An estimate is a distribution."_ To estimate how long a task will take, he uses three values: an optimistic one, a nominal one (the most likely outcome), and a pessimistic one. The spread between them shows how much is still uncertain in a way a single number can't. His reason for estimating at all fits the owner's question: a professional gives people enough to plan with, including when the work will probably be done and how far that could move.[^martin]

That uncertainty has a shape, too. Barry Boehm estimated that a software estimate made at the very start of a project can be off by as much as a factor of four in either direction.[^boehm] Steve McConnell later named this the Cone of Uncertainty, and he's careful to point out that the cone doesn't narrow on its own.[^mcconnell] It narrows as people do the research and make the decisions that remove the unknowns, which is exactly the work owners and engineers do together.

At Exalynt, we apply the same idea to cost as well as time, with our own planning convention: [Low, Mid, and High](https://readme.exalynt.com/clients/project-estimates/).[^exalynt-estimates] The range runs from Low, if the work goes favorably, through Mid, if it goes as expected, to High, if reasonable complications turn up within the same scope. Each comes with a cost and a number of weeks, so the owner can see how both could vary. A practical way to use it is to plan around Mid and make sure High would still work for the business.

{{< figure src="/images/salon-estimate.webp" alt="An Exalynt estimate for Rosa's Salon's online booking project, shown at Core pace. Its one Focus, Online Booking, is sized M, with three notes: customers pick a day and a half-hour time, then see a confirmation; it assumes most customers just want to pick a time; and it assumes every online booking is a thirty-minute appointment. The project estimate shows a most likely cost of about $7,500, ranging from about $5,625 at Low to about $11,250 at High, with a most likely timeline of about 2 weeks that could take 1½ to 3 weeks." caption="Rosa's estimate from the first conversation. Its range rests on her first guess, written down as an assumption, and nothing on it mentions color." >}}

An estimate only works if both sides see it for what it is: a sense of scale built on assumptions. It isn't a promise the owner can hold the engineer to, and it isn't a budget the engineer is entitled to spend. When working software shows something nobody pictured, an assumption has changed, and the estimate changes with it. That's also why High isn't a ceiling on what the owner might spend. It describes the scope as written.

The range helps the owner decide whether to begin. The price of the first week says exactly what they're committing to now.

## Nobody Has to Know Everything Up Front

Rosa started with a clear goal and an honest "I don't know yet," and that was never the problem. Brooks was right that deciding precisely what to build is the hardest part of building software. Some of the answers live in people's habits, some are decisions the owner has never needed to make, and some only show up when customers use working software. None of that can be settled in a meeting on day one, and a price that pretends otherwise just leaves one side holding the risk.

What owners and engineers need instead is a way to keep discovering together as the answers show up: an honest range to budget around, a fixed price for the next week, and a regular checkpoint. At each one, they look together at what works, where a person still needs to step in, and what it would take to go further. Then the owner makes the call: keep going, change direction, or stop because the business already has what it needs.

On day one, Rosa's booking screen was a guess. A few weeks later, every choice in front of her was one she could actually make.

## References

The stability levels,[^exalynt-stability] the Low, Mid, and High estimate, and fixed-price weekly blocks are Exalynt's own. The Exalynt pages below describe each in full. Where an outside source is quoted, the words are theirs.

[^brooks]: Frederick P. Brooks Jr., [No Silver Bullet: Essence and Accidents of Software Engineering](https://doi.org/10.1109/MC.1987.1663532), _IEEE Computer_ 20(4), 1987. The quotations come from the sections on the conceptual essence of software and on requirements refinement and rapid prototyping.

[^exalynt-stability]: Exalynt, [Stability levels](https://readme.exalynt.com/how-it-works/stability-levels/). Source of the four levels, Prototype, Alpha, Beta, and GA, and of why labeling early work as a Prototype lets it be shown and tested quickly.

[^martin]: Robert C. Martin, _The Clean Coder: A Code of Conduct for Professional Programmers_, Prentice Hall, 2011, ISBN 978-0-13-708107-3, chapter 10, "Estimation." The quotation is on p. 138, the optimistic, nominal, and pessimistic values are on pp. 141–142, and why a professional gives estimates is on pp. 147–148.

[^exalynt-estimates]: Exalynt, [Project estimates](https://readme.exalynt.com/clients/project-estimates/). Source of what Low, Mid, and High mean, how to budget with them, and why an estimate isn't a quote.

[^agile]: Kent Beck et al., [Principles behind the Agile Manifesto](https://agilemanifesto.org/principles.html), 2001. The second principle: "Welcome changing requirements, even late in development."

[^exalynt-risk]: Exalynt, [Sharing risk](https://readme.exalynt.com/how-it-works/sharing-risk/). Source of how fixed-price blocks divide risk between the client and Exalynt, and of the comparison with hourly billing and whole-project quotes.

[^exalynt-capacity]: Exalynt, [Engineering Capacity](https://readme.exalynt.com/how-it-works/engineering-capacity/). Source of how Exalynt sells engineering capacity in fixed-price weekly blocks.

[^boehm]: Barry W. Boehm, _Software Engineering Economics_, Prentice Hall, 1981, p. 311. Boehm's early range was his own estimate, not a measured result.

[^mcconnell]: Steve McConnell, _Software Estimation: Demystifying the Black Art_, Microsoft Press, 2006, p. 38. McConnell first used the name "Cone of Uncertainty" in _Software Project Survival Guide_, Microsoft Press, 1997.

[^manifesto]: Kent Beck et al., [Manifesto for Agile Software Development](https://agilemanifesto.org/), 2001.
