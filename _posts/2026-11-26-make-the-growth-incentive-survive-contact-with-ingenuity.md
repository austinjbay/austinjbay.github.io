---
title: "Make the growth incentive survive contact with ingenuity"
subtitle: "A reward changes the product people are choosing, so test the behavior it buys before scaling the offer."
description: "A growth PM field note on incentive design, promotion abuse, and an exploit map for separating useful participation from reward harvesting."
date: 2026-11-26
image: /assets/images/notebook.jpg
layout: post
---

I used to think of a promotional reward as an accelerant.

The product already had a useful behavior. A credit, discount, or referral bonus simply gave people another reason to do it sooner.

That view is too tidy.

The moment we attach something valuable to an action, we create a second product. One product helps someone do a job. The other converts an action into a reward. Most people may still want the first one. A resourceful minority will study the second one with more care than our team ever did.

This is how a generous free credit becomes a collection of disposable accounts. It is how a referral program acquires pairs who know each other only long enough to collect the bonus. It is how a marketplace incentive fills a category with listings that technically qualify and practically help nobody.

The uncomfortable growth lesson is not merely that fraud exists. It is that incentives alter who arrives, what they optimize, and which product rules become worth exploring.

## A reward is part of the product mechanics

We often separate incentive design from product design.

Growth chooses the offer. Marketing writes the message. Finance approves a budget. Risk arrives later with limits and review rules. The product team watches redemptions and hopes that paid conversion will sort everything out.

But an incentive is not decoration around the journey. It changes the journey's payoff.

Economists have a useful name for one version of this problem. A principal wants an agent to act on its behalf, but the two parties do not have identical goals or information. I do not need to turn a referral program into a graduate seminar to find the practical point. The action we can cheaply count may not be the outcome we meant to buy.

A signup is easy to verify. A new customer who received enough value to stay is slower and more expensive to verify. That gap is an invitation to optimize the proxy.

Security teams see the same shape from another angle. The [OWASP Business Logic Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Security_Cheat_Sheet.html) describes flaws where software follows its programmed workflow while the workflow fails the actual business need. Its examples include self-referrals, repeated signup rewards, and coupon stacking. Nothing has to look broken on the screen. The feature can work exactly as specified and still dispense value for behavior the business never wanted.

That is why I would bring someone from risk or security into incentive design before launch, not after a suspicious spike. They are not there to make growth timid. They are there to help us describe the product we are actually creating.

## Ingenuity follows the shortest path to value

Imagine a scheduling product offering both people a twenty-dollar credit when a referred customer holds a first paid appointment.

The intended story is attractive. A happy professional recommends the product. A colleague tries it with a real client. Both discover value and the product earns a credible new relationship.

The mechanical story is different. Create two accounts. Schedule the cheapest qualifying appointment. Move the reward somewhere useful. Repeat with whatever identities and payment methods the rules accept.

The team can respond by adding more identity checks. Some will be necessary. Yet detection alone is not the most interesting product question.

The better question is why the shortest path to the reward diverges so sharply from the shortest path to durable customer value.

