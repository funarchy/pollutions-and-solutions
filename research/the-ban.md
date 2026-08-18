# The ban: gating the origin, and how that's going

Research note, gathered 2026-08-18 — same day as the addendum to
[the-gate.md](the-gate.md), and a follow-up to it: the gate has a
second rival. Non-binding groundwork: the methodology may cite
it; it decides nothing.

Verdict up front: the two flagship open-source game engines
answered the flood by gating neither the problem nor the person
but the *origin* — how the work was made. One of them has already
retreated, because provenance turned out to be unverifiable. The
other banned the robots while sitting on the oldest working
problem gate in software — and never mentioned it once. The map
now has three gates, and only one of them is checkable against
anything.

## Godot: owns the fire door, boards up the building

Godot has gated features behind accepted problems since 2019: the
main tracker refuses feature requests; problems go to a dedicated
proposals repo and wait for acceptance
([contributing](https://github.com/godotengine/godot/blob/master/CONTRIBUTING.md)).
The cleanest, longest-running problem gate in the field.

It did not save them. By March 2026 the project was drowning —
more than 4,600 open pull requests, review "demoralizing," and
co-founder Rémi Verschelde saying out loud: "I don't know how
long we can keep it up"
([Game Developer](https://www.gamedeveloper.com/programming/godot-co-founder-says-ai-slop-pull-requests-have-become-overwhelming),
[PC Gamer](https://www.pcgamer.com/software/platforms/open-source-game-engine-godot-is-drowning-in-ai-slop-code-contributions-i-dont-know-how-long-we-can-keep-it-up/)).

On June 30, 2026 the Godot Foundation
[rewrote its contribution policy](https://godotengine.org/article/contribution-policy-2026/):
autonomous agents and vibe coding banned outright; AI may not
generate substantial code; AI-generated text banned even in
human-to-human communication; what remains is disclosed use for
"menial things (like code completion, regex, or find and
replace)." Violations draw immediate, unappealable bans
([The Register](https://www.theregister.com/ai-and-ml/2026/07/01/godot-says-bye-bye-ai-bans-vibe-coded-contributions/5265344)).
Plus one new rule with a familiar smell: contributors with three
or fewer merged PRs need explicit maintainer permission for major
features — a person gate, keyed to tenure.

The policy names its own disease precisely: "PR review is the
largest bottleneck in the engine right now." Verschelde's stated
cure is not a gate at all: "more funding to pay maintainers is
the only viable solution"
([Yahoo/PC Gamer](https://tech.yahoo.com/ai/deals/articles/open-source-game-engine-godot-212524477.html)).

And here is the part that made us sit up: **the policy never
mentions the proposals repo.** The most successful problem-gate
operator in software met the flood and reached for an origin ban
and a tenure rule — not for its own gate. Two readings, both
honest, both belong in the record:

- Ours: the gate had no name and no theory, so even its most
  successful operator didn't recognize it as a general intake
  mechanism. You can't reach for a word that doesn't exist.
- The fair one: Godot's flood arrives as bug-fix PRs, and a
  problem gate does not make reviewing a *wanted* diff cheaper —
  it only eliminates the unwanted ones. If the bottleneck is
  review capacity for legitimate work, the gate is necessary, not
  sufficient. Godot is the proof of the difference, and the essay
  concedes it.

## Bevy: the ban meets the mirror test

Bevy ran the strict version: all AI-generated contributions
unmergeable — code and game assets both. Triage taught reviewers
the tells (needless verbosity, incoherence, misunderstanding the
change's own purpose) and gave them a label to nominate suspected
slop for closure
([triage docs](https://bevy.org/learn/contribute/reference/triage/)).

Then the mirror test. March 19, 2026:
[issue #23418](https://github.com/bevyengine/bevy/issues/23418)
points at a merged PR with Claude-authored function blocks and
asks, politely, whether the policy means anything. By August the
[policy page](https://bevy.org/learn/contribute/policies/ai/)
reads differently: disclosed, human-driven AI use in code is
allowed; the ban survives for media, prose, and communication.
The appendix explains the retreat with admirable honesty: "we
found that we could not fairly and reliably enforce or adjudicate
this policy," and under a total ban "there was a strong incentive
to defect: silently use AI, don't tell anyone about it" — while
unproven accusations damaged the community whether or not they
were true.

That is the origin gate's report card, filed by its own flagship:
**the artifact it gates cannot be verified.** Check a problem
against the world. Check a person against your address book.
Check provenance against nothing but vibes.

The ban family even has its own awards list now — a
[slopfree software index](https://codeberg.org/brib/slopfree-software-index)
on Codeberg, and a
[curated catalog](https://github.com/melissawm/open-source-ai-contribution-policies)
of AI contribution policies. Neither names any gate anything.

## The part that argues with us

One Bevy detail cuts at this project, so it goes in the record
instead of under the rug: Bevy bans AI-generated *prose* — issues
and PR descriptions included. Their lived experience is that
generated problem-reports burn readers the same way generated
fixes do; curl's flood already proved problem-shaped slop exists.
Our thesis says agents absorbing the clerical cost of
problem-capture is the flip that finally makes problem-as-record
viable. Both can be true — typed fields, checkable claims, and a
human owning the report are supposed to be the difference — but
"supposed to" is a hypothesis, not a result. Open question, owed
to the methodology and to Space's design: where exactly does
agent help
with capture end and generated slop begin? Nobody has drawn that
line. We have to, or Bevy's experience is the rebuttal to our
best argument.
