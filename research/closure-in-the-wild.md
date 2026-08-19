# Closure in the wild: who actually checks that a problem died

Research note, gathered 2026-08-18. This one exists because a
reviewer caught the essay overclaiming — "closed on what evidence?
None" — and named the counter-examples out loud: QA teams
reproduce bugs, A/B tests ask whether the feature answered the
problem. Correct on both counts. The methodology working on
itself: objection recorded, claim sharpened, receipts below.
Non-binding groundwork: the methodology may cite it; it decides
nothing.

## Where verification actually lives

- **QA verification.** The classic bug lifecycle re-runs the
  reproduction steps against the fix build and flips the record to
  Verified. For reproducible defects this is honest disappearance
  evidence: the repro was the problem's fingerprint, and it's
  gone. Bugzilla shipped with a VERIFIED state between "resolved"
  and "closed" in 1998. Hold that date.
- **A/B tests and staged rollouts.** Product orgs with traffic and
  infrastructure measure whether the shipped thing moves a metric.
  Real outcome evidence — of the solution, against a proxy. Two
  catches: the recorded problem the test supposedly answers
  usually doesn't exist (52% of ~21,000 audited OKRs are tasks in
  disguise — [claims-audit.md](claims-audit.md)), and a flat test
  reopens no problem record, because there is none to reopen.
- **CAPA effectiveness verification.** The only regime that waits
  and watches whether the problem *returns* before closing the
  record — mandatory in regulated factories and pharma, fines
  attached. See [claims-audit.md](claims-audit.md).

So the essay's honest claim is not "nobody verifies." It is:
**verification, where it exists, attaches to the solution — does
the fix work, does the metric move — not to the problem — is it
gone, for whom, and did it come back.** The two events are
different, and only regulated industries record the second.

## What the default record does

The default modern record actively wires the two events together.
On GitHub, writing "fixes #123" in a pull request closes the
problem record automatically at the instant of merge — nobody even
clicks. The 1998 tracker had a first-class VERIFIED state; the
2026 default dropped the state and made closure a side effect of
shipping. That is not a team being lazy. That is the tool
declaring, structurally, that a merged fix and a dead problem are
the same event.

And problems that aren't reproducible defects — the queue that's
too long, the onboarding that confuses, the ecosystem that
fragments — have no repro steps to re-run and, in the median
team, no record at all: nothing was ever written down that
*could* close on evidence.

## The case study: three years of Bevy BSN

The strongest version of the objection is a real, high-quality
process — so we took one we know from the inside. Bevy's
next-generation scene and UI effort, which this project's founder
joined on day two with `bsn!` macro experiments in hand
(disclosure: [belly](https://github.com/jkb0o/belly) is cited as
studied prior art in the opening post).

- **Aug 2023** —
  [discussion #9538](https://github.com/bevyengine/bevy/discussions/9538),
  "Bevy UI and Scene Evolution Proposal" (cart). The motivating
  problems, stated as narrative inside a proposal: Bevy UI isn't
  ready for the coming Editor; the scene system lags; third-party
  UI crates (kayak, belly, cuicui, lunex) each rebuild the same
  ground. 70 comments of genuinely excellent design discussion.
- **Jul 2024** —
  [discussion #14437](https://github.com/bevyengine/bevy/discussions/14437),
  "Next-generation scene/UI system": the mega-thread successor.
- **2026** — the `bsn!` macro lands
  ([#23413](https://github.com/bevyengine/bevy/pull/23413)), its
  body reading "Part of
  [#23030](https://github.com/bevyengine/bevy/issues/23030)"; the
  `.bsn` asset format is in progress
  ([#23576](https://github.com/bevyengine/bevy/pull/23576),
  [#23639](https://github.com/bevyengine/bevy/pull/23639));
  examples migrate through literal phase-item checklists
  ("Migrate `size_constraints` to bsn! — Phase 3 Item 5").
- **The root of the chain** — #23030, "Next Generation Scenes,"
  label `C-Goal`: a typed Goal with staffed SMEs, a working-group
  link, design documents, and a formal lifecycle on the Project
  Goals board — Proposed, Postponed, Blocked, Inactive, Active,
  Completed, or Declined. Opening words: "Bevy needs." Terminal
  state: Completed.

Read the chain of custody, because it is better than almost
anyone's: solution → "Part of" → typed goal → linked design
discussions. Bevy has the two-artifact linked record this project
preaches — typed root, bound solutions, held discipline. And the
root's type is a goal, so the best ending its lifecycle can
express is *Completed*. A goal is an artifact that completes; a
problem is an artifact that dies. "Bevy needs a scene system
that..." is a prescription with its problems folded into the word
"needs" — the blocked editor and the fragmented ecosystem live one
link deeper, as narrative inside discussions, typed as nothing. So
every "done" in the chain certifies construction — built,
migrated, completed — and no evidence of the world changing will
ever be asked for, because nothing in the record refers to the
world. This is not negligence; the discipline here is unusual. It
is the type of the root.

A framing rule, decided at review: goals are not the villain.
Direction is healthy, and Bevy's goal governance is better run
than most companies' OKRs. The claim is narrower and sharper: you
can finish a goal, you can't kill one — so a record whose deepest
artifact is a goal can verify construction and nothing else. The
problem belongs *under* the goal, typed, so "done" has something
in the world to check against. (Where goals fit in the
methodology's own vocabulary is
[draft #4](../pollution-drafts/0004-not-everything-is-a-pollution.md)
territory — not everything is a pollution.)

## What the essay says now

Concede QA and A/B by name. Then the sharpened claim: evidence
attaches to solutions; the default record closes problems as a
side effect of merging; non-reproducible problems mostly have no
record at all; only the regulated watch for return. The
demonstration in the essay is the self-case: our own shop built
the entry half and never measured the exit half — self-directed
only, no other person exposed. The Bevy goal-root case above
stays here as methodology groundwork, not essay material.
Placement rule
from that review: punch up at platforms and defaults, punch
inward at ourselves, never sideways at a named community's
internal tooling.

## Open edge

For reproducible defects, re-running the repro is cheap, honest
closure — the methodology should say so and use it. The unsolved
part is disappearance evidence for everything else: the pollution
form's "how you'll know it's gone" written at report time is the
proposed answer, and CAPA's effectiveness window is the proven
mechanism to borrow. What that looks like concretely, per domain,
is methodology R&D and a Space design question, not a settled
fact.
