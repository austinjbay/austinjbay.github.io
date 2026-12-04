---
title: "Let the product decline the guess"
subtitle: "A product that answers every time can look more capable while becoming less dependable."
description: "A practical abstention card for deciding when a product should answer, ask for more context, hand off, or stay quiet."
date: 2026-11-28
image: /assets/images/notebook.jpg
layout: post
---

There is a particular kind of product demo that almost always goes well.

Give the system a messy request. Watch it produce a recommendation, a category, a forecast, or a polished draft. Then try another. It answers again.

The empty state is gone. The queue is shorter. The product looks tireless.

I understand why growth teams like this. Every answer creates an event we can count. More recommendations viewed. More drafts accepted. More records classified. A product that declines to answer can look broken beside one that always has something to say.

But answering is not the same as helping.

Sometimes the input is too thin. Sometimes the case is unlike anything the system has seen. Sometimes the product has enough evidence for a useful suggestion but not enough for an automatic action. Sometimes a wrong answer costs much more than a quiet request for help.

My practical thesis is simple. **Answer rate is a product choice, not a neutral measure of capability. Growth teams should decide where the product is allowed to decline a guess, then measure whether lower coverage buys enough reliability to improve completed work and future use.**

That is not only an AI problem. Spam filters have long needed somewhere to put ambiguous mail. Medical screening separates a signal from a diagnosis. A seasoned support agent knows when to stop improvising and bring in someone with the right context. Good products need the same judgment.

## Coverage can hide inside a success metric

Imagine a product that reads incoming support messages and assigns each one to a team.

The first version classifies seventy percent of messages. The rest go to a shared queue because the message is too short, the customer is new, or two teams look equally plausible. The growth team wants a more complete first-run experience, so the next version always chooses a destination.

Assignment completion rises to one hundred percent.

That chart is technically correct and practically incomplete.

Some wrongly assigned messages are noticed quickly. Others wait in the wrong queue. A support lead moves them later. The customer repeats the request. The event that said complete happened before the work became harder.

The relevant trade is not incomplete assignment against complete assignment. It is the cost of asking, waiting, or handing off against the cost of a confident-looking mistake.

