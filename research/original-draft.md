# The original telling of #1

The body of [issue #1](https://github.com/funarchy/pollutions-and-solutions/issues/1)
as first posted on 2026-08-19: one long telling of the pollution,
the research, and the fire, written before
[the essay](https://funarchy.org/the-problem-gate) existed to
carry the reasoning. Superseded the same week by the brief form
in [pollution-drafts/](../pollution-drafts/0001-the-problem.md);
preserved unedited below, because the record should show its own
history. Non-binding.

---

# Work runs solution-first — and solutions just became free

## What's polluted

Here's a game. Walk into any team — a software shop, a bakery, a
school district — and pick a random task off their board. Now ask:
what problem dies when this task is done? Enjoy the silence.

It's not that nobody writes problems down. People write problems
down beautifully. Toyota has done it since the fifties. Community
organizers have run "tell me what hurts" campaigns since the
forties. Every bug report ever filed is a problem recorded as a
problem. We checked, hard — receipts in
`research/claims-audit.md` — and the world is drowning in
problem-first templates, phases, and workshops.

Then watch what happens next. The problem statement gets framed and
hung on the wall, and everyone goes back to the task list. Somebody
dug through ~21,000 OKR goals — OKRs being the method invented
specifically to stop people from writing task lists. 52% were task
lists anyway: tasks or KPIs dressed up as outcomes. The agile user
story — "I want X, so that Y" — is a feature request wearing a
problem costume, and in practice teams cut off the "so that", the
only honest part. The factory version is the A3 sheet on the wall
that nobody has read since the consultant left. The bakery doesn't
even get a sheet. Problem statements rot into task lists wherever
anyone has measured.

And "done" means "the fix shipped," not "the problem is gone."
Those are two different events, and on most teams nobody can tell
you the difference, because the problem each task was meant to kill
lives in someone's head — and heads change jobs. The one industry
that honestly checks whether a problem came back is the one where
skipping that check gets you fined. A written problem survives a
tool change, a team change, a decade. A prescribed fix survives
nothing.

Now the fire. Agents generate plausible solutions at near-zero
cost, so a process that accepts solutions as its input has no
immune system left. This is not a prediction; it's the news. curl
killed its bug bounty after real vulnerabilities fell to under 5%
of submissions, while generated slop — polite, plausible — swelled
to roughly a fifth of the queue. arXiv stopped accepting unreviewed
survey papers in computer science. Wikipedia built a fast-track
deletion rule because deliberation can't match generation. Creating
became free; reviewing didn't. Every process whose front door
accepts solutions is now a target.

Has anyone rebuilt a methodology around this? We checked that too.
There are new manuals for bossing your *own* agents around. There
are fences — rate limits, bans, trust tiers. And there is a gate:
"no solution without an accepted problem." The gate is old —
standards bodies and language committees have run it for decades,
but only for big changes; when writing code was expensive, a small
unsolicited patch was a gift. In January 2026 one maintainer aimed
that gate at machine-assisted fixes — and within weeks some thirty
projects copied his exact sentences, and one of them now closes
*every* outside fix that lacks an approved problem. Merely
requiring a fix to name its problem filtered ~40% of the flood in
one reported case. A spreading pile of copied house rules — still
no name, no theory, and not one of them changes what "done" means.

Victor Papanek said it about design in 1971: polished answers to
the wrong problems. This pollution — work recorded as fixes while
the problems go unwritten — is the same disease in how work is
organized, and it just went airborne.

## Who it affects and how

Anyone whose job is run off somebody else's task list — which is
roughly everyone. The people who feel the problem have no standing
to name it. The people with authority prescribe fixes for problems
they don't feel. And the record that could connect the two is a
task list that answers to neither.

## Cost of not fixing

Teams keep counting fixes shipped instead of problems dead — and
agents pour gasoline on exactly that, flooding every inbox with
well-formatted answers to questions nobody wrote down. The
reviewers burn out first: curl's maintainers got so tired they
spent a month accepting nothing at all. Then the gates slam shut
for everyone, humans included. And the problems — patient,
unwritten, unkilled — outlive it all.

## Acceptance criteria

A problem-first methodology exists that is:

- stated neutrally, independent of any tool;
- worked from, not framed: the record people actually work from
  *is* the problem record — not a poster hanging next to the task
  list. Every prior attempt at problem-as-record tooling died
  exactly here, and the methodology must say why it won't;
- closed by evidence: a problem counts as done when it is
  demonstrably gone, not when a fix shipped;
- agent-proof: solutions enter only against recorded, accepted
  problems — the gate the maintainers improvised, given a name and
  a theory;
- shown to run beyond software: a shop, a school, a movement.

This is a long-lived pollution. Solutions land as "Part of #1".