The [U.S. Government Accountability Office fraud risk framework](https://www.gao.gov/products/gao-15-593sp) recommends a strategic approach that covers prevention, detection, response, monitoring, and feedback. It was written for federal programs, not product-led growth. The useful connection is that a valuable program should be designed around foreseeable incentives rather than waiting for confirmed losses to prove that a risk was real.

For a growth PM, prevention can mean changing what qualifies.

Perhaps the credit is earned after the referred customer completes several paid appointments with distinct clients. Perhaps it covers product fees rather than becoming cash. Perhaps the referrer earns the benefit only when the new customer reaches the behavior associated with receiving value. Each choice has costs. A later reward is less immediate. A narrow reward may be less motivating. A demanding condition can exclude legitimate users with a slower start.

The answer is not maximum friction. It is better alignment between the event that releases value and the outcome the company hopes to create.

## Keep an incentive exploit map

Before launching an offer, I would put one working page in front of growth, finance, support, data, and security.

The page begins with the intended exchange.

- The valuable behavior we want more often
- The person whose behavior should change
- The benefit they receive
- The earliest evidence that the behavior created real product value
- The maximum amount we are willing to spend for that outcome

Then it describes the mechanical exchange.

- The exact event that qualifies
- The exact moment the reward becomes usable
- Every account, identity, device, payment instrument, or relationship involved
- The cheapest legitimate-looking path through the rules
- The largest reward one person could extract if every written rule were followed literally

Then comes the adversarial pass.

- How one person could appear to be several people
- How several people could coordinate only to collect the benefit
- Which action can be repeated, reversed, or performed out of order
- Which cost the company absorbs before useful customer behavior appears
- Which controls would burden an honest participant and which would mainly burden repetition

The last section protects the learning.

- Genuine value created per reward issued
- Reward cost and investigation cost
- Suspicious clusters and confirmed abuse
- False declines among people who appear legitimate
- The decision that would pause, narrow, or expand the offer

I call this an incentive exploit map.

It should include the easiest exploit even when the exploit feels embarrassing. Especially then. Teams write weak maps when they treat ingenuity as a character flaw rather than a predictable response to a payoff.

The same [OWASP business logic guidance](https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Security_Cheat_Sheet.html) recommends tests built around the rules rather than the implementation. That idea travels well into growth planning. If the program assumes that a referrer and a new customer are different humans, that a qualifying purchase is economically real, or that a reward cannot be earned twice from the same relationship, those assumptions deserve executable tests and observable events.

## Test the qualification rule before the headline offer

For the scheduling product, my hypothesis would read this way.

> If referral credit becomes available only after the new customer completes three paid appointments with at least two distinct clients, confirmed reward harvesting will fall by at least half while the share of referred customers who complete a paid appointment in their second month will not fall by more than ten percent, because the qualifying event will be harder to manufacture without excluding most customers who are beginning real work.

The statement is falsifiable in both directions. The stricter rule could fail to reduce abuse. It could also reduce abuse while damaging legitimate participation enough to make the program worse.

I would not expose the entire customer base while learning that.

Start with a limited, randomly assigned share of eligible referrers in markets where the team can investigate outcomes reliably. The comparison offer releases the reward after the first paid appointment. The treatment uses the later qualification rule. Keep the message, reward amount, eligibility, and observation period the same.

Measure referred customers who reach the later valuable behavior, not only people who start the referral flow. Add total reward cost, contribution after rewards, suspicious relationship clusters, confirmed abuse, support contacts, and the share of legitimate participants whose rewards are delayed or denied. Review a sample of both flagged and unflagged cases. A detection rule cannot estimate its own blind spots.

The experiment should use a prewritten stopping rule for concentrated loss or a material increase in false declines. Some attacks spread too quickly for the elegance of a fixed test horizon. That is a reason to start small, instrument the money movement, and review early. It is not a reason to call any early wobble a final result.

The strongest outcome may be a smaller program that creates more real customers per dollar. A decline in raw referrals would not automatically be a loss. The offer was never supposed to purchase referral events. It was supposed to create useful new product relationships.

## Controls can create their own growth failure

There is a lazy version of this argument that ends with more verification.

That can be just as damaging as ignoring abuse.

A person using a shared family device can look like a duplicate. A new business may have little history. Coworkers may share a payment method for ordinary reasons. A small community can produce dense relationship patterns without coordinating against the program.

If we count only blocked rewards, the harshest control will look excellent.

This is why the exploit map keeps false declines and honest-user burden beside loss. A risk system is making product decisions about who gets value and when. It needs an appeal path, review samples, and a way to distinguish uncertainty from guilt. The job is not to eliminate every bad redemption at any cost. The job is to improve the economics of genuine growth without making ordinary customers prove they are innocent at every turn.

There is also a subtler failure. Teams can make qualification so late that the incentive no longer changes behavior. A reward delivered months after the difficult action may be financially sound and behaviorally irrelevant.

The design space sits between two bad endpoints. Release value so early that the proxy is cheap to manufacture, or release it so late that the reward cannot motivate the intended action.

That is a product problem worth testing.

## Buy the behavior you mean to grow

Incentives are appealing because they make growth feel direct.

Do this and get that.

The customer can understand it. The team can measure it. A budget can be attached to it. The line on the dashboard often moves quickly.

But clarity of exchange is not the same as alignment of outcome.

Every reward teaches people what the system values. Some will follow the spirit. Some will follow the exact words. A few will explore the boundaries with impressive patience. Product teams do not get to choose only the first group.

I still believe incentives can help a useful behavior begin. I am simply less willing to treat the qualification event as paperwork.

Map the payoff. Walk the cheapest path. Test the rules against a motivated person who wants the reward more than the product.

Then decide whether the program is buying growth or merely buying compliance with its own mechanics.
