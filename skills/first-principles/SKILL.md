---
name: first-principles
description: Use for a product decision, what to build or whether to build it at all. Triggers on "think from first principles", "should we build this", "is this the right problem to solve", "pressure-test this PRD", "review our product strategy", "what do we build first", "a competitor has it, do we need it", "customers keep asking for this", "the CEO wants it", "nobody uses this feature", "should we kill this project", or "growth has stalled".
---

# First principles

Take a product decision apart into what somebody saw happen and what everyone
assumed. Then rebuild the answer from the first pile only.

The checks here are distilled from public interviews and writing by people who have
built, run and killed products. They are other people's lessons in our words. Treat
each one as a question to ask of the case in front of you.

## Size it first

Can the change be undone in a day, and would nobody notice if it went wrong? Say
"just ship it" in one line and stop. That answer needs no owner, test or date. The run
below is for decisions that cost weeks, commit you to upkeep, or are hard to take back.

## The run

1. **Write the decision as one question with one owner.** "Do we build X, for whom,
   this quarter, and who decides?" Read what already exists before you ask anyone:
   the ticket, the docs, the usage data, the support threads, the last time this
   came up.
2. **Sort every claim into a pile.** Use the table below. One claim per row, with
   its source. "We do not know what they did" is written as unknown. It is different
   from "they did nothing".
3. **Open the file for this kind of decision.** Use the second table. It has the checks
   for the steps that follow.
4. **Name the user's problem with a "because".** "Activation is low" is a gap.
   "Activation is low because new users land on an empty page" is a diagnosis. Write a
   second diagnosis, then keep the one that explains more of what was seen. Until
   somebody has checked it, call it a best guess.
5. **Find the hardest part.** Which one step, if it fails, sinks the rest? If nobody
   can describe a way through it, the answer is to work on that step or not to start.
6. **Rebuild from the Seen pile.** If none of this existed, what would you make
   today, with what is possible today? Landing on the usual answer is fine.
7. **Argue the other side.** Write the best case for not doing it, including what the
   same people would do with the time instead.
8. **Decide, and set the trip wire.** One recommendation, the cheapest test that
   could change it, and the result that makes you stop, with a date. If the
   cheapest test cannot cover the hardest part, add the one check that does, and build
   only when both pass.

| Pile | What goes in it | What it is worth |
|---|---|---|
| **Seen** | Somebody did it: paid, switched, quit, came back, built a workaround. Also any fact you checked at the source: a cost, a limit, a law, an outage count. | Build on it. |
| **Said** | Somebody told us: a request, a survey, "I would use that". | A lead. Go and find what they did about it. |
| **Assumed** | We believe it and nobody checked. | Turn the biggest one into the test. |
| **Borrowed** | A competitor has it, a leader wants it, a framework says so, we always did it this way. | Nothing, until the reason behind it is shown to hold here. |

An empty Seen pile is a finding. Say so in the line under the verdict.

Read the file that fits the decision. If it spans two rows, read both. Two is the limit.

| The decision is about | Read |
|---|---|
| Whether anybody wants it: a feature request, user interviews, a test, churn reasons | [references/demand.md](references/demand.md) |
| Direction: a strategy, a market, a difference from rivals, priorities, stalled growth, price | [references/strategy.md](references/strategy.md) |
| People: who decides, a disagreement, an order from above, saying no, stopping a project | [references/deciding.md](references/deciding.md) |
| The product itself: scope of a first version, onboarding, an unused feature, an AI feature | [references/making.md](references/making.md) |

## What you hand back

One screen. Verdict first, then why, then what would change your mind. Write it in the
asker's words. The step names, rung numbers and check numbers in these files are for you.

Asked to review a document? The verdict is **ready** or **fix this first**, followed by the
first check it fails, then the rest in one line each. For a strategy, use the checklist in
[references/strategy.md](references/strategy.md). For a PRD, check in this order: does
anybody want it ([references/demand.md](references/demand.md)), is the scope right
([references/making.md](references/making.md)), is there a way through the hardest part.

**Input:** "Two rivals have scheduled exports and customers keep asking. Should we
build it this quarter?"

**Bad:**

> Yes. Scheduled exports are table stakes and customers want them. I suggest an MVP
> with daily and weekly schedules, then iterate on feedback.

It counts a rival's feature list as evidence, never asks what the customers did about
it, and names no result that would change its mind.

**Good:**

> **Test first. Four weeks, no code.**
>
> - **Seen:** 3 accounts run a script against our API every Monday before 9. One pays a
>   contractor to keep it working.
> - **Said:** 14 requests. 11 have no date and no example.
> - **Borrowed:** two rivals have it. That says nothing about our users.
> - **Problem, best guess:** they need the numbers before work starts, and our export
>   waits *because* a person has to click it. A second reading, that the format is wrong,
>   does not explain why the scripts run at a fixed time.
> - **Hardest part:** one format that can replace most of these scripts. Each script
>   builds its own, and nobody here has looked at what is in them.
> - **Case against:** the same two people are halfway through the import rebuild.
> - **Test:** ask the 3 accounts what their file holds and settle on one format. Send each
>   account its own numbers in that format, by hand, every Monday before 9. On 14 March: if
>   at least 2 of the 3 have dropped their script for it, build the weekly version. If not,
>   close the request and tell all 14 why.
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
| Hold on, first versions often lose. | Stop early. | Is there an untried idea that could change the result, and a date to try it by? Hold on. If not, stop. |
| Remove every step. | Add a step that explains. | Does the user already know what they want? Remove. If not, explain. |

## How it stops

- The verdict is one of: build, test first, keep it as it is, do something else, stop, or
  just ship it. For a document it is ready, or fix this first.
- Apart from "just ship it", it names the owner and the date to look again. If something is
  unknown, say so, and ask the one question that could change the verdict.
- It ends there. Writing the PRD, the plan or the code is a separate request.

No usage data, or no way to reach customers? Still do the run. Sort what you were told by
its source, mark what nobody could check as unknown, and make the first test the one that
fills the biggest gap.
