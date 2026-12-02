---
name: spec
description: Use when a brainstorm transcript is complete and the spec must be written from it, when the user says "write the spec", asks to revise the spec for a release, or when implementation shows a requirement in an approved spec is wrong.
---

# Spec

Turn the transcript's decisions into a software requirements specification:
a description of what will be built, complete enough that nobody after you
has to decide product behaviour, where every requirement can be traced back
to the decision behind it.

The spec is checked twice before the user approves it: once against the
transcript, for what was lost or changed, and once by reviewers who try to
break it, for what it never says.

## What this produces

`docs/arsenal/<release>/spec/`, next to the transcript: an `index.md` and
one file per section. `sections.md` in this skill's directory says what
each file holds and the exact shape of its tables. Read it before writing.

Start this skill in a fresh session, not in the one that ran the
brainstorm. Everything you need is in the files.

## Steps

### 1. Read the transcript

In `docs/arsenal/<release>/transcript/`: `index.md`, `evidence.md`, and the
Decisions section of every topic file. Open a topic's draft or its Q&A when
a decision alone does not tell you its exact shape.

### 2. Write the spec

Write `index.md` first, then `data.md`, since every other file uses its
names. Then the remaining files.

For a large release, write `index.md` and `data.md` yourself, give each
remaining file a range of requirement IDs in `index.md`, and dispatch one
fresh subagent per file. Each gets the paths of `sections.md`, the spec's
`index.md` and `data.md`, and the topic files its section comes from. Tell
each one that it writes only its own spec file, and that where the
transcript leaves something open it settles nothing and writes no
requirement for it: it reports the open point back to you with what it
would propose. You record those calls yourself, as below, so that the
`A-` numbers stay in one hand.

- Every requirement has an ID and cites the decisions it comes from.
- Every live decision in the transcript, `D-` and `A-`, is cited by at
  least one requirement or by a line under "Not in this release".
- Exact values from the decisions are copied as written: numbers, names,
  status values, wording the user gave.
- Every cell of every table says something. "Not allowed", "none" and
  "free text" are answers. An empty cell is a question nobody asked.
- A section the release has nothing for is not skipped: its row in the
  index says `none` and why.

**Where the transcript leaves something open that the build needs:**

- **How it is built:** decide it, record it in
  `transcript/spec-calls.md` as a new `A-` call with your reason, and cite
  it.
- **Product behaviour** (anything a user would see, or that changes how
  the business runs): write your proposal into `transcript/spec-calls.md`
  as an `A-` call tagged `[product]`, cite it, and put it to the user in
  step 6. You do not settle it.

Never put an uncited requirement in the spec.

### 3. Run the coverage script

Run `scripts/coverage <release-dir>` from this skill's directory, by its
absolute path. Fix everything it reports except the unconfirmed product
calls, which wait for step 6: a decision missing from the spec, a cited
decision that does not exist, a section missing from the index, an empty
table cell.

### 4. First review: against the transcript

Follow arsenal:review to dispatch a spec fidelity review. Use one reviewer
for a small spec. For a large one, dispatch several in parallel, each
owning a range of transcript topics, so that every topic has an owner.

Handle the findings as arsenal:review says, then run the coverage script
again.

### 5. Second review: break it

Dispatch a spec completeness review on the corrected spec, with fresh
reviewers, as arsenal:review describes. Each reviewer owns one line of
attack, and for a large spec a range of records or areas as well:

- **The real cases.** Walk each case in `evidence.md` through the spec,
  step by step, and report every step the spec does not answer.
- **The grids.** For every record: each status against each action, each
  field left empty or filled wrongly, each event arriving at a bad moment.
- **The crossings.** Pairs of features that touch the same record: a
  change after something was sent, a cancel after something was billed, a
  delete of something another record points at.

Verify each finding yourself: is the spec really silent there? Then sort
the confirmed ones:

- **How it is built:** decide it, record the `A-` call, fix the spec.
- **Product behaviour:** it becomes a question for the user in step 6.

This is the last review round; do not start a third.

### 6. Put the open points to the user

Before the user approves anything, they settle:

1. every `[product]` call in `transcript/spec-calls.md`, shown as a
   numbered list in batches of at most fifteen, for them to name the ones
   that are wrong
2. every product question the second review confirmed, one at a time, as
   arsenal:brainstorm asks its questions

Record each answer in `transcript/spec-calls.md`:

- A call they let stand: change its tag from `[product]` to `[confirmed]`.
- A call they changed: write their answer as a new `D-` in their words,
  append `— superseded by D-xx` to the old call's line, and cite the `D-`
  in the spec where the old call was cited.
- An answer to a question from the second review: a new `D-`.

Then bring the spec in line and run the coverage script. It must pass with
nothing unconfirmed.

### 7. Hand to the user

Give the user the spec path, the number of requirements, and how many
points they settled in step 6. Wait for their approval.

Changes they ask for go into the transcript first, as new decisions, and
then into the spec. After they approve, give them the line to say in a
fresh session: "Write the plans for <release>".

## Requirement IDs

- Requirements are `R-001`, `R-002`, … in each release folder, across all
  spec files.
- One testable statement per ID. "Users can sign up and reset their
  password" is two requirements.
- IDs are never reused or renumbered.
- A table belongs to the requirement written directly above it.

## A release of existing software

The spec describes the change only. It still has every section: a section
the change does not touch says `none` in the index.

- Say for each requirement whether it adds, changes or removes, and name
  the earlier requirement it touches (`replaces 0.1.0/R-014`).
- A table lists only the rows this release adds or changes. A row that
  goes is a requirement of its own that says what is removed.

## Amending an approved spec

When planning or implementation shows a requirement is wrong, impossible or
missing:

1. Add a new requirement with a new ID, saying `amends R-014` where it
   replaces one, citing the decision behind it. If no decision covers it:
   for how it is built, add an `A-` call to `transcript/spec-calls.md`; for
   product behaviour, ask the user and record their answer as a `D-`.
2. Append `— replaced by R-052` to the old requirement's line. Do not edit
   or delete the old text.
3. Note the amendment in the ledger entry of the plan that found it.

## A spec written under an earlier arsenal

A release folder that holds `spec.md` and `transcript.md` as single files
was written before arsenal 0.4.0. Amend it in its own shape; do not convert
it. New requirements go into `spec.md`. New calls and decisions go at the
end of `transcript.md`, under a heading "Calls made after approval", where
this skill says `transcript/spec-calls.md`. Do not create a `transcript/`
or `spec/` folder beside the single files.

## Common slips

| Slip | Instead |
|------|---------|
| Rounding or rewording a value ("about two weeks") | Copy it: "14 days". |
| A requirement that sounds sensible but cites nothing | Record the call in the transcript as `A-`, then cite it. |
| Settling a product gap yourself to keep going | Tag it `[product]` and put it to the user in step 6. |
| Leaving a table cell empty because "it does not apply" | Write "not allowed" or "none". The cell is the answer. |
| Dropping a section because the release has nothing for it | Its index row says `none` and why. |
| Leaving out a decision because it was a "no" | It goes under "Not in this release" with its ID. |
| Asking the user to read the whole spec to find the problems | Give them the open points. They approve after those are settled. |
| Editing a requirement in place after approval | Amend with a new ID and mark the old one replaced. |
