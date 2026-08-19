# The gate: who built it, who copied it, who abandoned it

Research note, gathered 2026-08-18. Follow-up to
[claims-audit.md](claims-audit.md): #1 said one maintainer built
the "no solution without an accepted problem" gate. That smelled
too lonely, so we went back in. Non-binding groundwork: the
methodology may cite it; it decides nothing.

Verdict up front: the gate is decades old, it was always scoped to
big changes, one maintainer aimed it at the agent flood in January
2026, thirty-odd projects copied his sentences within weeks — and
he himself has already abandoned it for something stricter. Still
no name. Still no theory. Details below.

## The old gate

"Don't bring us solutions we didn't agree to need" is not a 2026
invention. It's how serious standards work has run for decades:

- IETF (1990s): a draft must be *adopted* by a working group —
  accepted as the group's problem — before it can move toward a
  standard ([RFC 7221](https://www.rfc-editor.org/rfc/rfc7221.html)).
- Python (2000): major changes need an accepted PEP; without one,
  the change doesn't land
  ([PEP 1](https://peps.python.org/pep-0001/)).
- Rust and Ember (2014), word for word: "If you submit a pull
  request to implement a new feature without going through the RFC
  process, it may be closed with a polite request to submit an RFC
  first"
  ([Rust RFCs](https://github.com/rust-lang/rfcs/blob/master/README.md)).
- Swift (2015): "patches that would change a design covered by the
  evolution process should not be merged without the approval of
  the appropriate evolution workgroup"
  ([process](https://github.com/swiftlang/swift-evolution/blob/main/process.md)).
- .NET (~2015): "Pull requests against dotnet/runtime shouldn't be
  submitted before getting approval" — API changes wait for an
  `api-approved` label from a review board
  ([api review process](https://github.com/dotnet/runtime/blob/main/docs/project/api-review-process.md)).
- Kubernetes (2018): most non-trivial changes require a KEP, and
  the release machinery refuses feature graduation without one
  ([KEP README](https://github.com/kubernetes/enhancements/blob/master/keps/README.md)).
- Godot (2019): the main tracker literally refuses feature
  requests; problems go to a dedicated proposals repo, and until a
  proposal is accepted "your pull request might not be reviewed"
  ([contributing](https://github.com/godotengine/godot/blob/master/CONTRIBUTING.md)).
- OpenJDK: a bot refuses to integrate a PR whose title doesn't
  resolve to a tracked issue
  ([developer guide](https://github.com/openjdk/guide/blob/master/src/guide/contributing-to-an-open-jdk-project.md)).

Even the enforcement tooling is old. Azure DevOps has shipped a
built-in, merge-blocking "Check for linked work items" policy since
roughly 2015
([docs](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies?view=azure-devops)).
GitLab sells a "no merge without a Jira issue" check
([docs](https://docs.gitlab.com/integration/jira/issues/)).
Danger.js was failing PRs without linked issues back in 2015.

Outside software the gate is older and cleaner still. Registered
Reports: 300+ scientific journals accept the *question and method*
before any results exist, then guarantee publication if you run
what was approved
([cos.io](https://www.cos.io/initiatives/registered-reports)).
Grant funding: the funder writes the problem and solutions compete
inside it; the US Department of Energy's science office doesn't
take unsolicited proposals at all.

## The catch

Every one of those gates is scoped to *big* changes. Substantial
changes in Rust. Major features in Python. Public APIs in .NET.
Small fixes flow freely everywhere — and that was rational: when
writing code was expensive, an unsolicited patch was a gift, and
the gate existed to protect the *contributor* from wasted effort
and the design from drift. The only regimes that gated everything
were corporate traceability rules, pointed inward at employees,
not out at the world.

## January 2026: the gate meets the flood

Mitchell Hashimoto, Ghostty, January 22, 2026: "Pull requests
created in any way by AI can only be for accepted issues. Drive-by
pull requests that do not reference an accepted issue will be
closed"
([the PR](https://github.com/ghostty-org/ghostty/pull/10412)).

Then the copying started — not parallel invention, literal template
adoption. Within days: Databuddy (Jan 23), the Fedify ecosystem
(~15 repos, Jan 24), Beyond All Reason (Jan 24), Polars (Jan 26),
ChainSafe Forest (Jan 27), Delve (Jan 30). NetExec's commit message
says it plainly: "Add original ghostty AI policy." A code search
finds Ghostty's sentence in ~56 repositories across ~25 maintainers
and orgs
([Polars](https://github.com/pola-rs/polars/blob/main/AI_POLICY.md),
[Delve](https://github.com/go-delve/delve/blob/master/Documentation/AI/AI_POLICY.md),
[hapi.js](https://github.com/hapijs/.github/blob/master/AI_POLICY.md)).
hapi.js wrote the best gloss of what "accepted" means: "the problem
is real, the approach has been discussed, and a human on the team
has already decided the work is worth doing."

A second template spread in parallel. Will McGugan (Rich, Textual)
requires AI PRs to link "an issue or discussion where a solution
has been approved by a maintainer"
([his policy](https://willmcgugan.github.io/ai-pr-policy/)) — and
LangChain adopted it org-wide for **all** external PRs, human or
machine: "PRs without prior approval will be closed. Mass automated
contributions represent a denial-of-service attack on our human
effort"
([CONTRIBUTING](https://github.com/langchain-ai/.github/blob/main/CONTRIBUTING.md)).
That is the universalized gate — the first org where no stranger's
solution enters without an accepted problem, at any size.

Count it all up — Ghostty-template adopters, McGugan-template
adopters, GitHub CLI's older help-wanted-only rule — and you get
roughly thirty independent adopters by August 2026. Against the
~75–112 cataloged AI-contribution policies, still a minority:
disclosure-only rules dominate (~40%), outright bans sit around 10%
([Banned-Repos Report](https://truffleagent.com/products/banned-repos-report/),
[The Consensus survey](https://theconsensus.dev/p/2026/03/02/source-available-projects-and-their-ai-contribution-policies.html)).

## The plot twist

Ghostty dropped the rule. On February 3, 2026 — twelve days after
writing it — Hashimoto replaced the issue-gate with a vouch system:
first-time contributors open a discussion and a maintainer vouches
for *them*; unvouched PRs auto-close
([current policy](https://github.com/ghostty-org/ghostty/blob/main/AI_POLICY.md)).
Gate the person, not the problem. So the most-copied contribution
rule of 2026 is one its own author already considers insufficient.
Whether the problem-gate is the destination or a transitional hack
is a live question — and nobody is theorizing it either way.

## What this does to #1

"One maintainer built the gate" is dead. #1 now tells it straight:
an old gate for big changes, aimed at the flood in January 2026,
copied by thirty projects in months, universalized by one org. What
survives untouched — and matters more:

- The old gates existed to save contributors wasted effort; the new
  ones exist because a free solution is itself a cost. Same
  mechanism, opposite reason. Nobody has named that flip.
- Every gate — 1996 or 2026 — gates *entry*. Not one of them
  changes what "done" means. The problem still closes when the fix
  ships.
- The spread is template copy-paste, not methodology. The taxonomy
  reports don't even have a category for it.

## Open questions

- Problem-gate or person-gate? Ghostty's pivot to vouching says
  trust-in-people beat trust-in-problems for at least one project.
  The methodology has to argue why the problem is the right unit —
  or concede where it isn't.
- LangChain is running the universal gate right now, at scale, on
  some of the most drive-by-flooded repos on the planet. That is a
  natural experiment. Watch what it does to their issue quality and
  their contributor count.

## Addendum, the same evening: the taxonomies arrived

This note was gathered on the morning of 2026-08-18. By evening,
one of its sentences was dead. Good. That's the clock, measured.

We wrote: "The taxonomy reports don't even have a category for
it." True for the industry surveys we checked. False for academia,
which arrived while we were looking elsewhere:

- [arXiv:2603.26487](https://arxiv.org/abs/2603.26487) — "To Ban
  or not to Ban? How Open Source Projects Govern GenAI
  Contributions" (Yang, He & Zhou; submitted March 27, revised
  July 30, 2026). Twelve governance strategies, and the gate is
  one of them: strategy C1, "Scope and Intentionality Control,"
  including "PRs must have an associated actionable Issue." The
  gate is now a taxonomy cell. Read the label again, though:
  nobody will ever march under a banner that says "Scope and
  Intentionality Control." Categorized is not named.
- [arXiv:2607.04003](https://arxiv.org/abs/2607.04003) — "'AI Slop
  is DDoSing Open Source'" (Afroz et al., July 4, 2026). Eleven
  remediation strategies; one ("pre-review contribution gates")
  brushes the gate, and one — "shifting the unit of review from
  code to intent" — is a single conceptual step from this
  project's thesis. Unit-of-review-to-intent is a cousin of
  unit-of-record-to-problem. Whoever wrote that sentence is one
  follow-up paper away from the theory we haven't published.
- [arXiv:2605.16706](https://arxiv.org/abs/2605.16706) — Hora &
  Robbes (v2, July 13, 2026). Sorts AI policies into welcome /
  permitted / discouraged, plus disclosure, plus
  human-in-the-loop — and has no category for pre-approval at all.
  A citable absence.
- And the synthesis journalism has started:
  [codenote.net](https://codenote.net/en/posts/oss-ai-slop-contribution-policy-shift/)
  walks curl, Ghostty, and tldraw through the whole policy shift —
  descriptive end to end, names nothing.

What survives, stated precisely so the essay can cite it:
descriptive taxonomies exist; a name that carries does not; a
theory of the unit — problem versus person versus intent — does
not; an account of what "done" means, still nowhere; the genealogy
above, still published by nobody else.

What changes: the clock. Two academic groups are actively revising
papers in this exact space; one revised three weeks before this
addendum. The window is weeks, not months. The essay is drafted
next door in [essays/](../essays/) — go argue with it.

## Addendum two, 2026-08-19: Ghostty moved a third time

Verified today against the repository itself (pinned commit
7f62fe7): the vouch system now lives in
[CONTRIBUTING.md](https://github.com/ghostty-org/ghostty/blob/7f62fe70a288c5d35ebd3097e75c46017950bcc7/CONTRIBUTING.md)
— a "Vouch Request" discussion, a maintainer's `!vouch`, and
automatic closing of unvouched pull requests — while
[AI_POLICY.md](https://github.com/ghostty-org/ghostty/blob/7f62fe70a288c5d35ebd3097e75c46017950bcc7/AI_POLICY.md)
has become disclosure and human-in-the-loop rules plus something
new: a **public denouncement list.** "People who produce bad
contributions that are clearly AI (slop) will be added to our
public denouncement list... the list is public and may be used by
other projects to be aware of bad actors." That is a fourth gate,
and it isn't problem, person-you-vouch, or provenance — it is
**reputation**, exportable between projects: a blacklist where
the vouch is a whitelist. Nobody has theorized this one either.
The same file now says the quiet part kindly: "It's the people,
not the tools, that are the problem."

Count the moves: issue-gate (January), vouch (February), vouch
plus denouncement (by August). The most-copied policy author of
2026 is A/B-testing gates in public — while the thirty projects
that copied his January sentences still run the January version.
The theory deficit isn't academic; the field is iterating blind.
