+++
date = '2026-12-11T10:00:00-07:00'
draft = false
title = 'Custom Software: How Long and How Much?'
tags = ['software-engineering', 'estimates', 'pricing']
summary = "A clear idea of what custom software should do still leaves many details open, and some only become clear once people use it. Quotes and hourly billing leave one side paying for that uncertainty. Testing early, keeping commitments small, and sharing the risk work better."
+++

Anyone considering custom software usually has a clear idea of what they want it to do, and wants to know how long it will take and what it will cost before spending a dollar. Engineers hear those questions all the time, and they're fair ones. But a clear idea of what someone wants their custom software to do still leaves many small questions about the details. Some of the details are already known to the people who run the business day to day, some are decisions nobody has made yet, and some only become clear once people start using the software. Finding them is the hardest part of building software, and it shapes how a project should be budgeted, and who should carry the risk when the plan changes.

## A Clear Idea Doesn't Settle the Details

Imagine a small hair salon owned by Rosa. Kim runs the front desk and answers the phone from nine to seven, and every morning there are a few voicemails from people who wanted an appointment the night before. Rosa calls a software engineer with a clear idea of what she wants: "I want my customers to book online, even after we close."

Picture one of those customers, Maya, once the site is live. Maya needs a haircut, and she's also thinking about highlights. One evening, she opens the salon's website, chooses highlights, and taps Thursday at 2:00. The screen says she's booked.

Maya is expecting a cut and maybe highlights, which could take most of the afternoon. But how long is the website holding her stylist's chair? Rosa knows highlights take longer than a cut. Nobody has told the website how much longer.

{{< figure src="/images/salon-cast.webp" alt="An illustration of a small, bright hair salon. From left to right: Sam, with curly, overgrown hair, an olive jacket, and a backpack, stands by the door looking at a phone. Rosa, the owner, stands with her arms crossed in a black apron with scissors in the pocket, her silver-streaked hair in a bun. Maya, with long dark hair and a gray sweater, sits in an armchair holding her phone, chin on her hand, looking thoughtful. Kim, in a coral cardigan, sits at the front desk on the phone with an appointment book open." caption="From left: Sam, Rosa, Maya, and Kim. The salon and everyone in it are fictional." >}}

## Some Details Are Already Known by the People Running the Business

Before anything gets built, Rosa and the engineer sit beside Kim and listen to her book appointments over the phone.

The first caller wants a trim. Kim checks which stylists are in on Thursday, finds one with half an hour open, and books it. A few checks, done in seconds, and she never mentions any of them to the caller.

Then a caller wants highlights. Kim asks two quick questions: how long is their hair, and do they want a cut too? Then she checks with the stylist before holding any time. A few highlights around the face might need an hour and a half. Long hair, full highlights, and a cut might take four hours. For one caller, 2:00 means part of the afternoon. For another, it means all of it.

{{< figure src="/images/salon-kim-phone.webp" alt="An illustration of Kim, the receptionist, in a coral cardigan, smiling as she talks on a corded phone, one hand resting on an open appointment book." caption="Kim asks a couple of quick questions before she books highlights. She's never written them down." >}}

Ask Kim about it afterward, and she might be a little surprised it needs explaining. Of course you ask about their hair. Rosa may never have noticed it either. Kim knows the questions, but they've never been written down, and software can't ask a question until someone notices it. That's why Rosa and the engineer watch her work.

## People Use Judgment. Software Needs Exact Rules.

When someone wants highlights, Kim knows to ask about their hair and check with the stylist before deciding how long to hold. A website can't check with anyone. Before the first customer books, the software needs a rule for how long to hold a stylist's chair for highlights.

Every option has a cost. Hold the longest time, and chairs sit empty when the highlights are quick. Hold the shortest, and the stylist runs into the next appointment. The engineer can explain what each option would take to build, but which trade-off the salon lives with is Rosa's call.

Rosa's answer: "Hold three hours for highlights. It should even out."

