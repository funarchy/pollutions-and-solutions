# Source map

Annotated inventory of everything that already exists about the
methodology. Research notes are non-binding groundwork: the book may
cite them; they decide nothing.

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

## Open research questions

- Has anyone already revised a work methodology for the agent era?
  This is the first research task; until it is done, the claim in
  [#1](../forum-drafts/0001-the-problem.md) stays a question, not a
  fact.
- Victor Papanek, *Design for the Real World* — first planned
  annotation. Its argument about designing for real needs versus
  manufactured wants crosses this methodology's argument about
  problems versus prescribed fixes.
- Does any organization publish acceptance criteria for its own work
  and report against them? Flagged in the prior-art research; no
  closer of that loop found yet.
