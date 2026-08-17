# Repo Bootstrap Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bootstrap the pollutions-and-solutions repo per the approved spec: README with the mission line, eight forum drafts, the book scaffold (voice, outline, 15 chapter stubs), and the research source map.

**Architecture:** Markdown-only repo, no build system. Four directories: `forum-drafts/` (issue bodies waiting for the forum), `book/` (voice contract, outline, chapter stubs), `research/` (source map), `docs/superpowers/` (specs and plans, already present). Verification is structural, not test-driven: files exist, links resolve, required fields present, no private repo names anywhere.

**Tech Stack:** Markdown, git. Prose hard-wrapped at ~72 characters (all content below is pre-wrapped — copy verbatim).

**Spec:** `docs/superpowers/specs/2026-08-17-repo-bootstrap-design.md`

**Privacy rule (applies to every task):** the production implementation lives in a private repository. No file may contain its name or the retired methodology name. The forbidden patterns live in the untracked `.privacy-patterns` file at the repo root (machine-local, gitignored, so the published tree never contains them); Task 7 greps with it. Refer to private material only as "Funexpected internals".

---

### Task 1: README and forum-drafts lifecycle note

**Files:**
- Create: `README.md`
- Create: `forum-drafts/README.md`

- [ ] **Step 1: Write `README.md`**

```markdown
# Pollutions and Solutions

This repo's mission is to solve
[#1](forum-drafts/0001-the-problem.md) well.

A **pollution** is a problem, written down as a problem: what hurts,
who it hurts, what it costs to ignore. Never a prescribed fix. A
**solution** is a concrete, owned piece of work that makes a
pollution disappear.

This repository is a book in development about running any process —
a software team, a shop, a school, a movement — problem-first. It is
also the research home of the methodology: prior art, theory, and
open questions live here alongside the draft.

## Map

- [forum-drafts/](forum-drafts/) — issue bodies waiting to be posted
  to the public forum; the numbered drafts become this repository's
  first issues.
- [book/](book/) — the draft: [outline](book/outline.md),
  [voice contract](book/voice.md), and chapters.
- [research/](research/) — non-binding groundwork:
  [source map](research/source-map.md) of everything that already
  exists, and research notes as they accumulate.
```

- [ ] **Step 2: Write `forum-drafts/README.md`**

```markdown
# Forum drafts

The public forum for this repository is not available yet, so issue
bodies wait here. Each numbered file is a ready-to-post issue: the
first line is the issue title, the rest is the body.

Lifecycle: when the forum is up, drafts are posted in numeric
order — file `0001` becomes issue #1, and so on. After posting, each
file's body is replaced with a link to its issue. Discussion happens
on the forum; outcomes land back in repository files.
```

- [ ] **Step 3: Verify links point at files this plan creates**

Run: `ls forum-drafts/README.md README.md`
Expected: both listed. (The `#1` link targets `forum-drafts/0001-the-problem.md`, created in Task 2 — a dangling link until then is expected.)

- [ ] **Step 4: Commit**

```bash
git add README.md forum-drafts/README.md
git commit -m "Add README with mission line and forum-drafts lifecycle"
```

---

### Task 2: Forum drafts 0001 and 0002 — the mission pollutions

**Files:**
- Create: `forum-drafts/0001-the-problem.md`
- Create: `forum-drafts/0002-no-coherent-telling.md`

- [ ] **Step 1: Write `forum-drafts/0001-the-problem.md`**

```markdown
# Collaborative work is run solution-first

## What's polluted

The dominant way collaborative work is run is solution-first.
Backlogs, trackers, and roadmaps are lists of prescribed fixes —
declarative tasks — while the problem each task was meant to kill
lives in someone's head. A prescription is welded to its moment:
change the engine, the tool, or the team, and the task turns to
garbage while the problem it was hiding quietly survives. A stated
problem survives an engine change; a prescribed fix does not.

The agent era makes this acute: agents generate plausible solutions
at near-zero cost, so a process that accepts solutions as its input
has no immune system left. Whether existing methodologies have been
revised for this is unknown — checking is this repository's first
research task. Either way, they have not been re-integrated into the
flows people actually run: software development, offline shops,
educational programs, social movements.

Victor Papanek made the parallel argument for design in *Design for
the Real World*: most effort goes to polished answers to unexamined
problems. This pollution is the same disease in how work is
organized.

## Who it affects and how

Anyone who runs or lives inside a process where problems and
authority coexist — which is roughly everyone. Teams execute tasks
whose reasons nobody can state; the people who feel the problems
have no standing to name them; the people with authority prescribe
fixes for problems they don't feel.

## Cost of not fixing

Processes keep optimizing for output of fixes instead of
disappearance of problems — and agents amplify exactly that failure
mode, flooding every process with plausible, well-formatted answers
to questions nobody wrote down.

## Acceptance criteria

A problem-first methodology exists that is:

- stated neutrally, independent of any tool;
- robust to engine, tool, and team change, because problems are
  recorded as problems;
- revised for agent-era instruments;
- shown to integrate into flows beyond software.

This is a long-lived pollution. Solutions land as "Part of #1".
```

