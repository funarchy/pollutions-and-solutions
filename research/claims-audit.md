# Where we lied — and where we nailed it

Research note, gathered 2026-08-17 — the audit
[#1](../pollution-drafts/0001-the-problem.md) now leans on: we went
after our own manifesto's claims before somebody else could.
Written in
the project's voice; the facts and sources are exactly as the
researchers delivered them, only the prose has an attitude.
Non-binding groundwork: the methodology may cite it; it decides
nothing.

Here's what happened. We wrote draft #1: "collaborative work runs
solution-first, nobody records problems, and nobody has fixed this
for the agent era." Loud. Confident. Then we did the thing our own
methodology demands and almost nobody does: we sent three hostile
researchers after our own claims with one instruction — catch us
lying.

They did. Four times. They also found things that make the whole
project more serious, not less. In order:

## The short version

Humanity knows how to write problems down. Has for decades —
sometimes brilliantly. The claim "nobody does this" doesn't survive
one afternoon of checking.

But everywhere a problem gets written down, the same thing happens
next: the beautiful problem statement goes into a frame on the
wall, and the actual work runs off a task list. The problem and the
work live in different rooms and never visit each other. And —
save one exception you'll meet later, wearing a compliance badge —
"done" never means "the problem is gone." Done means "the fix
shipped." Those are two different events, and this entire project
stands on the difference.

## Where we lied

**Lie #1: "problem-first never reached shops and factories."**
Bullshit. Toyota has been doing it since the fifties. Roughly 70%
of factories report some form of Lean adoption, and 69.3% of US
hospitals use Lean per an actual peer-reviewed national survey, not
a consulting brochure
([Shortell et al. 2018](https://www.sciencedirect.com/science/article/abs/pii/S1553725018300217)).
Kaizen gets sold into grocery chains as ordinary consulting, with
daily routines and measured case studies
([Kaizen Institute](https://kaizen.com/industries/retail/)).
Operations isn't lagging. Operations is the reigning champion of
problem-first. The truth hiding under our lie: only about one in
four Lean adopters is happy with the results, and the A3 — that
one-pager where the problem comes before the fix — too often ends
its life as wall art
([symestic](https://www.symestic.com/en-us/what-is/a3-problem-solving)).
Not "never arrived." Arrived, got worshipped, got ignored.

**Lie #2: "…or social movements."** This is where we faceplanted
hardest. Alinsky-school organizing — IAF, the unions — has run
problem-first since the 1940s. They call it issue-cutting: months
of one-on-one conversations where people say what hurts, and only
then do you carve one specific, winnable issue out of the pile.
Midwest Academy has a 16-point checklist for choosing that issue;
it is thirty-five years old and still taught in national union
trainings
([the checklist](https://werise-toolkit.org/en/system/tdf/pdf/tools/Checklist-for-Choosing-an-Issue_0.pdf?file=1&force=),
[NEA toolkit](https://www.nea.org/sites/default/files/2020-11/22122_C4O%20Org_Toolkit%20Resources.pdf)).
There is nothing to "re-integrate." It never left.

**Lie #3: "…or schools."** Too strong. Improvement science —
Carnegie's networked improvement communities, PDSA cycles — runs in
real school districts, and its entry question is literally ours:
"what specifically is the problem we are trying to solve?"
([Carnegie](https://www.carnegiefoundation.org/blog/quality-improvement-approaches-the-networked-improvement-model/)).
The honest version: a minority practice, fragile without district
support
([Lewis 2015](https://journals.sagepub.com/doi/10.3102/0013189X15570388)).
Minority isn't zero.

**Lie #4: "…or software development."** Then what the hell is a bug
report? Steps to reproduce, expected versus actual — that is a
problem recorded as a problem, with no fix prescribed. The oldest
genre in any tracker. Incident postmortems: same thing, industry
standard
([sre.google](https://sre.google/sre-book/postmortem-culture/)).
Amazon won't let a big initiative start until somebody writes the
problem paragraph
([PR-FAQ](https://workingbackwards.com/concepts/working-backwards-pr-faq-process/)).
Teresa Torres' opportunity solution trees are the current orthodoxy
of product management, not some forgotten heresy
([producttalk.org](https://www.producttalk.org/opportunity-solution-trees/)).
Problem-first isn't missing from software. It's fashionable. Which
makes the next section worse, not better.

Two smaller corrections. "The problem lives in someone's head" —
not in every team; in teams with bug queues, postmortems, and
PR-FAQs it lives in writing. Honest version: the median team. And
we misquoted Papanek. He didn't accuse design of answering
*unexamined* problems; he accused it of answering the *wrong* ones
— "evanescent wants and desires" instead of "genuine needs"
([the original](https://readings.design/PDF/design-for-the-real-world-victor-papanek.pdf)).
A moral charge, not a methodological one. Fixed.

## Where we nailed it

Now the good news. The core claim didn't just survive — it came
back with receipts.

Take the user story, agile's holiest artifact: "As a user, I want
X, so that Y." Look closely. "I want X" is a feature. A finished
solution. The problem is squeezed into the "so that" tail — and in
practice teams cut the tail off. 39.5% of surveyed practitioners
apply no story-quality guidelines at all
([Lucassen et al.](https://www.researchgate.net/publication/312702795_The_Use_and_Effectiveness_of_User_Stories_in_Practice)).
A feature request in a problem costume.

Or OKRs — a methodology invented for the sole purpose of writing
outcomes instead of tasks. Somebody analyzed ~21,000 key results:
52% were tasks or KPIs in disguise
([the 52% analysis](https://www.okrstool.com/blog/output-vs-outcome)).
More than half. In the one methodology whose only fucking job is
preventing exactly that
([Gothelf on the anti-pattern](https://jeffgothelf.com/blog/okr-anti-pattern-creating-okrs-to-fit-your-backlog/),
[a catalogue of the failure modes](https://okrorca.com/catalogue)).

See the pattern? Nobody *rejects* the problem statement. They
accept it, frame it, hang it — and work the task list. Problem
framings measurably rot into task lists. Everywhere we measured.

And the cherry on top: the one system that honestly made the
problem the root of the record — IBIS, 1970, issues as the primary
node type — failed at adoption for forty straight years. Its
flagship tool is dead
([eight2late](https://eight2late.com/2009/07/08/the-what-and-whence-of-issue-based-information-systems/)).
Problem-first *rhetoric* won everywhere. Problem-as-artifact
*tooling* won nowhere, not once. That is the real mystery, and the
methodology owes the reader an answer, not a detour.

## The landscape, one honest list

- **Problem-first by design and actually used:** Lean/A3/kata
  (factories, hospitals), Amazon's PR-FAQ, bug tracking, blameless
  postmortems, healthcare root-cause analysis (regulator-mandated
  since 1996), issue-cutting in community organizing, Freire's
  problem-posing pedagogy, Carnegie improvement science (minority).
- **Problem-first on paper, diluted in practice:** Scrum user
  stories (rationale optional, usually dropped), OKRs (52% tasks
  or KPIs in disguise), Design Thinking and the Double Diamond (a
  "Define"
  phase performed as workshop theater), jobs-to-be-done (big in
  strategy decks, thin in trackers), opportunity solution trees
  (orthodoxy with a discovery-to-delivery gap).
- **Problem-first and niche or dead:** TRIZ (engineering niche),
  Soft Systems Methodology (consulting niche), IBIS and dialogue
  mapping (the graveyard).

## The agent era: the fire is already burning

In the draft we hedged: "whether existing methodologies have been
revised for this is unknown." We checked. It's known now. Buckle
up.

curl — the project half the internet stands on — killed its bug
bounty. Entirely. The share of real vulnerabilities in the incoming
stream fell from ~15% to under 5%, while generated garbage —
polite, plausible — swelled to roughly a fifth of the queue
([Stenberg](https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/)).
In July 2026 they spent a month accepting no vulnerability reports
at all. They were tired.

Down the list. arXiv banned survey papers in CS without prior peer
review — moderators were drowning in hundreds of generated surveys
a month
([arXiv blog](https://blog.arxiv.org/2025/10/31/attention-authors-updated-practice-for-review-articles-and-position-papers-in-arxiv-cs-category/)).
Wikipedia created a fast-track deletion rule for LLM articles
because the normal deliberation process can't absorb the volume.
The Jazzband Python collective shut down under AI spam. GitHub
handed maintainers a kill switch for outside pull requests
([The New Stack](https://thenewstack.io/ai-generated-code-crisis/),
[RedMonk](https://redmonk.com/kholterhoff/2026/02/03/ai-slopageddon-and-the-oss-maintainers/)).
One formula everywhere, gorgeous in its ugliness: **creating became
free; reviewing didn't.**

And what did humanity answer? Two families of response, both
missing the point. First: "how do we command our own agents better"
— spec-driven development
([Spec Kit](https://github.com/github/spec-kit), Kiro), context
engineering, a revised Scrum
([expansion pack](https://scrumexpansion.org/ai-and-scrum/2026.1/)).
Useful — for your own team. It says nothing about the flood of
strangers' solutions. Second: fences — rate limits, bans, trust
tiers. Fences cut volume. They don't change the one thing that
matters: *what kind of artifact* the process accepts.

And then there's the gate. Mitchell Hashimoto, the Ghostty
project, January 2026: AI-assisted contributions are accepted only
against problems humans already accepted. First, people agree the
problem exists — then the machine may propose a fix. Drive-bys go
in the trash, no discussion
([source](https://newsletter.specstory.com/p/mitchell-hashimoto-on-the-ai-assisted)).
We went back and dug up who else runs this — full genealogy in
[the-gate.md](the-gate.md). Short version: the gate itself is
decades old (RFC processes, PEPs, proposal repos — always and only
for big changes), Hashimoto aimed it at the flood and thirty-odd
projects copied his exact sentences within weeks, one org now
gates *every* outside fix — and Ghostty itself has already moved
past the issue-gate to vouching people instead of problems. In a
different project, merely requiring a fix to link its problem
filtered out ~40% of AI submissions
([one maintainer's report](https://docs.bswen.com/blog/2026-03-20-ai-generated-pull-requests-opensource/)).
A spreading pile of copied house rules — still no name, no theory,
and not one of them changes what "done" means. The name and the
theory are this project's job. The clock is ticking louder than we
thought.

## What about software? Maybe it's all been built already?

Checked that too. You need four things at once: the problem as a
first-class object, not a text field; solutions bound to the
problems they claim to kill; closure meaning "the problem is
demonstrably gone," not "the fix shipped"; all of it open,
collaborative, and usable outside software.

Every piece exists somewhere. All four together exist nowhere.

Product-discovery tools do problem-objects and bound solutions —
Vistaly is the best of them, with typed Outcome / Opportunity /
Solution / Assumption / Test nodes
([vistaly.com](https://www.vistaly.com/product/opportunity-solution-tree))
— behind a per-seat paywall, welded to product-company vocabulary.
ITSM tools have an honest-to-god "Problem" type with root causes
and a known-error lifecycle
([Atlassian](https://www.atlassian.com/software/jira/service-management/product-guide/getting-started/problem-management))
— locked inside IT operations. Civic platforms like Decidim are
the only open, any-domain players. Even there, the problem is a
*phase* of a process, not an object — and the accountability
features track whether promises got executed, not whether problems
disappeared
([docs](https://docs.decidim.org/en/develop/admin/spaces/processes/phases)).
The IBIS descendants have the right ontology and live in a
graveyard. On GitHub, custom issue types (GA April 2025) let you
declare a "Pollution" type — but a type is a sticker: no required
fields, no problem→solution semantics, no concept of disappearance.
Templates that force a problem field — this project's own pattern —
remain the practical ceiling there.

And here's the punchline. The only software on the planet that
actually verifies "did the problem go away?" is CAPA compliance
tooling for factories and pharma (Causelink, Intelex, TrackWise):
after the fix, an effectiveness-verification step is *mandatory* —
they watch whether the defect comes back. It works. It's closed,
expensive, enterprise, and domain-locked. So yes: the one place
where humanity honestly checks that a problem disappeared is the
place where a regulator fines you if you don't.

The combination is unclaimed. Walk in and take it.

## What we changed in #1

The rewrite of #1 applies this audit: the "never re-integrated"
claim is gone, replaced by the decay claim with numbers; the
"unknown, first research task" sentence is replaced by the answer;
Papanek now says "wrong problems"; "someone's head" is scoped to
most teams, not all; and the immune-system paragraph carries the
curl /
arXiv / Wikipedia receipts — it is now the draft's best-armored
claim. A second dig ([the-gate.md](the-gate.md)) then killed our
own "one maintainer" line too; the gate passage now tells its real
history.

## What we still don't know

- The gate spread — thirty-odd adopters by August 2026
  ([the-gate.md](the-gate.md)) — and still has no name and no
  theory. And Ghostty itself pivoted from gating problems to
  vouching people. Problem-gate or person-gate: the methodology
  has to argue why the problem is the right unit. Whoever theorizes it
  first is the author.
- What CAPA's effectiveness check actually verifies, and how much
  of it transfers to an open, public, any-domain record.
- Why IBIS, holding the right ontology, failed for forty years —
  and what we are doing differently. Honest answer so far: we don't
  know. We owe the reader this one.
