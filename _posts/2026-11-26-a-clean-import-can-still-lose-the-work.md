---
title: "A clean import can still lose the work"
subtitle: "Moving every row is not the same as carrying over the meaning that made the old system useful."
description: "A growth Product field note on migration fidelity, representative samples, and testing whether imported work remains usable."
date: 2026-11-26
image: /assets/images/notebook.jpg
layout: post
---

I once watched a team celebrate an import that had worked almost perfectly.

Every row arrived. The totals matched. No files failed. The onboarding dashboard showed a new customer reaching activation in a single afternoon.

A week later, the customer was back in a spreadsheet.

The import had preserved the projects, but not the relationships among them. A note that explained why an account was unusual had become plain text in the wrong place. Recurring work had arrived as a pile of separate tasks. The people doing the work could see their data, yet they could no longer use it in the way that had made the old system tolerable.

Technically, the move was complete. Practically, the customer now owned a reconstruction project.

Growth teams are often drawn to imports because they shorten the distance between signup and a populated product. That is a real advantage. An empty workspace asks the user to imagine value, while an imported workspace can show it.

But an import is not only a pipe. It is a claim that the user's accumulated work can cross a boundary without becoming less trustworthy.

## Data can arrive while meaning goes missing

Moving systems is a little like moving apartments.

Counting the boxes tells you whether the truck lost anything obvious. It does not tell you whether the screws for the bed are taped to the right frame, whether the medication is reachable tonight, or whether anyone can find the coffee before work tomorrow.

The arrangement carried meaning. So did the labels, the proximity, and the odd little choices made over years of use.

Work inside a product has those properties too. A CRM record has an owner, but it may also have a history that explains the ownership. A study set has terms, but it may also have an order that reflects what the learner keeps missing. A project has tasks, but its dependencies, exceptions, and archived decisions are part of the work.

Digital preservation has wrestled with this problem for much longer than most onboarding teams. The UK National Archives notes that a format migration can retain data elements while losing structure and context, and that access and reuse are not always the same requirement in its [guidance on selecting file formats](https://cdn.nationalarchives.gov.uk/documents/selecting-file-formats.pdf).

I would not pretend a SaaS import deserves the ceremony of preserving a national archive. The useful connection is narrower. Completeness is not merely a count. We have to decide which properties must survive for the thing to remain usable.

## The old product contains invisible decisions

It is tempting to treat a legacy system as a container and the new product as a better container.

Usually the old system is also a record of decisions.

Someone created a naming convention after duplicate accounts caused a bad week. Someone put a date in a title because the sort order was unreliable. Someone used color to distinguish work that needed legal review. Someone left a field blank on purpose because zero meant something different.

Some of these choices are workarounds worth retiring. Others are carrying business rules the import team has not discovered yet.

That is why a mapping document made from schemas alone can look complete and still be wrong. Schemas describe available fields. They do not reliably explain why people used them, which absences were meaningful, or what sequence of actions made the records trustworthy.

Provenance is one part of that meaning. The W3C [PROV-O recommendation](https://www.w3.org/TR/prov-o/) provides a model for representing how entities relate to activities and people, including derivation, attribution, and generation. A growth team does not need to adopt the ontology to learn from the underlying idea. Where something came from and what changed it can be part of what the thing means.

If an import turns a manager-approved forecast into an ordinary number, the value survived and the authority did not. If it moves a comment without its author or timestamp, the words survived and the evidence weakened.

## Use a migration fidelity sheet

Before making import completion an activation event, I would build a migration fidelity sheet around a small set of real work.

The sheet is not an inventory of every field. It is a record of what must remain true after the move.

For each representative item, capture the following.

- The job the item supports in the old system
- The properties that make it usable, including structure, relationships, order, history, ownership, and intentional blanks
- The source evidence that lets someone trust it
- The translation the new product will make
- The loss the translation is expected to introduce
- The way a user can detect and repair that loss
- The task the user should still be able to complete after import
- The evidence that the task was completed without consulting the old system

I would include boring items, messy items, and one or two items the customer cares about enough to argue over. The pristine example file is useful for checking the pipe. It is terrible for discovering the meaning hidden in ordinary use.

The last two lines matter most. A team can debate mapping quality forever in a conference room. Asking a person to complete familiar work in the imported copy makes the consequences visible.

Can the account manager explain why the renewal forecast changed. Can the teacher find the students who need a different assignment. Can the project lead tell which task is actually blocked. Can each person do that without opening the source system as a set of unofficial footnotes.

That is a more demanding definition of successful import than matched row counts. It is also closer to the promise the user heard.

## Test a shadow copy before asking for a move

The proportionate research method is a shadow import, not a full migration.

Recruit a handful of users who have real history in the source tool. Ask each person to choose a small, redacted sample that includes routine work and an awkward case. Import a copy while the source remains untouched. Then give them familiar tasks to perform in both places.

The GOV.UK service manual describes [dark launch testing during a system changeover](https://www.gov.uk/service-manual/technology/moving-away-from-legacy-systems), where a new path can receive queries and its answers can be discarded or compared with the old system. The product version does not need large infrastructure. The important move is comparison before commitment.

Observe where people pause, cross-check the source, reinterpret a value, or recreate a relationship by hand. Record task accuracy and time, but also ask what they would be unwilling to delete from the old system.

My hypothesis would be specific enough to lose.

> For customers importing active projects, preserving ownership, dependency links, decision history, and intentional blank states will let at least four out of five participants complete their three most common weekly tasks without consulting the source system, while adding no more than ten minutes of review work per project.

The numbers should come from the actual risk and workflow, not from this example. A medical record and a personal reading list do not deserve the same tolerance. The point is to name the properties, the tasks, the acceptable review burden, and the evidence that would prove the translation inadequate.

If participants still need the old system, do not average the behavior away. Find out what they went back to retrieve. That return trip is a clue about meaning the migration missed.

## Some loss should be chosen

Perfect fidelity is not always possible, desirable, or even coherent.

The new product may have a better model. Carrying every workaround forward can turn an import into a museum of the old product's constraints. A custom status used by one customer may be noise. An obsolete approval step may deserve to disappear. A decade of duplicate tags may make the new workspace worse.

The growth judgment is not to preserve everything. It is to make loss deliberate.

Tell the user what will not cross. Let them preview the translation. Preserve a source copy long enough for verification. Give them a repair path for the few losses that matter. Do not call the workspace ready while people still need the old product to explain the new one.

This changes how I think about activation after an import.

Imported is a transport event. Ready is a user judgment.

A clean import can create a beautiful first session and a miserable first week. The better goal is not to move the most data with the least visible friction. It is to carry enough meaning that familiar work can continue, then help the user leave behind the parts that no longer deserve the trip.