Machine learning researchers call one version of this a reject option. A classifier may abstain when uncertainty makes an error more costly than rejection. The underlying idea predates the current wave of generative products, and modern work still frames the decision around the relative costs of a wrong prediction and an abstention. [The Journal of Machine Learning Research describes that trade directly](https://www.jmlr.org/papers/v24/21-0048.html).

That framing matters because the right amount of abstention is not universal.

A music product can afford an odd recommendation. A payroll product should be much less adventurous about changing a tax category. The same underlying model may deserve a different product boundary when the action is reversible, private, cheap to inspect, or consequential.

NIST makes a related point in its guidance on trustworthy AI. Validity and reliability have to be understood for an intended use, and measurement should account for the severity of failures rather than treating every error alike. [The NIST guidance ties reliability to context and the consequences of failure](https://airc.nist.gov/airmf-resources/airmf/3-sec-characteristics/).

The growth question is not how to make the product answer everything.

It is where an answer creates more expected value than a well-designed refusal.

## Abstention needs a useful shape

Declining to guess does not have to mean showing an error and walking away.

The product can ask for one missing fact.

It can offer two plausible choices and explain the difference.

It can save the work and route the case to a person.

It can make a reversible suggestion without taking the action.

It can say that the evidence is thin and show the user how to continue manually.

Google's People and AI guidance treats low confidence as a state that should lead to an explanation and an alternative path, not merely a failed result. It also warns that numeric confidence displays can confuse people and should be tested for actual usefulness. [The guidance recommends explaining why a result is unavailable and providing a way forward](https://pair.withgoogle.com/chapter/errors-failing/). [Its trust guidance argues that confidence should help a person decide rather than decorate the output](https://pair.withgoogle.com/guidebook-v2/chapter/explainability-trust/).

That distinction is easy to miss. A product can expose a confidence score while still forcing the user to interpret it and repair the situation alone.

The job is not to display uncertainty.

The job is to turn uncertainty into the next sensible move.

## Keep an abstention card

Before expanding an automated answer to more users or more cases, I would put a small card beside the growth brief.

### The attempted job

- What the user is trying to finish
- What the product is proposing to infer, recommend, generate, or do
- The evidence available at the moment of the decision
- Whether the output is advice, a draft, or an action already taken

### The uncertain edge

- The cases where the evidence becomes thin or contradictory
- The people, languages, workflows, or conditions that are rare in the evaluation set
- What a plausible wrong answer looks like
- Whether the system can recognize those cases before it answers

### The cost exchange

- The user cost of a wrong answer
- The user cost of waiting or supplying more context
- How reversible and visible each mistake is
- Who absorbs the review, repair, or handoff work

### The graceful alternative

- Ask one clarifying question
- Offer a bounded set of choices
- Produce a draft without taking action
- Send the case to a person with the work preserved
- Stay quiet when no recommendation is better than noise

### The learning record

- Answer rate at the chosen boundary
- Correctness among the cases the product answers
- Successful completion after both answers and abstentions
- Repair time and repeated work after wrong answers
- Return behavior after each kind of outcome

This is deliberately lighter than a model card or a full risk review. Those artifacts serve broader governance and technical purposes. The abstention card is for a narrower product decision about how much territory a particular experience should claim.

It also keeps the team from treating every unanswered case as lost growth. An abstention that preserves the user's work and gets the case to the right place may be a better product outcome than an instant answer that sends the work backward.

## Write the boundary as a falsifiable bet

For the support-routing product, I would write the hypothesis this way.

> If the router asks for clarification or uses the shared queue for the least certain fifteen percent of new messages, correctly routed messages within one hour will increase by at least eight percentage points, while completed submissions will fall by no more than two percentage points and median handling time will not increase by more than ten minutes.

The hypothesis can be wrong in several useful ways.

Users may abandon when asked a follow-up question. The shared queue may become a neglected pile. The uncertainty score may fail to identify the mistakes that matter. The clarification may add work without improving the route. A lower answer rate is not inherently more responsible or more useful.

I would test this with a bounded randomized experiment among cases that the current system considers uncertain.

One group receives the current best guess. Another receives the proposed alternative, such as one clarifying question or a preserved handoff. Keep high-confidence cases on the existing path. Before launch, have people who understand the routing policy label a sample without seeing the product's choice. Use that sample to check whether the uncertainty boundary is finding genuinely difficult cases rather than merely unusual-looking ones.

The primary outcome should be correct routing within the promised window, not whether the product emitted an assignment. Guardrails should include submission completion, time to first useful response, manual moves, repeated customer messages, and workload in the shared queue. Review the outcomes by consequential case type, not only in aggregate.

This method is proportionate because it tests the disputed edge rather than withholding automation from everyone. It also compares two complete product paths. A blank failure state is not a fair test of abstention.

## Product judgment lives in the cost of being wrong

The threshold will not fall out of a model metric by itself.

Product judgment starts with consequence.

If a recommendation is cheap to ignore and easy to replace, wider coverage may be worth a little noise. If an automatic action is hard to notice, hard to reverse, or likely to affect another person, the product should demand stronger evidence. If a human handoff takes three days, abstention has a different cost than it does when the answer arrives in five minutes.

Judgment also means noticing who gets the smooth path. A single global threshold can create a polished experience for common cases and a corridor of refusals for everyone else. That is not a reason to force low-quality answers. It is a reason to inspect abstention rates and outcomes across relevant conditions, improve the missing evidence, and avoid presenting selective service as universal capability.

I would make the call with three questions.

- Is the product better able to identify uncertainty than the user is
- Does the alternative preserve momentum rather than merely transfer work
- Is the reliability gained worth the coverage surrendered for this job and this consequence

Those questions keep abstention from becoming either a moral badge or a convenient excuse for weak performance.

Sometimes the right decision is to answer more. Better data, a narrower job, or a reversible preview may make that safe and useful.

Sometimes the right decision is to ask.

Sometimes it is to hand off.

And sometimes the most honest product behavior is to leave a space where a guess would have been.

## The limits are part of the result

An uncertainty score is not truth. It can be badly calibrated, especially when real use differs from the evaluation data. Some systems can be confidently wrong. Human labels can also disagree, and a human fallback may be slower or less accurate than the automation it is meant to supervise.

The experiment will not settle the boundary forever. Case mix changes. Users learn what information the product needs. Operations teams improve or degrade. A threshold that works in one workflow may fail when the action becomes more consequential.

There is also a strategic limit. Too much abstention can prevent a product from gathering the feedback needed to improve. Too little can teach users that every output requires inspection. The card makes that tension visible. It does not remove it.

That is why I would revisit the boundary with fresh samples, especially after a model, policy, input source, or user population changes.

## Capability includes knowing when to stop

Mid-career product work has made me less impressed by experiences that never hesitate.

Part of that is scar tissue. I have seen completion metrics rise because the product made a choice on the user's behalf, only for the real work to reappear later in support queues, corrections, and quiet distrust.

But part of it is a more generous view of what a product can be.

A useful product does not have to perform certainty. It can recognize the edge of its evidence and still help the user move forward. That may look less magical in a demo. It often feels more dependable in a working week.

Growth teams should care about that difference.

An answer creates an event.

A well-placed abstention can preserve a relationship.
