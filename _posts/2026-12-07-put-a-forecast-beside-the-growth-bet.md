---
title: "Put a forecast beside the growth bet"
subtitle: "A hypothesis explains why something might work. A forecast makes the team say how much it expects and how surprised it is willing to be."
description: "A practical field note on forecasting growth bets, using reference classes, and learning from the size of the miss."
date: 2026-12-07
image: /assets/images/notebook.jpg
layout: post
---

I have sat through plenty of experiment reviews where everyone remembered believing in the idea and nobody remembered how strongly.

The test moved first-week project creation from 31 percent to 32 percent. One person called it encouraging. Another called it immaterial. Someone said the result was roughly what we expected.

That last sentence usually bothers me.

Before the result arrived, the team had a mechanism, a mockup, and a hypothesis. It did not have a recorded estimate of the likely effect. “We think this will increase activation” was precise enough to approve the work and loose enough to survive almost any outcome.

A hypothesis and a forecast do different jobs. The hypothesis says what should happen and why. The forecast says how much we expect, over what period, and with what confidence. One makes the causal story inspectable. The other makes our judgment inspectable.

Growth teams need both.

## The missing claim is usually magnitude

Imagine a planning tool where new workspace owners often leave a project with one unresolved decision. Interviews suggest that people intend to return but lose the thread, so the team proposes a weekly digest that names the open decision and links back to the project.

The hypothesis is reasonable.

> If new workspace owners receive a weekly digest that names their open decision, then more of them will return to the project within seven days, because the message makes the unfinished work specific enough to resume.

That statement can be false. It names a user, a behavior, a period, and a mechanism. It still leaves a large practical question unanswered.

Does the team expect a lift of half a percentage point or five points. Either could support the words “more of them.” Only one may justify design time, added surface area, and a permanent detour in onboarding.

I used to treat the estimate as finance theater that teams performed for a roadmap. Now I think it is part of the craft. A magnitude forecast reveals whether the proposed mechanism is strong enough to matter. It also gives the team something more useful to learn than win, lose, or flat.

If we expected five points and saw half a point, a statistically credible result would still be a large miss in our understanding. If we expected half a point and saw five, the happy surprise should make us curious. Perhaps the example did more than clarify the model. Perhaps it selected an easier project, changed the kind of people who continued, or moved behavior we did not intend to move.

The distance between forecast and outcome is product evidence.

## Weather forecasters keep the receipt

Meteorology has a useful discipline here. A probability of rain is not judged by whether rain happened on one particular Tuesday. A forecast of 70 percent can be sensible on a dry day. Its quality becomes visible across many comparable forecasts. Among events assigned that probability, the outcome should occur at roughly that rate.

