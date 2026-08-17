# Repo bootstrap — pollutions-and-solutions

**Date:** 2026-08-17
**Status:** Approved design, pre-implementation

## What this repo is

The home of the pollutions-and-solutions methodology, developed as a
**book in progress** (Mark Manson register: fun, blunt, easy to read),
plus the research notes and theory feeding it. The methodology is
described in neutral form — no git, no GitHub, no tool vocabulary —
because the belief under test is that it works for every process, not
just software development.

Decisions made during brainstorming:

- **Identity:** book-in-development. The repo IS the book draft plus
  `research/`. The methodology spec emerges as chapters mature; there
  is no separate normative spec file at bootstrap.
- **Audience:** anyone who runs a process. Software is one worked
  example among others (offline shops, educational programs, social
  movements, families); every software example sits next to a
  non-software one.
- **Canonicity:** this repo grows into the canonical home of the
  methodology. The org repo (funarchy/org) eventually cites it, the
  way it cites research notes today; org keeps only its
  governance-specific binding rules.
- **Bootstrap scope:** book scaffold + drafted forum. No CI, no
  tooling, no issue templates yet — those arrive later as solutions
  to their own pollutions.
- **Privacy:** the production implementation of the methodology lives
  in a private repository. Public files refer to it only as
  "Funexpected internals" — never by repo name or path. (That the
  methodology is in production at Funexpected is already public via
  org's products/04.)

## Layout

```
pollutions-and-solutions/
├── README.md              # opens: "This repo's mission is to solve #1 well."
├── forum-drafts/          # issue bodies waiting for GitHub to come back
│   ├── README.md          # what these files are, lifecycle rule
│   ├── 0001-the-problem.md
│   ├── 0002-no-coherent-telling.md
│   └── 0003 … 0008        # the six open-area pollutions
├── book/
│   ├── voice.md           # the style contract
│   ├── outline.md         # working table of contents
│   └── chapters/          # one file per chapter; stubs at first
└── research/
    └── source-map.md      # annotated inventory of existing material
```

`forum-drafts/` lifecycle: GitHub is currently unavailable and the
repo has no remote. Each file is a ready-to-post issue body. When the
forum is up, drafts are posted in numeric order (so file 0001 becomes
issue #1) and each posted file is replaced by a link to its issue.
The forum is the discussion home; the repo stays the durable record.

## README

Opens with the mission line, same shape as sibling repos:

> This repo's mission is to solve [#1](forum-drafts/0001-the-problem.md) well.

(The link points at the draft file until the issue exists, then flips
to the issue URL.)

Then three short paragraphs: (1) what a pollution and a solution are —
two sentences, a teaser, not a spec; (2) what this repo is — a book in
development plus the methodology's research home; (3) a map of the
directories. The methodology text is tool-neutral; the README may say
"issue #1" because that is about *this repo's* forum, mirroring org's
convention where only tooling docs bind terms to tools.

## Issue #1 — the problem (forum-drafts/0001-the-problem.md)

Written as a pollution, four fields. Draft framing:

- **What's polluted:** The dominant way collaborative work is run is
  solution-first. Backlogs, trackers, and roadmaps are lists of
  prescribed fixes — declarative tasks — while the problem each task
  was meant to kill lives in someone's head. A prescription is welded
  to its moment: change the engine, the tool, or the team, and the
  task turns to garbage while the problem it was hiding quietly
  survives. A stated problem survives an engine change; a prescribed
  fix does not. The agent era makes this acute: agents generate
  plausible solutions at near-zero cost, so a process that accepts
  solutions as its input has no immune system left. Whether existing
  methodologies have been revised for this is unknown — checking is
  this repo's first research task. Either way they have not been
  re-integrated into the flows people actually run: software
  development, offline shops, educational programs, social movements.
  (Papanek made the parallel argument for design in *Design for the
  Real World*: most effort goes to polished answers to unexamined
  problems. This pollution is the same disease in how work is
  organized.)
- **Who it affects:** anyone who runs or lives inside a process where
  problems and authority coexist — which is roughly everyone.
- **Cost of not fixing:** processes keep optimizing for output of
  fixes instead of disappearance of problems, and agents amplify
  exactly that failure mode.
- **Acceptance criteria:** a problem-first methodology exists that is
  (a) stated neutrally, independent of any tool; (b) robust to
  engine/tool/team change because problems are recorded as problems;
  (c) revised for agent-era instruments; (d) shown to integrate into
  flows beyond software. Long-lived pollution — solutions land as
  "Part of #1".

## Issue #2 — no coherent telling (forum-drafts/0002-no-coherent-telling.md)

The scattered-artifacts pollution: the methodology exists only as
fragments — public governance docs in funarchy/org, plus Funexpected
internals — and only in software/governance dialects. There is no
single, neutral, readable telling a person outside those repos can
pick up. Whether anyone else has written such a telling is part of
the same research question flagged in #1. The book is the standing
solution to #2, itself "Part of #1".

## Pollutions #3–#8 — the open areas (forum-drafts/0003…0008)

Each written with the four required fields; working essences:

1. **"Task" is undefined.** Tasks exist in practice as rows bound to
   a solution, but what a task *is* — a mini-pollution? a promise? a
   checkbox? — is folklore. Every adopter reinvents it.
2. **Not everything that hurts is a pollution — or is it?** Ideas,
   opportunities, "wouldn't it be nice" don't describe harm. Does the
   vocabulary cover them, or is there a third thing? (The boundary
   rule covers decisions; this is the other boundary.)
3. **Routines have no home.** Payroll, backups, opening the shop:
   recurring work never "solves" anything and never ends. A
   methodology claiming to cover shops and schools must answer this
   or admit the gap.
4. **Selection is unsolved.** How does a pollution get picked up for
   work? Existing prioritization is deliberately minimal, with a
   stated guardrail — low priority must not become a silent
   graveyard — but no mechanism.
5. **Cadence is unexamined.** Do we need sprints at all? What rhythm,
   if any, does problem-first work want, and what happens to planning
   meetings?
6. **Estimation is unexamined.** What replaces story points when the
   unit of work is "make this problem disappear"? Do estimates even
   matter, and to whom?

Part III of the book cites these issues chapter by chapter, so the
book and the forum stay one system.

## book/voice.md — the style contract

- Mark Manson register: direct second person, blunt, funny,
  contrarian chapter titles. A story or concrete fire first, the
  principle second, the vocabulary word last — never define a term
  before the reader has felt the problem it names.
- Short sentences. No methodology-speak ("stakeholders", "alignment",
  "ceremony") except as objects of ridicule.
- Zero git/GitHub/tool vocabulary in the body text. Software examples
  allowed, but always next to a non-software one.
- Honest about what's unresolved: open questions are named in the
  text and point at open pollutions — the book practices what it
  preaches.
- Mild profanity allowed where it earns its keep.

## book/outline.md — working TOC

Three parts; chapter titles are placeholders to be Manson-ified
during writing:

- **Part I — The disease.** Why your task list is lying to you:
  declarative tasks, prescriptions welded to their moment, the
  problem living in someone's head. The power argument (prescribing
  is authority, describing isn't). The agent-era twist: infinite
  plausible solutions, no immune system. Papanek.
- **Part II — The method.** Pollution: writing down what hurts (the
  four fields, and why a solution sketch is allowed but never a call
  to action). Solution: one owner, visible work, done means the
  problem is gone. The boundary rule (changes a rule vs. applies a
  rule). Handoffs: who acts moves, who owns doesn't.
- **Part III — The open edges.** Tasks, routines, cadence, selection,
  estimation — each an open pollution, each chapter written as
  "here's what we know, here's what's genuinely unsolved." Beyond
  software: shops, schools, movements. Prior art and why-not-X
  (Scrum, Jira, suggestion boxes, RFC processes).

Each chapter is a file in `book/chapters/`; a stub is a title plus a
2–3 sentence promise of what the chapter will argue.

## research/source-map.md

Annotated inventory in two tiers, plus open questions:

- **Public sources**, with real links: funarchy/org
  `03-amendment-process.md` (the tool-neutral telling: the power
  argument, the boundary rule, the durable-record rule),
  `products/02-pollutions-n-solutions.md`, `products/04-rpps.md`,
  `research/problem-first-prior-art.md`, `research/ownership-models.md`.
- **Funexpected internals** (private, in production), described
  generically with no repo names or paths: the two-issue-type model
  (pollution with four required fields, task bound to a solution),
  the owner/handoff model (assignees move, ownership doesn't), the
  four workflow commands, duplicate detection on report, the
  contributor contract (pre-work proposal, handshake rule,
  append-only plan, shippable definition).
- **Open research questions:** has anyone already revised a work
  methodology for the agent era? (first research task — the claim in
  #1 stays a question until this is done); Papanek's *Design for the
  Real World* — first planned annotation, future `research/` note;
  the prior-art gaps org research flags (does anyone publish
  acceptance criteria for their own work and report against them?).

## Out of scope for bootstrap

- Issue templates, CI guards, any automation — later, as solutions
  to their own pollutions.
- Posting to GitHub — blocked on GitHub availability; the
  forum-drafts lifecycle covers the transition.
- Chapter prose beyond stubs — writing the book is the work that
  follows, not the bootstrap.
- A separate normative methodology spec — deliberately rejected
  (single identity: the book).

## Testing / verification

Markdown-only repo; verification is structural: every file named in
the Layout section exists; README's mission link resolves to the
draft file; every forum draft has the four required fields; no
occurrence of the private repo's name anywhere in the tree
(grep check); chapter stubs match outline.md one-to-one.
