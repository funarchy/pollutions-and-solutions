# Source map

Annotated inventory of everything that already exists about the
methodology. Research notes are non-binding groundwork: the
methodology may cite them; they decide nothing.

## Public sources

- [funarchy/org 03-amendment-process.md](https://github.com/funarchy/org/blob/main/03-amendment-process.md)
  — the tool-neutral telling as used for governance: the power
  argument (prescribing solutions is a form of authority; describing
  problems is not), the boundary rule (changes a rule → pollution;
  applies a rule → decision), the durable-record rule, the decider's
  checklist, governance-health red flags.
- [funarchy/org products/02-pollutions-n-solutions.md](https://github.com/funarchy/org/blob/main/products/02-pollutions-n-solutions.md)
  — the methodology as a product: the three-way power split
  (reporter owns the observation, proposer owns the answer, decider
  owns only the verdict), the agent-age argument, and the explicit
  claim that this is not a software methodology.
- [funarchy/org products/04-rpps.md](https://github.com/funarchy/org/blob/main/products/04-rpps.md)
  — the software implementation: typed issues, enforcement
  automation, one accountable owner, rotating assignees, bound
  tasks.
- funarchy/org `research/problem-first-prior-art.md` (in review on
  [funarchy/org PR #6](https://github.com/funarchy/org/pull/6/files);
  not yet on main) — prior art: Godot proposals ("Don't write 'I
  need flour', write 'I want to bake a cake'"), problem-first issue
  templates, Shape Up, RFC and RFD processes, public roadmaps, open
  finances. Headline finding: problem-first *templates* are
  widespread, but nobody combines problem-first public work with
  public decisions and reporting against problem disappearance.
- funarchy/org `research/ownership-models.md` (in review on
  [funarchy/org PR #6](https://github.com/funarchy/org/pull/6/files);
  not yet on main) — steward-ownership prior art; adjacent to the
  methodology, not part of it.

## Funexpected internals (private, in production)

The methodology's software implementation runs in production at
Funexpected. It is not public; it is described here so readers know
it exists and what it proved. No names, no paths.

- The two-issue-type model: pollution (four required fields) and
  task (never stands alone; always bound to a solution).
- The owner/handoff model: one owner accountable end-to-end;
  assignees move, ownership doesn't.
- Four workflow commands covering reporting, proposing, task
  management, and handoff; reporting is the only surface exposed to
  end users.
- Duplicate detection on report: best-effort by design — a failed
  check never blocks a report.
- The contributor contract: pre-work proposal, a handshake rule for
  larger work, append-only plans (deviations are appended, so review
  compares plan against actual), and a "shippable" definition.

## Research notes

- [claims-audit.md](claims-audit.md) (2026-08-17) — the first
  research task, done: audits every claim in
  [#1](../pollution-drafts/0001-the-problem.md) against the field.
  Headlines: the solution-first claim survives only as a practice
  claim (prescriptions are orthodox; execution artifacts decay into
  task lists); "not re-integrated" is false for shops, movements,
  and education as stated; the agent-era solution flood is
  documented fact (curl, arXiv, Wikipedia); no named methodology
  has changed its input from solutions to problems — the closest is
  Ghostty's unnamed accepted-issue gate; no software ships
  problem-as-object + bound solutions + disappearance-verified
  closure + open cross-domain use together. Its suggested edits
  were applied in the 2026-08-18 rewrite of #1; the note itself is
  written in the project's voice.
- [the-gate.md](the-gate.md) (2026-08-18) — genealogy of the
  "no solution without an accepted problem" gate: decades of prior
  art (IETF adoption calls, PEPs, RFC processes, proposal repos,
  merge-blocking work-item policies), always scoped to big
  changes; Ghostty aimed it at the agent flood in Jan 2026 and
  ~30 projects adopted it within months (LangChain now gates all
  external PRs); Ghostty itself already pivoted to vouching
  people. Still unnamed and untheorized; none of the gates changes
  what "done" means. Supersedes the "one maintainer" framing in
  claims-audit.md and the earlier #1. Same-day addendum: academic
  taxonomies have now categorized (not named) the gate — the
  window is weeks.
- [the-ban.md](the-ban.md) (2026-08-18) — the origin gate, the
  gate's second rival: Godot's June 2026 near-total AI ban
  (owning the 2019 proposals gate and never mentioning it once —
  plus a tenure-keyed person gate) and Bevy's ban-and-retreat
  ("we could not fairly and reliably enforce or adjudicate this
  policy"). Three-gate map: problem / person / provenance — only
  the first is checkable against the world. Concedes what no gate
  fixes (review capacity for wanted work) and records the Bevy
  detail that argues against us: they ban AI-written issues.
- [closure-in-the-wild.md](closure-in-the-wild.md) (2026-08-18) —
  born from a review objection (QA verifies, A/B tests measure):
  concedes both, sharpens the claim — verification attaches to
  solutions, the default record auto-closes problems on merge
  (Bugzilla's 1998 VERIFIED state vs "fixes #123"), non-repro
  problems mostly have no record at all. Case study: three years
  of Bevy BSN (founder involved from day two) — a disciplined
  solution chain bottoming out in a typed `C-Goal` whose terminal
  state is "Completed": goals complete, problems die, and nothing
  in that record can die. Framing rule: goals aren't the villain;
  the type of the root is.

## Open research questions

- Victor Papanek, *Design for the Real World* — first planned
  annotation. Its argument about designing for real needs versus
  manufactured wants crosses this methodology's argument about
  problems versus prescribed fixes. (claims-audit.md caught #1's
  earlier gloss — "unexamined problems" — bending him; #1 now says
  "wrong problems".)
- Does any organization publish acceptance criteria for its own work
  and report against them? Flagged in the prior-art research; no
  closer of that loop found yet. Closest shipped mechanism:
  CAPA effectiveness verification (closed, compliance-driven) —
  see claims-audit.md.
- Why did IBIS fail for forty years despite the right ontology, and
  what does this methodology do differently? Raised in
  claims-audit.md; the methodology owes the reader that answer.
- Where does agent help with problem-capture end and generated
  slop begin? Bevy bans AI-written issues; curl drowned in
  problem-shaped slop; our thesis needs agent-assisted capture.
  The line is undrawn — see the-ban.md.
