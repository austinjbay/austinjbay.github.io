---
title: "Give every growth claim somewhere it should not move"
subtitle: "A negative control can tell you when a convincing lift is really weather, instrumentation, or selection wearing the experiment's clothes."
description: "A practical guide to using negative controls in growth Product work before a plausible result becomes a confident story."
date: 2026-12-03
image: /assets/images/notebook.jpg
layout: post
---

A good growth result usually arrives with a tidy explanation.

The new setup checklist increased activation because it made the next step clearer. The annual-plan message improved conversion because it made the savings concrete. The reactivation campaign brought people back because it reminded them about unfinished work.

Sometimes that is exactly what happened.

Sometimes everything moved that Tuesday.

A billing migration changed event timing. A holiday brought unusually motivated buyers. The mobile release logged sessions twice. The campaign audience had already started returning before the message arrived. The result still looks plausible because the product change and the metric point in the same direction.

Plausibility is useful. It is not much of a debugging tool.

I have started wanting one more thing beside an important growth claim. I want somewhere the claimed effect should not appear. If the result shows up there too, the clean story has to wait.

That somewhere is a negative control.

## A control can challenge the story rather than decorate the chart

Laboratory scientists often repeat an assay under conditions where no effect should occur. If the supposedly inactive sample produces the same response, they do not celebrate two wins. They look for contamination, a broken instrument, or a mechanism they misunderstood.

