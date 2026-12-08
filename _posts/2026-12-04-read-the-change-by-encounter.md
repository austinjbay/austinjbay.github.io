---
title: "Read the change by encounter, not by average"
subtitle: "A product can be harder on first use and better after practice. One blended result can hide both truths."
description: "A growth Product field note on learning curves, changing treatment effects, and a compact adaptation curve for finding when a harder product becomes a better one."
date: 2026-12-04
image: /assets/images/notebook.jpg
layout: post
---

Some product changes ask users to be briefly worse at something.

A new editor replaces a row of familiar buttons with a command palette. The first task takes longer. A few people make errors. By the fifth real task, the same interface may let them work with less hunting and fewer interruptions.

The usual experiment readout blends those encounters together. It may report a small loss and hide a later gain. It may report a small gain and hide how rough the first meeting was. The answer depends on how many early and practiced encounters happen to be in the sample.

That average is mathematically valid and often productively vague.

Growth teams are used to asking whether a change works and for whom. We should sometimes ask when in the user's experience it starts to work. Not after seven days or during a particular business cycle. After how many meaningful chances to perform the changed task.

## Practice can change the product effect

Learning curves give this problem a useful shape.

Research on skill acquisition has long found that performance changes with practice, often quickly at first and then more slowly. The exact mathematical form is contested. Work comparing individual learning series found that aggregation can make a power curve look more convincing than it is for an individual learner. [The underlying lesson is that practice changes performance while a smooth group average can conceal different paths](https://pubmed.ncbi.nlm.nih.gov/25711183/).

That is close to what happens in a product experiment. We do not observe one fixed treatment effect. We observe a change meeting people at different points on an adaptation curve.

Microsoft's experimentation guidance describes product effects that change over time, including changes that look bad initially while users adjust and improve later. It also warns that learning is not the only reason a trend moves. [A changing effect needs diagnosis rather than an automatic novelty story](https://www.microsoft.com/en-us/research/articles/external-validity-of-online-experiments-can-we-predict-the-future/).

Encounter count can make that diagnosis sharper than elapsed time. A person can have the new editor for two weeks and use it once. Another can complete six editing tasks on the first afternoon. Calendar time calls the first person experienced and the second person new. Their hands tell a different story.

The meaningful unit is not every page view. It is an encounter in which the relevant job was present and the user had a fair chance to use the changed product. Opening an editor to copy a title is not necessarily practice with reorganizing a document. Leaving a tab open overnight is not another encounter.

This also means the story cannot be reduced to exposure. Seeing a tooltip five times is not the same as attempting the work five times. Practice belongs to the job, not the impression counter.

## Keep a compact adaptation curve

I would put a small table beside the experiment scorecard.

| Encounter band | What the user is learning | Success | Effort | Treatment difference | Reach |
| --- | --- | --- | --- | --- | --- |
| First | Finding the new way to act |  |  |  |  |
| Second and third | Recalling and correcting |  |  |  |  |
| Fourth through sixth | Performing with less search |  |  |  |  |
| Seventh and later | Working in a practiced state |  |  |  |  |

Success should be the real task outcome. Effort can be completion time, reversals, help opens, or another behavior that reflects difficulty without pretending to read the user's mind. Treatment difference is the gap from control within the predeclared band. Reach is the share of every originally assigned user who had an opportunity in that band.

The band edges should come from the task, prior usage patterns, or a small pilot before the result is known. Four rows are usually enough. Tiny bands invite noise and convenient storytelling.

The reach column earns its place because practiced users are selected survivors. People who make it to a seventh encounter can differ from people who leave after one, and the change itself may affect who returns. A beautiful late curve among a shrinking group is not proof that the rollout helps the population. It is a reason to understand both the later experience and the path that gets people there.

The artifact is deliberately less ambitious than a fitted learning model. Most teams first need to see the shape, the uncertainty, and the missing people. They do not need to argue about whether adaptation follows a power or exponential function.

## Write the crossover before looking for it

For the editor change, I would write the hypothesis this way.

> We believe the command palette will reduce successful document reorganization by at least four percentage points on the first meaningful encounter, then exceed the current editor by at least six points from the fourth through sixth encounters, because users will initially search for actions but will later retrieve commands with less visual hunting. We will reject the crossover claim if either bound is missed or if fewer users reach the later band under treatment.

This is uncomfortable in a useful way. The team has admitted an expected early cost. It has named where the benefit should cross the control. It has also refused to celebrate later fluency if the product drives away too many people before they acquire it.

A crossover is not guaranteed merely because a design is unfamiliar. Users may never adapt. The later gain may be too small to repay the early loss. The supposed learning curve may actually be different kinds of users arriving in each band. Each outcome changes the product decision.

## Randomize once and read by predeclared bands

The proportionate test is still a randomized product experiment.

Randomly assign eligible users to the current editor or the command palette before their next document reorganization. Keep that original assignment for the whole study. Define a meaningful encounter using conditions available in both variants, such as opening an existing document and moving or restructuring content. Instrument that opportunity in control as carefully as in treatment.

Before launch, declare the encounter bands, the early-cost bound, the later-benefit bound, the outcome window within each encounter, and a minimum number of users needed in the later band. Choose a study population that already performs the job often enough to make later encounters plausible. This is a focused learning study, not an excuse to hold every user in an uncertain experience indefinitely.

Read the result in two layers.

The decision layer keeps every originally assigned user. For each band, count successful outcomes and harmful outcomes against the full assigned cohort, while reporting the share that reached the band. This preserves the business consequence of both performance and return. Also report cumulative success through each band so a late improvement cannot erase an unrecovered early loss.

The diagnostic layer looks among users who had a shared opportunity in the band. Compare task success, time, errors, reversals, and help use by original assignment. Label this comparison honestly. Because reaching a later encounter happens after assignment, it can help explain adaptation but cannot by itself identify the causal effect for practiced users.

The statistical test should estimate the assignment difference in each predeclared band and the interaction between assignment and band. A credible crossover needs both the direction change and reasonable uncertainty around it. One red point followed by one green point is not a learning curve.

Longer experiments bring their own traps. Microsoft's work on long-running online tests documents cookie stability, survivorship bias, selection bias, and perceived trends that can distort the story. [The recommendation is to investigate the trend rather than grant duration automatic authority](https://www.microsoft.com/en-us/research/publication/pitfalls-of-long-term-online-controlled-experiments/). Stable instrumentation and the concurrent control still matter at every encounter.

If later-band reach is too low, stop short of the crossover claim. Interview early leavers, review session traces with consent, and run a small task study to learn whether the obstacle is discoverability, memory, or the underlying interaction. That is a proportionate investigation, not evidence that the missing late gain exists.

## This is a learning question, not a patience argument

Several familiar growth stories can resemble this one from a distance.

This is not a map of the old routine a user must abandon. The question remains even for a first-time user with no prior workflow. It is not about removing a prompt, increasing treatment intensity, changing the order of steps, or waiting for a business outcome to mature. Those can all change results, but none tells us whether performance changes with successive attempts at the same meaningful job.

It is also not permission to dismiss first-use harm as a switching cost. The early loss is part of the product. A team can respond with a reversible first run, better action labels, a practice space, or a narrower launch to frequent users. The adaptation curve helps size that obligation. It does not make the obligation disappear.

This distinction matters because growth teams often optimize the doorway and the destination separately. Acquisition and onboarding own the first encounter. Core product owns the practiced experience. The blended experiment sits between them and makes an awkward compromise look neutral.

Sometimes the right product is easier immediately and stays easier. Sometimes a small, recoverable learning cost buys a meaningfully better way to work. The craft is knowing which case we have before the average chooses for us.

Read the first attempt with empathy. Read the practiced attempts with discipline. Keep the people who never got there in the result.
