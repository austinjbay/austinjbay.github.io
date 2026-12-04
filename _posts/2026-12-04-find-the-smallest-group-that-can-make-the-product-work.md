---
title: "Find the smallest group that can make the product work"
subtitle: "In collaborative products, one more activated account may add no value until the right people can move together."
description: "A growth Product field note on participation thresholds, team-level activation, and finding the smallest group that can create shared value."
date: 2026-12-04
image: /assets/images/notebook.jpg
layout: post
---

Growth funnels are very good at turning a group into a row of people.

One person creates a workspace. Three coworkers accept invitations. Two complete setup. One comes back the next week. We can give every account a state and still miss the state of the team.

This matters because many products do not become useful one person at a time. A planning tool needs the person who proposes work and the person who decides what happens next. A family calendar needs enough of the household to trust it before anyone can stop maintaining the old one. A review product needs an author and a reviewer to meet around the same draft.

Each person can look activated while the shared practice remains dormant.

I think growth PMs need to identify the smallest group that can make the product work. Not the largest possible account, the average number of seats, or the number of invitations a power user can send. The useful unit is the minimum set of participants and actions that can produce value no member could produce alone.

## An account can be ready while the group is not

Interactive products have carried this problem for a long time. In 1987, M. Lynne Markus argued that interactive media were unusually vulnerable during startup because their value depended on reciprocal use. An early user depended on later users too. [Her critical mass theory describes why access by one person is not enough](https://journals.sagepub.com/doi/10.1177/009365087014005003).

The idea is easy to recognize in an empty team workspace. The first user does more work than the product can yet repay. They create the project, name the channels, import the tasks, and send the invitations. Everyone else sees a request to join something whose future usefulness is still uncertain.

The normal growth response is to optimize each invitation. Make the email clearer. Reduce signup steps. Add a reminder. Those changes may help, but they treat participation as a series of independent decisions.

Often it is a coordination decision. I will put my work here if the people I depend on will put their work here too.

Research on behavior spreading through networks makes the same distinction from another direction. In a controlled online experiment, Damon Centola found that adoption of a health behavior was more likely when people received reinforcement from multiple neighbors. [The original study shows that some behavior spreads through social reinforcement rather than a single contact](https://pubmed.ncbi.nlm.nih.gov/20813952/).

That does not mean every product needs several endorsements or that a social network result transfers neatly into a workplace. It does give us a better question. Is the holdout unconvinced by the product, or unconvinced that enough other people will participate?

Those are different product problems.

## The threshold belongs to the job

The smallest useful group is not always the whole team.

For a document review, one writer and one approver may be enough. For on-call scheduling, the group may need every person covering the next rotation. For a household grocery list, two regular shoppers may create most of the value even if other family members never install the app.

This is where the craft gets less tidy. The threshold is not a seat count hiding in a dashboard. It is a claim about how the work moves.

Public goods research is helpful here because it refuses to treat cooperation as automatic. Elinor Ostrom's Nobel lecture draws on field research across fisheries, forests, irrigation systems, and other shared resources. Her conclusion is not that one universal rule produces cooperation. Durable arrangements depend on trust and rules fitted to the setting. [The lecture connects successful collective action to trust, monitoring, and locally matched rules](https://www.nobelprize.org/uploads/2018/06/ostrom_lecture.pdf).

A collaborative product is not a fishery. Still, both expose the weakness in counting participants without describing their relationship to the shared thing. Five registered people can be less useful than two people who know what each has agreed to contribute.

That is why I would resist a generic benchmark such as three activated seats. The right threshold should come from the job and survive contact with the people doing it.

## Keep a minimum coalition sketch

I would make a small artifact before changing the invite flow. Pick one shared job and complete one row for each role the job might require.

| Role in the shared job | Contribution only this role can make | Evidence of commitment | Dependency on another role | What happens if absent |
| --- | --- | --- | --- | --- |
| Project owner | Names the work and its deadline | Publishes the first live plan | Needs a decision from the approver | Workspace stays a private draft |
| Approver | Resolves the next decision | Approves or returns one item | Needs a reviewable item from the owner | Work continues in chat |
| Contributor | Updates the work after the decision | Completes one assigned change | Needs a clear decision and owner | Plan records intention but not execution |

Then circle the fewest rows needed to complete the job once. That circle is the proposed minimum coalition.

Beside it, write three things in plain language.

- The shared outcome that becomes possible
- What each member must be able to see about the others
- The old tool or behavior the coalition can now stop maintaining

The last line matters. A group has not necessarily crossed the threshold because everyone clicked once. The product starts earning a place when the coalition can retire some parallel coordination, even if only for one bounded piece of work.

The sketch should also show where the theory breaks. Perhaps the approver can act by email and does not need an account. Perhaps contributors create value independently and the apparent coalition is just an org chart. Perhaps a project owner gets enough value from a private plan that group participation is additive rather than necessary.

Those exceptions keep the artifact from becoming an invitation quota.

## Test the coalition rather than the invitation

For the planning example, I would write the hypothesis this way.

> If a new project owner can ask one named approver to commit to the first decision before importing the full plan, then a larger share of eligible projects will complete an owner-to-approver decision within ten days because both people can see that the minimum useful group is present.

That claim can fail. The commitment step might add ceremony. Approvers might agree and still not act. Teams might need contributors present before the decision feels real. A private planning use case might be valuable enough without anyone else.

I would test it at the project level, not the account level.

Among newly created projects that name both an owner and an approver, randomly offer half a lightweight coalition setup. It would show the bounded first decision, ask the approver to confirm participation, and tell both people when the pair is ready. The comparison group would keep the existing invitation flow. Both groups would retain the same permissions, reminders, and product capabilities.

The primary outcome would be the share of eligible projects with one completed decision involving both roles within ten days. I would also watch time spent importing work before another person acts, duplicate coordination in connected channels where observable, and project abandonment. Invite acceptance would remain diagnostic rather than decisive.

This is proportionate because it tests the coordination claim before rebuilding onboarding around it. A short round of paired interviews and session review should come first. I would ask where each person waited, what evidence they needed from the other, and whether the first shared decision replaced any existing work. If that investigation finds no reciprocal dependency, I would stop. There is no reason to manufacture a coalition for an individual job.

The experiment also needs a team-level assignment. Putting members of the same project into different experiences would let the treatment leak across the relationship and make the readout hard to interpret.

## Growth can help people arrive together

There is a subtle difference between making collaboration possible and making it reasonable to begin.

Permissions, compatible files, and shared labels make the work possible. A minimum coalition gives each person enough evidence that beginning will not be a solo performance. One is about whether the parts connect. The other is about whether the right participants are present to set those parts in motion.

That distinction changes the growth work.

Instead of asking every new user to invite more people, we can help one user identify the specific counterpart their first job requires. Instead of celebrating accepted seats, we can look for the first reciprocal outcome. Instead of filling an empty workspace with sample activity, we can make a real commitment between two people visible and bounded.

Some products create value for a person and later become collaborative. Others create value only between people. Treating both as individual funnels makes the second kind look healthier than it is.

The account is still useful for permissions, billing, and communication. It is just not always the unit where value begins.

Sometimes growth is not the work of persuading one more person.

It is the work of helping the smallest viable group arrive together.