It's a reasonable guess, but it's still a guess. Fred Brooks wrote in [No Silver Bullet](https://cs.calvin.edu/courses/cs/262/kvlinden/references/brooksNoSilverBullet.html) that _"the hardest single part of building a software system is deciding precisely what to build."_[^brooks] Rosa knew what to build. _Precisely_ is the hard part. Brooks observed that a client usually _"does not know what questions must be answered,"_ and argued that nobody can fully pin down what a system should do _"before trying some versions of the product."_

## More Details Get Worked Out as People Use the Software

The next question is how to test the three-hour rule cheaply. The tempting move is to connect every stylist's calendar and every service on the menu, and launch. If the guess is wrong, all that wiring gets built around the wrong rule.

Instead, the engineer builds {{< sidenote "one working booking screen" >}}At Exalynt, we'd label a screen like this a Prototype, the first of our four [stability levels](https://readme.exalynt.com/how-it-works/stability-levels/). The label is part of what keeps early tests fast and cheap: everyone knows the screen is there to answer a question, not to be relied on yet.{{< /sidenote >}}: choose a cut or highlights, pick a day and time, get a confirmation, not yet tied into the rest of the salon. Kim asks two regular customers, Sam and Maya, to try it while she, Rosa, and the engineer watch.

Sam chooses a cut, picks Thursday at 2:00, and says, "Great, just a trim before my trip."

Maya chooses highlights, then stops. "Full highlights, I think? Or maybe just a few around my face. I'd kind of want to ask someone first." She picks the same time anyway.

Sam's booking is exactly right. Maya's isn't, and the reason surprises everyone, Kim included. On the phone, Kim's questions don't just size the appointment. They help callers decide what they want. The screen skips that conversation, so Maya is holding three hours for a plan she hasn't made yet. If she settles on full highlights and a cut, she'll need closer to four, and the 5:00 client will be left waiting. If she settles on just a few, her stylist could sit idle for an hour or more.

{{< figure src="/images/salon-trial.webp" alt="A two-panel illustration. On the left, Sam, with curly brown hair and an olive jacket, smiles while tapping a tablet. On the right, Maya, with long dark hair, holds a tablet showing a calendar and twirls a lock of her hair, looking up as if picturing a new color." caption="Same screen, same time: Sam knows he wants a trim, and Maya is still deciding what kind of highlights she wants." >}}

Now Rosa's three-hour rule has something to push against, and the problem isn't the number. Many customers who want highlights haven't decided exactly what they want until they talk to someone. After talking it through with the engineer, Rosa makes the call: customers book cuts online, and anyone who wants highlights starts with a short call from Kim, who helps them decide and holds the right amount of time. Nobody had noticed that part of Kim's job until a customer tried to book without her.

The engineer reworks the screen around that choice. A cut still goes straight to a time, and Sam sees: "Your haircut is Thursday at 2:00." Choosing highlights now asks for a phone number instead of a time. Maya leaves hers, and the screen tells her Kim will call the next morning to book her appointment.

Keeping both of those promises, Sam's 2:00 haircut and Maya's morning call, also takes work nobody had listed on day one. When Maya asks for a call, Kim has to actually see it, so the request needs to land somewhere she already checks every morning, like the voicemails. And because people still book by phone, the website has to check again before it confirms. Otherwise a caller and Sam could both claim the last Thursday opening, and one of them would find out at the front desk.

{{< aside >}}
Who knew one booking screen would turn up this many details? 😉
{{< /aside >}}

When Rosa and the engineer go over the reworked screen together, it looks nothing like what she described on day one, and neither of them could have written it down then. Every piece of it is something they worked out together along the way.

{{< figure src="/images/salon-checkpoint.webp" alt="An illustration of the engineer, seen from behind in glasses and a navy sweater, pointing at a booking calendar on a laptop. Rosa, in her black apron, rests her chin on her hand, weighing a decision, while Kim, in her coral cardigan, looks on with a smile." caption="Rosa, Kim, and the engineer go over the reworked booking screen together." >}}

## So Who Carries the Risk When the Plan Changes?

Each of those discoveries changed the work, and none of them was in anyone's plan in the beginning. That's what one of the [Agile principles](https://agilemanifesto.org/principles.html) means by welcoming changing requirements, even late in development.[^agile] It's also why nobody could have honestly put a number on Rosa's project up front. Owners and engineers usually agree on cost with a quote or with hourly billing, and each one puts that risk on a different side. Exalynt takes another approach, built to share that risk between both sides.

### Quotes

{{< subhead >}}Every assumption baked into the price{{< /subhead >}}

A quote offers to do agreed work for a stated price. To write one, the engineer has to settle every open question before building anything, so every assumption and unknown gets baked into the agreement. For the salon, that would have meant a fixed price built on "hold three hours for highlights," before anyone learned that many customers who want highlights haven't decided exactly what they want.

That's how a quote can burn both sides. The owner gets exactly what was agreed, and what was agreed is a stack of assumptions and decisions made before anyone watched a customer use the software. The owner can pay the full price and still end up with software that doesn't work the way customers do. Changing it means a new agreement and a new price. The engineer, meanwhile, has promised a price for work nobody fully understood. If it takes longer or costs more than expected, the engineer eats the difference. That's why a careful engineer adds extra to the quote from the start, and the owner pays for that cushion whether it's needed or not.

### Hourly Billing

{{< subhead >}}A blank check{{< /subhead >}}

Open-ended hourly billing goes the other way. The engineer bills for every hour worked until the owner says stop. That makes changing direction easy, because each new discovery just becomes more hours.

That flexibility takes a whole lot of trust, because it's close to a blank check. The owner pays for every hour, including the ones that go into dead ends, and the meter runs whether the work is going well or not. If the project takes longer or costs more than expected, the owner eats the difference. It doesn't serve the engineer well either. Hourly billing pays for time, not results, so an experienced engineer who solves a problem quickly earns less than one who takes longer to solve the same problem.

### Exalynt's Capacity Model

{{< subhead >}}Sharing the risk one week at a time{{< /subhead >}}

With a quote, the engineer pays for any work that takes longer than planned. With hourly billing, the owner does. Exalynt's capacity model is built to [share the risk](https://readme.exalynt.com/how-it-works/sharing-risk/).[^exalynt-risk] We sell engineering capacity in fixed-price weekly blocks.[^exalynt-capacity] Before each week, the owner knows its price and agrees with the engineer on a useful goal for it, such as "put a working booking screen in front of two customers."

{{< figure src="/images/capacity-blocks.webp" alt="Three figures of a person, filled with blue a quarter of the way, half of the way, and all the way. They are labeled Flex, about 10 hours, about a quarter of a week; Core, about 20 hours, about half a week; and Dedicated, about 40 hours, about a full week." caption="Exalynt's three block sizes. The hours give a sense of scale. They aren't billed or tracked." >}}

Unlike a quote, weekly blocks don't lock in day-one guesses. The [Agile Manifesto](https://agilemanifesto.org/) values _"customer collaboration over contract negotiation,"_[^manifesto] and weekly blocks put that into practice. Nothing has to be decided before anyone knows enough to decide it. The owner's first guess gets tested in the first week instead of written into a contract, and when customers change the plan, nobody renegotiates. What everyone learned simply becomes the goal for the next week. On the engineer's side, a fixed price covers one week, not the whole project's unknowns, so Exalynt can absorb extra effort inside a block.

And unlike hourly billing, there's no blank check: the owner risks only the week they bought, and if the work inside it takes more effort than planned, Exalynt absorbs it. When experience saves time, Exalynt keeps that benefit, so the engineer is rewarded for solving problems well, not for taking longer.

Each block has a fixed price, but the project as a whole doesn't. Its total is simply the blocks the owner chooses to buy. After each week, the owner decides whether to buy another and how big, or to stop and keep everything built so far.

## Budgeting Without a Fixed Total

That leaves the question every owner starts with: can the business afford this? A total promised on day one would be built on guesses, but the owner still deserves to know whether the project is within reach before spending the first dollar. That's what an estimate is for, and I think every engineer owes one to the people they work for. The engineer gives a rough cost and number of weeks for the work {{< underline >}}as it's understood today{{< /underline >}}, with the assumptions written beside them. For the salon, one of those assumptions was Rosa's first guess, that highlights always take three hours.

Robert C. Martin puts it this way in _The Clean Coder_: _"An estimate is not a number. An estimate is a distribution."_ To estimate how long a task will take, he uses three values: an optimistic one, a nominal one (the most likely outcome), and a pessimistic one. The spread between them shows how much is still uncertain in a way a single number can't. His reason for estimating at all fits the owner's question: a professional gives people enough to plan with, including when the work will probably be done and how far that could move.[^martin]

That uncertainty is biggest at the very start of a project. Barry Boehm estimated that a software estimate made at the very start of a project can be off by as much as a factor of four in either direction.[^boehm] Steve McConnell later named this the Cone of Uncertainty, and he's careful to point out that the cone doesn't narrow on its own.[^mcconnell] It narrows as people do the research and make the decisions that remove the unknowns, which is exactly the work owners and engineers do together.

At Exalynt, we apply the same idea to cost as well as time, with our own planning convention: [Low, Mid, and High](https://readme.exalynt.com/clients/project-estimates/).[^exalynt-estimates] The range runs from Low, if the work goes favorably, through Mid, if it goes as expected, to High, if reasonable complications turn up within the same scope. Each comes with a cost and a number of weeks, so the owner can see how both could vary. A practical way to use it is to plan around Mid and make sure High would still work for the business.

{{< figure src="/images/salon-estimate.webp" alt="An Exalynt estimate for Rosa's Salon's online booking project, shown at Core pace. Its one Focus, Online Booking, is sized M, with three notes: customers choose a cut or highlights, pick a day and time, then see a confirmation; it assumes a cut takes thirty minutes; and it assumes highlights always take three hours. The project estimate shows a most likely cost of about $7,500, ranging from about $5,625 at Low to about $11,250 at High, with a most likely timeline of about 2 weeks that could take 1½ to 3 weeks." caption="Rosa's estimate, written early on. Its range rests on her three-hour guess, written down as an assumption." >}}

An estimate only works if both sides see it for what it is: a sense of scale built on assumptions. It isn't a promise the owner can hold the engineer to, and it isn't a budget the engineer is entitled to spend. When working software shows something nobody pictured, an assumption has changed, and the estimate changes with it. That's also why High isn't a ceiling on what the owner might spend. It assumes the plan stays the same, and if the plan changes, so can the cost.

The range helps the owner decide whether to begin. The price of the first week says exactly what they're committing to now.

## Nobody Has to Know Everything Up Front

Rosa knew what she wanted, but like anyone starting a software project, she couldn't know on day one exactly how it should work. Some of the details are already known to the people who run the business day to day, some are decisions the owner has never needed to make, and some only become clear when customers use the software. None of that can be settled in a single meeting, and a price that pretends otherwise just leaves one side holding the risk.

What owners and engineers need instead is a way of working that expects the plan to change: test guesses early, keep commitments small, and share the risk. Each time they learn something new, the owner decides whether to keep going, change direction, or stop because the business has what it needs.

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