Epidemiology has developed the same instinct for messier settings. Marc Lipsitch, Eric Tchetgen Tchetgen, and Ted Cohen describe negative controls as variables selected to detect confounding, mismeasurement, selection, and other noncausal explanations. Their useful move is not merely to add another outcome. It is to choose one that shares the suspected source of bias while sitting outside the proposed causal path. [Their paper distinguishes negative control outcomes from negative control exposures](https://pmc.ncbi.nlm.nih.gov/articles/PMC3053408/).

That distinction travels well into growth Product work.

Suppose a team launches a redesigned import flow for desktop users. Successful imports rise. The proposed mechanism says clearer field matching helped people complete a difficult setup task.

An unrelated billing-page view is not a useful negative control just because it is unrelated. It may share nothing with the way import completion was measured.

A better candidate might be completion of an unchanged desktop export flow. It uses the same session identity, client event pipeline, release window, and broad user mix. The import redesign should not improve export completion. If both jump on the release date, the team has a reason to inspect logging or traffic composition before crediting the new matching interface.

The craft is in finding a measure that shares the weather but not the mechanism.

## Growth systems produce convincing weather

I used to think of a false positive mostly as a statistics problem. A noisy estimate crosses a threshold and gets mistaken for a real effect.

That happens. Product systems create more textured mistakes too.

Acquisition mix changes while a test is running. A sales team routes its best accounts toward the new flow. An operating-system release changes who can finish. A tracking repair lifts every event that uses the same component. A lifecycle campaign reaches both variants but only some users open it. None of these has to manufacture a ridiculous result. They can produce a believable one.

Microsoft researchers make a related point in their account of experimentation at scale. They recommend recurring A/A tests and experiments with known outcomes to check whether instrumentation behaves as expected. The experiment platform is not assumed to be a neutral window merely because it produced a chart. [Their field report treats controlled experiments as quality assurance for product instrumentation](https://www.microsoft.com/en-us/research/wp-content/uploads/2020/07/2017-08-BenefitsOfExPScaleSEAA.pdf).

Economists use placebo tests for a similar reason. In a difference-in-differences study, a researcher can pretend the intervention happened before it really did. An effect in that earlier period weakens the claim that the later change caused the difference. The World Bank's DIME guidance describes placebo tests as one way to probe the equal-trends assumption behind the method. [The guidance explains why a null result in the placebo period supports the design](https://dimewiki.worldbank.org/Difference-in-Differences).

The laboratory sample, the epidemiologic negative control, the platform A/A test, and the policy placebo are not interchangeable methods. They share a disposition I want more often in product reviews.

Do not only ask where the effect should be visible.

Decide where it should be absent.

## Keep a negative-control brief

I would make this a small pre-analysis artifact, not another document written after a surprising result.

### The claim

- The product change or exposure
- The outcome expected to move
- The mechanism that should connect them
- The users, surfaces, and time window covered by the claim

### The negative control

- The outcome or exposure that should remain unaffected
- The source of bias it shares with the main comparison
- Why the proposed product mechanism should not reach it
- The smallest movement that would make us investigate

### The diagnostic fork

- What we will inspect if only the intended outcome moves
- What we will inspect if both the intended outcome and negative control move
- What we will conclude if neither moves
- Which decision remains reversible while we investigate

The threshold deserves care. A negative control will wobble by chance like any other metric. I would choose an effect-size boundary and uncertainty rule before reading the result rather than treating any tiny movement as contamination.

The causal boundary deserves even more care. If the new import flow genuinely teaches a concept that helps users export later, export completion is not negative. It sits on a plausible product path. The team needs a different control.

A useful negative control is not simply a metric we hope stays flat. It is an explicit claim about where causality stops.

## Write the result that would make the story harder

For the import redesign, I might write this hypothesis.

> Among eligible desktop workspaces, the redesigned field-matching flow will increase successful first imports by at least six percentage points within one session, while completion of the unchanged export flow will move by less than one percentage point. A larger export movement would be evidence of shared instrumentation or traffic effects rather than support for the matching mechanism.

That is falsifiable in a more useful way than saying the redesign will improve activation.

I would randomly assign eligible workspaces to the old or new import experience and keep the assignment persistent. The primary outcome would be a server-confirmed import that produces at least one usable record. The negative control outcome would be server-confirmed completion of the unchanged export flow among workspaces that encounter it during the same period.

Before launch, I would check that the redesign cannot alter navigation into export, permissions, or the population eligible to export. I would run an A/A split through the same assignment and metric pipeline. I would also compare pre-experiment rates for both outcomes, not to bless the randomization after the fact but to find obvious implementation mistakes.

The readout would show the main estimate and the negative-control estimate together. If imports rise and exports stay within the prespecified null range, the mechanism becomes more credible. If both rise, I would inspect shared client versions, identity stitching, event backfills, and changes in account mix. If neither rises, the redesign did not clear the bar. If exports move alone, the control has still earned its place by revealing that our measurement environment changed.

This approach is useful outside randomized tests too. For a phased lifecycle campaign, the team could examine an outcome the message cannot reasonably affect but that shares eligibility and logging. For a pricing launch, it could test a period before exposure or a market where the new price was not displayed. Those designs require stronger assumptions, so the brief should name them rather than borrowing the confidence of randomization.

## A flat control does not prove the claim

Negative controls are good at making some explanations less comfortable. They do not certify the explanation left standing.

The chosen control may not share the actual bias. The bias may affect import but not export. The control metric may be too rare to reveal a meaningful problem. A product change may reach farther than the team anticipated, which turns the supposed control into a real outcome. Several errors can also cancel one another and leave the control looking quiet.

The epidemiology paper is careful about these conditions. A negative control detects a problem only when it is connected to the relevant source of error in the right way. That caution matters in product work, where teams can pick a distant metric, watch it remain flat, and call the exercise rigorous.

I would treat the negative control as one diagnostic alongside randomization checks, exposure validation, qualitative research, sensitivity analysis, and plain inspection of the event stream. Its job is not to make the slide harder to challenge. Its job is to give reality another route to disagree.

There is also a cost to adding controls without judgment. A dashboard with forty placebo metrics creates forty opportunities for random noise and post hoc storytelling. One or two controls tied to specific failure modes are usually more useful than a wall of unrelated nulls.

## Product judgment begins after the control moves

The awkward case is not always a failed experiment. Sometimes the negative control moves because the product did more than the hypothesis allowed.

Perhaps clearer import language really did improve users' understanding of the data model, and that understanding made export easier. The result may be valuable. It is still a different claim.

This is where judgment has to outrank procedural purity.

First, determine whether the movement is product behavior or measurement behavior. Inspect paths, talk to users, and verify outcomes against durable system state. Then redraw the causal boundary. If the redesign created broader understanding, test that explanation directly rather than quietly keeping export as a control and celebrating the import result anyway.

The opposite decision can be right too. A control may reveal a logging change while server records show that imported data genuinely increased. The team should repair the measurement and re-estimate the size of the effect. It does not need to pretend the product delivered no value merely because the first chart was compromised.

Good product judgment is not a courtroom where one broken exhibit acquits every idea. It is the work of narrowing the claim until the evidence can actually carry it.

## Give the result a place to fail

Growth teams are trained to connect a change to a metric. We should get equally good at drawing the edge of that connection.

That edge is where hidden weather becomes visible.

A negative control will not rescue a weak strategy or replace a well-run experiment. It can do something smaller and surprisingly valuable. It can interrupt the moment when a plausible mechanism, a favorable chart, and a team's hope harden into one confident story.

For an important growth claim, I now want to know two things.

Where should the world move if we are right.

Where should it stay still.