- [ ] **Step 2: Write `forum-drafts/0002-no-coherent-telling.md`**

```markdown
# The methodology has no coherent telling

## What's polluted

The problem-first methodology exists only as fragments: public
governance documents in funarchy/org, written in a governance
dialect, and Funexpected internals, written in a software dialect
and not public. There is no single, neutral, readable telling that a
person outside those two contexts can pick up and apply. Whether
anyone else has written such a telling is part of the research
question flagged in #1.

## Who it affects and how

Anyone trying to adopt problem-first work outside the two places it
grew up in; future implementations, which have no reference to build
against; the authors, who re-derive the vocabulary from folklore in
every new context.

## Cost of not fixing

The methodology cannot spread and cannot be tested beyond software —
which is exactly the claim (#1) that most needs testing.

## Acceptance criteria

A book a person outside software can read and apply to their own
process, written with zero tool vocabulary, with the known unclear
areas either resolved in the text or standing as open pollutions.

The book developed in this repository is the standing solution to
this pollution, itself "Part of #1".
```

- [ ] **Step 3: Verify the four required fields are present in both files**

Run: `grep -c '^## ' forum-drafts/0001-the-problem.md forum-drafts/0002-no-coherent-telling.md`
Expected: `4` for each file (What's polluted / Who it affects and how / Cost of not fixing / Acceptance criteria).

- [ ] **Step 4: Commit**

```bash
git add forum-drafts/0001-the-problem.md forum-drafts/0002-no-coherent-telling.md
git commit -m "Draft issues 1 and 2: the solution-first pollution and the no-telling pollution"
```

---

### Task 3: Forum drafts 0003–0008 — the open-area pollutions

**Files:**
- Create: `forum-drafts/0003-task-is-undefined.md`
- Create: `forum-drafts/0004-not-everything-is-a-pollution.md`
- Create: `forum-drafts/0005-routines-have-no-home.md`
- Create: `forum-drafts/0006-selection-is-unsolved.md`
- Create: `forum-drafts/0007-cadence-is-unexamined.md`
- Create: `forum-drafts/0008-estimation-is-unexamined.md`

- [ ] **Step 1: Write `forum-drafts/0003-task-is-undefined.md`**

```markdown
# "Task" is undefined

## What's polluted

In practice, tasks exist as rows of work bound to a solution. But
what a task *is* — a mini-pollution? a promise? a checkbox? — is
folklore. The methodology defines pollutions and solutions precisely
and leaves its smallest unit of work undefined.

## Who it affects and how

Every adopter reinvents the definition, and the reinventions
disagree: some write tasks as prescriptions (importing exactly the
disease described in #1), some as problems, some as bare reminders.

## Cost of not fixing

The methodology's discipline stops at the solution boundary. Inside
a solution, work degenerates back into declarative task lists —
solution-first at small scale while claiming problem-first at large
scale.

## Acceptance criteria

The book states what a task is, how it relates to pollutions and
solutions, and whether a task may prescribe (and if so, why that is
safe there and not elsewhere).
```

- [ ] **Step 2: Write `forum-drafts/0004-not-everything-is-a-pollution.md`**

```markdown
# Not everything that needs doing describes a harm

## What's polluted

Ideas, opportunities, experiments, "wouldn't it be nice" — these
don't describe a harm, a friction, or an injustice, yet they need a
home in a process. It is unclear whether the pollution vocabulary
covers them (is an unexplored opportunity a cost?), or whether there
is a third thing besides pollutions and solutions. One boundary is
already drawn — changing a rule is a pollution, applying a rule is a
decision. This is the other, undrawn boundary.

## Who it affects and how

Anyone whose work is not purely reactive. A team that only fixes
what hurts never explores; if exploration has to be smuggled in as a
fake harm, the vocabulary corrupts exactly the way #1 warns against:
prescriptions in costumes.

## Cost of not fixing

Either the methodology silently forbids opportunity-driven work, or
people file fake pollutions and the problem-first discipline erodes.

## Acceptance criteria

The book draws the boundary explicitly: either it shows how
opportunities are honestly expressed as pollutions, or it names the
third thing and its rules.
```

- [ ] **Step 3: Write `forum-drafts/0005-routines-have-no-home.md`**

```markdown
# Routines have no home

## What's polluted

Payroll, backups, opening the shop, watering the plants: recurring
work never "solves" anything and never ends. Pollutions want to
disappear; solutions want to be done. A routine wants to happen
again next week. The methodology has no vocabulary for it.

## Who it affects and how

Every real process is mostly routines. A shop is mostly opening,
stocking, and closing; a school is mostly lessons; a software team
is substantially releases, reviews, and on-call. A methodology that
claims to cover shops and schools (#1) but only speaks of
disappearing problems describes the exceptional slice of their work.

## Cost of not fixing

Adopters either bolt a second system onto the side for recurring
work — at which point the methodology governs the minority of
effort — or force routines into pollution costumes ("it's polluted
that the shop is not open yet today"), which is noise.

## Acceptance criteria

The book states what a routine is and how routines relate to
pollutions — including whether a routine is itself a standing
solution to a standing pollution, or a genuinely separate thing.
```

- [ ] **Step 4: Write `forum-drafts/0006-selection-is-unsolved.md`**

```markdown
# Nothing says which pollution gets worked on

## What's polluted

Reporting is open to everyone and proposing is open to everyone, but
between the two sits an unexamined step: of all the open pollutions,
which one gets attention now, and who decides? Existing practice is
deliberately minimal — a priority ordering that is explicitly not a
validity judgment — with a stated guardrail (low priority must not
become a silent graveyard) and no mechanism behind it.

## Who it affects and how

Reporters, whose pollutions can sit unacknowledged forever without
anyone having decided anything; proposers, who don't know where
effort is welcome; deciders, who currently select by instinct and
absorb the blame for what instinct misses.

## Cost of not fixing

The graveyard forms silently. The most painful pollutions and the
most-worked-on pollutions drift apart, and the gap is invisible
because no step ever made the selection explicit.

## Acceptance criteria

The book describes a selection mechanism (or an honest minimal
stance) that says how pollutions get picked up, keeps the graveyard
visible, and does not turn priority into a gate on reporting or
proposing.
```

- [ ] **Step 5: Write `forum-drafts/0007-cadence-is-unexamined.md`**

```markdown
# Nobody knows if this needs sprints

## What's polluted

Problem-first work has no stated rhythm. Sprints, the default rhythm
of software teams, are built around committing to a batch of tasks —
exactly the unit this methodology refuses as its input. It is
unclear what, if anything, replaces them: fixed cadences, continuous
flow, seasonal cycles, nothing at all.

## Who it affects and how

Teams migrating from sprint-based processes have to answer "so when
is planning?" on day one, and currently the methodology shrugs.
Non-software processes — a school term, a shop's week — already have
natural rhythms the methodology neither uses nor acknowledges.

## Cost of not fixing

Adopters keep their sprint machinery out of habit and pour
pollutions into sprint planning as if they were tasks — recreating
the old process with new words.

## Acceptance criteria

The book takes a position on cadence: whether problem-first work
needs a rhythm at all, what the rhythm coordinates if it does, and
what replaces the planning meeting.
```

- [ ] **Step 6: Write `forum-drafts/0008-estimation-is-unexamined.md`**

```markdown
# Estimation is unexamined

## What's polluted

Story points, t-shirt sizes, and deadline dates all estimate tasks —
prescribed units whose size is knowable because the fix is already
chosen. "Make this problem disappear" has no obvious size: the same
pollution might fall to a one-line change or to a year of work. The
methodology says nothing about whether estimation is possible,
needed, or harmful.

## Who it affects and how

Owners, who are accountable for landing a solution but have no
sanctioned way to say how big it looks. Deciders and reporters, who
want to know "when will this stop hurting" and get either silence or
a number nobody believes. Anyone coordinating with the outside
world — budgets, school terms, seasons — which runs on dates.

## Cost of not fixing

Estimates sneak back in informally and un-owned — the worst of both
worlds: commitments without a method, dates without an author.

## Acceptance criteria

The book takes a position on estimation in problem-first work: what
may be estimated (solutions? tasks? never pollutions?), by whom, and
what the estimate is for.
```

- [ ] **Step 7: Verify all six files have the four required fields**

Run: `grep -c '^## ' forum-drafts/000[3-8]*.md`
Expected: `4` for each of the six files.

- [ ] **Step 8: Commit**

```bash
git add forum-drafts/
git commit -m "Draft the six open-area pollutions: tasks, boundaries, routines, selection, cadence, estimation"
```

---

### Task 4: Book voice contract and outline

**Files:**
- Create: `book/voice.md`
- Create: `book/outline.md`

- [ ] **Step 1: Write `book/voice.md`**

```markdown
# Voice

The contract for every chapter. Future co-authors — human or agent —
write the same book by following it.

- Mark Manson register: direct second person, blunt, funny,
  contrarian chapter titles.
- A story or a concrete fire first, the principle second, the
  vocabulary word last. Never define a term before the reader has
  felt the problem it names.
- Short sentences.
- No methodology-speak — "stakeholders", "alignment", "ceremony" —
  except as objects of ridicule.
- Zero git, GitHub, or tool vocabulary in the body text. Software
  examples are allowed, but always next to a non-software one: a
  shop, a school, a family, a movement.
- Honest about what's unresolved. Open questions are named in the
  text and point at open pollutions — the book practices what it
  preaches.
- Mild profanity allowed where it earns its keep. This is a Manson
  book, not a compliance manual.
```

- [ ] **Step 2: Write `book/outline.md`**

```markdown
# Outline

Working table of contents. Chapter titles are placeholders to be
Manson-ified during writing; filenames are stable. "Open pollution"
links point at forum drafts until the issues are posted.

## Part I — The disease

1. [Your task list is lying to you](chapters/01-your-task-list-is-lying-to-you.md)
2. [Prescribing is power](chapters/02-prescribing-is-power.md)
3. [The agent flood](chapters/03-the-agent-flood.md)

## Part II — The method

4. [Pollution: writing down what hurts](chapters/04-pollution-writing-down-what-hurts.md)
5. [Solution: one owner, visible work](chapters/05-solution-one-owner.md)
6. [The boundary rule](chapters/06-the-boundary-rule.md)
7. [Handoffs](chapters/07-handoffs.md)

## Part III — The open edges

8. [What even is a task](chapters/08-what-even-is-a-task.md) —
   open pollution [#3](../forum-drafts/0003-task-is-undefined.md)
9. [Not everything is a pollution](chapters/09-not-everything-is-a-pollution.md) —
   open pollution [#4](../forum-drafts/0004-not-everything-is-a-pollution.md)
10. [Routines](chapters/10-routines.md) —
    open pollution [#5](../forum-drafts/0005-routines-have-no-home.md)
11. [Picking what to fix](chapters/11-picking-what-to-fix.md) —
    open pollution [#6](../forum-drafts/0006-selection-is-unsolved.md)
12. [Do you need sprints](chapters/12-do-you-need-sprints.md) —
    open pollution [#7](../forum-drafts/0007-cadence-is-unexamined.md)
13. [Estimation](chapters/13-estimation.md) —
    open pollution [#8](../forum-drafts/0008-estimation-is-unexamined.md)
14. [Beyond software](chapters/14-beyond-software.md)
15. [Prior art, and why not Scrum](chapters/15-prior-art.md)
```

- [ ] **Step 3: Commit**

```bash
git add book/voice.md book/outline.md
git commit -m "Add the book's voice contract and working outline"
```

---

### Task 5: Chapter stubs

**Files:**
- Create: `book/chapters/01-your-task-list-is-lying-to-you.md` … `book/chapters/15-prior-art.md` (15 files, exact names from `book/outline.md`)

Each stub is the chapter title plus a short promise of what the
chapter will argue. Stub bodies below — copy verbatim.

- [ ] **Step 1: Write the Part I stubs (files 01–03)**

`book/chapters/01-your-task-list-is-lying-to-you.md`:

```markdown
# Your task list is lying to you

> Stub. This chapter opens the book with the fire: a task list where
> nobody can say why any item exists. It argues that a backlog is a
> pile of answers to forgotten questions — prescriptions welded to
> the moment they were written, while the actual problems live in
> someone's head and quietly outlive every fix.
```

`book/chapters/02-prescribing-is-power.md`:

```markdown
# Prescribing is power

> Stub. Describing a problem needs no authority; prescribing a fix
> is a claim to authority. This chapter makes the power argument and
> shows how most processes get it backwards — you're allowed to
> submit solutions but there's nowhere to say what hurts.
```

`book/chapters/03-the-agent-flood.md`:

```markdown
# The agent flood

> Stub. Agents generate plausible solutions at near-zero cost, so a
> process that accepts solutions as its input has no immune system.
> This chapter argues the agent era forces the problem-first turn,
> and connects it to Papanek: polished answers to unexamined
> problems, now at machine speed.
```

- [ ] **Step 2: Write the Part II stubs (files 04–07)**

`book/chapters/04-pollution-writing-down-what-hurts.md`:

```markdown
# Pollution: writing down what hurts

> Stub. The four fields — what's polluted, who it affects, cost of
> not fixing, acceptance criteria — and why writing a problem as a
> problem is harder and rarer than proposing a fix. Why a solution
> sketch is allowed but is never a call to action.
```

`book/chapters/05-solution-one-owner.md`:

```markdown
# Solution: one owner, visible work

> Stub. A solution is a concrete, owned piece of work: one person
> accountable end-to-end, work visible while it happens, and "done"
> meaning the problem is gone — not that a ticket changed color.
```

`book/chapters/06-the-boundary-rule.md`:

```markdown
# The boundary rule

> Stub. Changing a rule is a pollution; applying a rule is a
> decision. This chapter draws the line and shows the failure mode
> on each side — decisions dressed up as pollutions, and rule
> changes smuggled through as routine decisions.
```

`book/chapters/07-handoffs.md`:

```markdown
# Handoffs

> Stub. Who acts moves; who owns doesn't. How a solution visits a
> tester, a translator, a reviewer — in software or in a shop —
> without accountability diffusing along the way.
```

- [ ] **Step 3: Write the Part III stubs (files 08–15)**

`book/chapters/08-what-even-is-a-task.md`:

```markdown
# What even is a task

> Stub. Open edge. Tasks exist in practice as rows of work bound to
> a solution, but what a task *is* remains folklore. Written as
> "here's what we know, here's what's genuinely unsolved"; tracks
> [#3](../../forum-drafts/0003-task-is-undefined.md).
```

`book/chapters/09-not-everything-is-a-pollution.md`:

```markdown
# Not everything is a pollution

> Stub. Open edge. Ideas, opportunities, and experiments describe no
> harm — does the vocabulary cover them, or is there a third thing?
> Tracks [#4](../../forum-drafts/0004-not-everything-is-a-pollution.md).
```

`book/chapters/10-routines.md`:

```markdown
# Routines

> Stub. Open edge. Recurring work never "solves" anything and never
> ends, and every real process is mostly routines. Tracks
> [#5](../../forum-drafts/0005-routines-have-no-home.md).
```

`book/chapters/11-picking-what-to-fix.md`:

```markdown
# Picking what to fix

> Stub. Open edge. Between open reporting and open proposing sits an
> unexamined step: which pollution gets attention now, and who
> decides. Tracks
> [#6](../../forum-drafts/0006-selection-is-unsolved.md).
```

`book/chapters/12-do-you-need-sprints.md`:

```markdown
# Do you need sprints

> Stub. Open edge. Sprints commit to batches of tasks — the unit
> this methodology refuses as input. What rhythm, if any, does
> problem-first work want? Tracks
> [#7](../../forum-drafts/0007-cadence-is-unexamined.md).
```

`book/chapters/13-estimation.md`:

```markdown
# Estimation

> Stub. Open edge. "Make this problem disappear" has no obvious
> size. What may be estimated, by whom, and what for? Tracks
> [#8](../../forum-drafts/0008-estimation-is-unexamined.md).
```

`book/chapters/14-beyond-software.md`:

```markdown
# Beyond software

> Stub. The belief under test: this works anywhere problems and
> authority live together. Worked examples outside software — a
> shop, a school, a movement, a family — and what integrating the
> methodology into an existing flow actually looks like.
```

`book/chapters/15-prior-art.md`:

```markdown
# Prior art, and why not Scrum

> Stub. Who came close: problem-first proposal processes, Shape Up,
> RFC and RFD cultures, suggestion boxes — and why each stops short.
> Why not Scrum, why not a ticket tracker, why not another RFC
> process: most are solution-first by construction.
```

- [ ] **Step 4: Verify chapters match the outline one-to-one**

Run: `diff <(grep -o 'chapters/[a-z0-9-]*\.md' book/outline.md | sed 's|chapters/||' | sort) <(ls book/chapters/ | sort)`
Expected: no output (empty diff).

- [ ] **Step 5: Commit**

```bash
git add book/chapters/
git commit -m "Stub all fifteen chapters with their promises"
```

---

### Task 6: Research source map

**Files:**
- Create: `research/source-map.md`

- [ ] **Step 1: Write `research/source-map.md`**

```markdown
# Source map

Annotated inventory of everything that already exists about the
methodology. Research notes are non-binding groundwork: the book may
cite them; they decide nothing.

## Public sources

- funarchy/org `03-amendment-process.md` — the tool-neutral telling
  as used for governance: the power argument (prescribing solutions
  is a form of authority; describing problems is not), the boundary
  rule (changes a rule → pollution; applies a rule → decision), the
  durable-record rule, the decider's checklist, governance-health
  red flags.
- funarchy/org `products/02-pollutions-n-solutions.md` — the
  methodology as a product: the three-way power split (reporter owns
  the observation, proposer owns the answer, decider owns only the
  verdict), the agent-age argument, and the explicit claim that this
  is not a software methodology.
- funarchy/org `products/04-rpps.md` — the software implementation:
  typed issues, enforcement automation, one accountable owner,
  rotating assignees, bound tasks.
- funarchy/org `research/problem-first-prior-art.md` — prior art:
  Godot proposals ("Don't write 'I need flour', write 'I want to
  bake a cake'"), problem-first issue templates, Shape Up, RFC and
  RFD processes, public roadmaps, open finances. Headline finding:
  problem-first *templates* are widespread, but nobody combines
  problem-first public work with public decisions and reporting
  against problem disappearance.
- funarchy/org `research/ownership-models.md` — steward-ownership
  prior art; adjacent to the methodology, not part of it.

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
```

- [ ] **Step 2: Commit**

```bash
git add research/source-map.md
git commit -m "Map the public and private sources feeding the book"
```

---

### Task 7: Structural verification sweep

**Files:**
- No new files; fixes only if checks fail.

- [ ] **Step 1: Privacy grep — no private repo name, no retired methodology name**

Run: `grep -riEf .privacy-patterns . --include='*.md' --exclude-dir=docs`
Expected: no output. (`docs/` was reviewed by hand.) If anything
matches, rewrite the offending line to say "Funexpected internals"
(or drop the reference) and note the fix in the commit message.

- [ ] **Step 2: Every forum draft has exactly the four required fields**

Run: `grep -c '^## ' forum-drafts/0*.md`
Expected: `4` for every numbered draft (README.md is excluded by the `0*` glob).

- [ ] **Step 3: Outline and chapters match one-to-one**

Run: `diff <(grep -o 'chapters/[a-z0-9-]*\.md' book/outline.md | sed 's|chapters/||' | sort) <(ls book/chapters/ | sort)`
Expected: no output.

- [ ] **Step 4: README mission link resolves**

Run: `ls forum-drafts/0001-the-problem.md`
Expected: file listed.

- [ ] **Step 5: All relative links resolve**

Run:
```bash
for f in $(find . -name '*.md' -not -path './.git/*'); do
  d=$(dirname "$f")
  grep -o '](\([^)#]*\.md\|[^)#:]*/\))' "$f" | sed 's/^](//;s/)$//' | grep -v '^http' | while read -r t; do
    [ -e "$d/$t" ] || echo "BROKEN: $f -> $t"
  done
done
```
Expected: no `BROKEN:` lines.

- [ ] **Step 6: Commit any fixes**

```bash
git status --short
# if clean: done, nothing to commit
# if fixes were made:
git add -A && git commit -m "Fix verification findings from the bootstrap sweep"
```
