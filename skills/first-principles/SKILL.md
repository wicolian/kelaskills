---
name: first-principles
description: Use when the question is what to build, or whether to build it at all. Triggers on "think from first principles", "should we build this", "is this the right problem", "pressure-test this PRD", "review our product strategy", "what do we do first", "a competitor has it, do we need it", "customers keep asking for this", "the CEO wants it", "nobody uses this feature", "should we kill this project", or "growth has stalled".
---

# First principles

Take a product decision apart into what somebody saw happen and what everyone
assumed. Then rebuild the answer from the first pile only.

The checks here are distilled from public interviews with people who have built,
run and killed products. They are other people's lessons in our words. Treat each
one as a question to ask of the case in front of you.

## Size it first

Can the change be undone in a day, and would nobody notice if it went wrong? Say
"just ship it" in one line and stop. The run below is for decisions that cost weeks,
commit you to upkeep, or are hard to take back.

## The run

1. **Write the decision as one question with one owner.** "Do we build X, for whom,
   this quarter, and who decides?" Read what already exists before you ask anyone:
   the ticket, the docs, the usage data, the support threads, the last time this
   came up.
2. **Sort every claim into a pile.** Use the table below. One claim per row, with
   its source.
3. **Name the problem with a "because".** "Activation is low" is a gap. "Activation
   is low because new users land on an empty page" is a diagnosis. Write a second
   diagnosis, then keep the one that explains more of what was seen.
4. **Find the hardest part.** Which one step, if it fails, sinks the rest? If nobody
   can describe a way through it, the answer is to work on that step or not to start.
5. **Rebuild from the Seen pile.** If none of this existed, what would you make
   today, with what is possible today? Landing on the usual answer is fine. Skipping
   the exercise is the mistake.
6. **Argue the other side.** Write the best case for not doing it, including what the
   same people would do with the time instead.
7. **Decide, and set the trip wire.** One recommendation, the cheapest test that
   could change it, and the result that makes you stop, with a date.

| Pile | What goes in it | What it is worth |
|---|---|---|
| **Seen** | Somebody did it: paid, switched, quit, came back, built a workaround. | Build on it. |
| **Said** | Somebody told us: a request, a survey, "I would use that". | A lead. Go and find what they did about it. |
| **Assumed** | We believe it and nobody checked. | Turn the biggest one into the test. |
| **Borrowed** | A competitor has it, a leader wants it, a framework says so, we always did it this way. | Nothing, until the reason behind it is shown to hold here. |

An empty Seen pile is a finding. Say so in the first line of the answer.

## Open the file for the kind of decision

Read the one that fits. Two at most.

| The decision is about | Read |
|---|---|
| Whether anybody wants it: a feature request, user interviews, a test, churn reasons | [references/demand.md](references/demand.md) |
| Direction: a strategy, a market, a difference from rivals, priorities, stalled growth, price | [references/strategy.md](references/strategy.md) |
| People: who decides, a disagreement, an order from above, saying no, stopping a project | [references/deciding.md](references/deciding.md) |
| The product itself: scope of a first version, onboarding, an unused feature, an AI feature | [references/making.md](references/making.md) |

## What you hand back

One screen. Verdict first, then why, then what would change your mind.

**Input:** "Two rivals have scheduled exports and customers keep asking. Should we
build it this quarter?"

**Bad:**

> Yes. Scheduled exports are table stakes and customers want them. I suggest an MVP
> with daily and weekly schedules, then iterate on feedback.

It counts a rival's feature list as evidence, never asks what the customers did about
it, and names no result that would change its mind.

**Good:**

> **Test first. Two weeks, no code.**
>
> - **Seen:** 3 accounts run a script against our API every Monday. One pays a
>   contractor to do it.
> - **Said:** 14 requests. 11 have no date and no example.
> - **Borrowed:** two rivals have it. That says nothing about our users.
> - **Problem:** Monday reports are late *because* one person must be at a desk to
>   start them. A second reading, that the export format is wrong, explains the
>   requests but not the scripts.
> - **Hardest part:** delivery to places we do not control. Nobody has a plan for a
>   failed send.
> - **Case against:** the same two people are halfway through the import rebuild.
> - **Test:** run Monday's export by hand for those 3 accounts. On 14 March, if at least 2
>   have stopped using their own script, build the weekly version. If not, close the
>   request and tell all 14 why.
> - **Owner:** not written down anywhere I can read. Who decides this quarter's plan?

The counts in the example are made up. In a real answer every count has a source, and
a number you cannot source is written as "unknown".

## When two good rules disagree

Every rule here has an opposite that also worked for somebody. Ask where it worked and
why before you use it. These are the pairs that come up most.

| One rule | Its opposite | What picks between them |
|---|---|---|
| Sell it before you build it. | Build a rough version to learn. | Can a buyer judge it from words? Sell first. If they must hold it to judge it, build. |
| Let the evidence decide. | One person with good judgment decides. | A known product has data to learn from. A first version of something new has none, so name the person. |
| Start from the problem. | Start from what is newly possible. | Either can come first. Ship only when both are written down. |
| Think longer before you commit. | Move and correct. | What does a weak result leave behind? Upkeep and promises: think. Nothing: move. |
| Leaders stay out of the detail. | Leaders live in the detail. | Is the leader working from the same facts as the team? If not, stay out or go and get them. |
| Hold on, the first version always loses. | Stop early. | Is there an untried idea that is not silly? Hold on. When the list is empty, stop. |
| Remove every step. | Add a step that explains. | Does the user already know what they want? Remove. If not, explain. |

## How it stops

- The verdict is one of: build, test first, do something else, stop, or just ship it.
- It names the owner, the trip wire and the date. If any of them is unknown, say which
  and ask that one question.
- It ends there. Writing the PRD, the plan or the code is a separate request.

If the evidence cannot be reached (no usage data, no access to customers), still do
the run, put the claims in Assumed, and make the first test the one that fills the gap.