A National Weather Service technical note on [forecast skill using the Brier score](https://repository.library.noaa.gov/view/noaa/33800/noaa_33800_DS1.pdf) describes a widely used error measure based on the distance between forecast probabilities and observed outcomes. Product bets are not weather systems, and most teams will never have enough similar tests to justify a sophisticated score. The useful habit is smaller. State confidence before the outcome, preserve the statement, and check whether repeated confidence earns its language.

Public investment appraisal approaches the same problem from another direction. Teams close to a proposal can build a detailed inside story for why this project will outperform. The UK government's [Green Book guidance](https://www.gov.uk/government/publications/the-green-book--2/the-green-book-2026) recommends comparing estimates with results from similar past proposals and measuring historical forecast errors when adjusting for optimism. A signup experiment is not a rail project. The transferable lesson is that details about the current plan should not erase the base rate from prior work.

Those domains contribute different pieces. Forecast verification asks whether stated confidence matches outcomes over time. Reference classes ask whether the current estimate respects comparable history. Together they create a useful check on a team that has spent two weeks getting emotionally close to its own idea.

They do not turn judgment into a formula. They make judgment leave a trail.

## Keep a small forecast card

I would put a forecast card beside the experiment brief, not add a forecasting ceremony to every copy change.

| Field | What to record |
| --- | --- |
| Decision | The choice this result could change |
| Outcome | One behavior and the period in which it must happen |
| Current level | The recent baseline for the eligible population |
| Expected range | The absolute change the team considers most plausible |
| Confidence | The chance the true effect clears the decision threshold |
| Reference set | The most comparable prior bets and how they performed |
| Mechanism | The reason this change should produce that size of movement |
| Miss lesson | What a much smaller or larger result would challenge |

For the weekly-digest example, the card might say that the current seven-day return rate is 31 percent. Comparable lifecycle messages have moved it by zero to one percentage point. The team expects an absolute lift between 0.5 and 1.5 points and assigns a 60 percent chance that the true lift clears one point. A result below zero would weaken the resumption mechanism. A result above three points would trigger a closer look at which projects people returned to and what they did next.

The numbers will not be pure. That is not the standard. The standard is that they are written before the result, expressed in absolute terms, and connected to evidence the team can name.

I prefer a range to a single decimal because precision can outrun knowledge. Metrology is explicit about reporting a result together with its uncertainty. The [NIST guidance on measurement uncertainty](https://www.nist.gov/system/files/documents/2017/05/09/tn1297s.pdf) is meant for physical measurements, not growth estimates, but it supports a modest product principle. A number without its uncertainty tells an incomplete story.

## Run a test sized to the decision

The learning plan should be proportionate to the choice. For the weekly-digest example, I would first review the last six reasonably similar lifecycle messages. I would record their predicted and observed absolute effects if predictions exist, and their observed effects if they do not. A thin reference set is still better than an invented category, as long as the card admits that it is thin.

Then I would randomly send eligible new workspace owners either the existing generic digest or the version that names the open decision. The primary outcome would be returning to the project and resolving or revising that decision within seven days. Project opens would be a secondary outcome, along with unsubscribes and whether the next action changes user-authored work rather than merely dismissing the reminder.

The falsifiable forecast would read this way.

> Among eligible new workspace owners, naming the open decision in the weekly digest will increase seven-day project return by at least one absolute percentage point relative to the generic digest, because a specific unfinished decision is easier to resume than a general reminder.

Before launch, the analyst would estimate the sample required to distinguish the one-point threshold from ordinary variation at the team's chosen error rates. If normal traffic cannot support that sample in a reasonable period, I would not pretend a smaller test can answer the same question. I would either accept a larger decision threshold, use the test as directional research, or choose a cheaper intervention.

I would ship broadly if the estimated lift clears one point, the interval around it excludes a meaningful decline, and unsubscribes do not rise by more than one point. I would reject the change if the estimate is below zero or if unsubscribes cross that downside boundary. An estimate between zero and one point would not earn permanent message complexity. It could still justify a narrower follow-up if observed behavior shows that specificity helps a particular job in a way the aggregate test was not designed to settle.

Those criteria are intentionally ordinary. The forecast card is not a substitute for sound analysis. It is a record of what the team thought the analysis would find and what result was worth acting on.

## The miss needs a fair hearing

Forecasts can make a team perform certainty instead of improving judgment. A senior person's estimate can become a target. People can choose an easy reference set, quietly revise the card, or punish accurate pessimism while rewarding lucky optimism. If that happens, the artifact will produce cleaner numbers and worse thinking.

I would keep individual names off the card and treat the estimate as the team's current view. I would review batches of forecasts, not create a leaderboard from a handful of noisy bets. Most importantly, I would reward a useful update. The point is not to prove that the team should have known. It is to notice where its model of user behavior repeatedly runs hot or cold.

Some bets also resist honest quantification. A new category, a low-frequency enterprise workflow, or a change with strong network effects may have no defensible reference set. Write that down. A candidly wide range is more useful than borrowed precision, and sometimes the right forecast is that the available evidence cannot support a narrow one.

Mid-career product judgment is often described as pattern recognition. I think that description is incomplete. Experience gives us patterns, but it also gives us polished stories for why this time is different. Judgment improves when we keep the old estimate close enough to meet the new result.

Write the hypothesis for the mechanism.

Write the forecast for the magnitude.

Then let the miss teach you something neither statement could teach alone.
