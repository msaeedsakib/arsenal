---
name: brainstorm
description: Use when starting a new build or a major release, or when the shape of a piece of work is not yet decided, and when the user says "let's brainstorm", "brainstorm this", "continue the brainstorm", or asks to discuss and decide a project before building it.
---

# Brainstorm

Decide the whole release with the user, one topic at a time, and leave a
transcript that the spec is later written from and checked against. Nothing
is built here.

For a patch or a bug fix, use arsenal:quick instead.

## The rule this skill exists for

The user knows their own work by recognising what is wrong, not by reciting
it up front. So you do not ask them to describe it in the abstract and you
do not fill the silence yourself. You collect what they really use, draft
something concrete from it, and let them correct the draft.

Anything a user of the software would see, or that changes how the business
runs, is the user's to decide: a field, a status, a rule, a default, a
number, a wording, a screen. You may propose it. You may not settle it
without them. How it is built is yours.

## What this produces

`docs/arsenal/<release>/transcript/` in the project, where `<release>` is
the version being built (`0.1.0`, `0.2.0`). The user's stated location or
naming wins over this default.

- `index.md`: the brief, the inventory, the agenda with each topic's state
- `evidence.md`: what the user really uses and does today
- `research.md`: what you read and tried
- `NN-<topic>.md`: one file per topic

The spec is written from these files and reviewers compare it against them,
so anything not written there is lost.

## Steps

### 1. Take the brief

If the user has not described the release yet, ask for the brief in one
open message with no options. Do not start asking detailed questions yet.

### 2. Collect the evidence

Ask the user for what the work in this release runs on today, and wait for
it:

- **What they use:** the sheet, the price list, the forms, the messages
  they send, screenshots of the screens they work in. For a release of
  existing software, also the screens of the running app that are wrong and
  what is wrong with each.
- **Real cases:** two or three that really happened, told from the first
  step to the last, in their words. One of them should be a case that went
  badly or needed a change halfway.

Write it into `evidence.md` as given: pasted text word for word, and for
each picture its columns, labels and a few real rows. If the user has
nothing for a part of the work, record that they said so.

### 3. Research

- **Existing software:** read the code the work touches until you can say
  how those parts work today and what this change would affect. Read the
  earlier folders under `docs/arsenal/` too: their specs say what was
  decided, their ledgers say what was actually built. Never ask the user
  something the code or those documents answer.
- **Old systems and old code** tell you what exists, not what the user
  wants. A field or a rule you found there is something to show the user in
  a draft, never a fact about their work.
- **Anything depending on outside facts** (a library, an API, a platform
  limit, how others solve this): look it up now. Where what gets built
  depends on how a library or an API behaves, try it in a scratch folder
  outside the repository and record what you ran and what you saw. Reading
  its documentation is not trying it.
- **A large codebase or many earlier releases:** dispatch fresh subagents
  to read and report back, so your session holds the findings and not the
  files.

Write what you looked for and what you found into `research.md`.

### 4. Write the inventory and the agenda

List everything this release has to describe, one line each, with where it
came from: the brief, the evidence, the code, or your own proposal.

- **roles:** who uses the software. People who only receive its messages
  are not roles; they appear as recipients.
- **records:** each kind of thing it stores
- **events:** what arrives from outside or happens on a timer
- **screens**
- **messages and documents** it sends or prints
- **outside systems** it talks to

List an item you found in the code or an old system even when you doubt it
belongs in this release. Scope decides that, not you.

Split the inventory into topics, so that every item belongs to exactly one
topic, and add the topics that are not items: scope, stack, quality. Scope
comes first: an item it drops is marked out in the inventory and leaves its
topic. Order the other topics so that earlier decisions feed later ones.
Keep topics small: one whose draft would run past about forty lines is two
topics.

Write `index.md` with the brief, the inventory and the agenda. Then show
the user the inventory and the numbered agenda, let them add, drop or
reorder, and bring `index.md` in line with what they say.

### 5. Work through each topic

For every topic, in order:

**a. Draft.** For each item the topic owns, write it in the shape it will
have in the software:

- a record: its fields in a table (field, what it means, who fills it,
  whether it can be empty, allowed values, example), the example taken
  from the user's own data, or "not given" where the evidence has none
- a record with statuses: a table of each status against each action, with
  what happens in every cell, including "not allowed"
- who may do what: each role against create, read, change and remove
- a rule or a calculation: one worked example with real numbers
- a screen: what it shows, what can be done on it, what it shows when
  empty
- a message: its full text

Number every line of the draft, in one count from the top of the topic to
its end; a table gets a number column, one number per row.

Mark each line **from you**, quoting the brief, the evidence or the answer
it comes from, or **assumed**.

- A line is from the user only when all of it is. A field that is on their
  sheet, with a meaning, a "who fills it" or an "empty or not" that you
  guessed, is an assumed line: quote what is theirs and say which parts
  are your guess.
- What you took from old code or an old system is assumed, and says where
  you took it from.
- A worked example that uses their numbers and your rule is assumed.

Write the draft into the topic file before you show it.

**b. Show it.** Give the user the draft with two or three lines on what the
topic is. Ask them to name the numbers that are wrong, missing or unclear.
Ask no decision questions in this message. Show at most fifteen assumed
lines in one message; a larger draft goes in parts.

**c. Wait.** Go on only when the user has answered. Record what they said
about each number as given.

**d. Ask, one question at a time,** for what you had no basis to draft and
for what their corrections opened. Use the ask-question tool, one question
per call.

- **How their work is done:** ask openly how it is done today. Offer no
  options and no recommendation; your options are guesses about their
  business.
- **A choice about the software:** offer options, the one you recommend
  first, and say what each changes about what gets built.

Ask only what changes what gets built and that neither the brief, the
evidence, the code nor earlier releases answer.

**e. Record after every answer.** Append the question, the options offered
and the user's answer to the topic file before asking the next question.

**f. Close the topic.** Write the topic's decisions into its file with IDs,
set the topic to `closed` in `index.md` with its ID ranges, then move to
the next topic's draft.

### 6. Sweep

After the last topic:

1. Read the Decisions sections of all topic files as a set. If a later
   answer changed or contradicts an earlier one, ask the user about it, one
   question at a time. Record the outcome.
2. Check that every inventory item sits in a closed topic.
3. Run `../spec/scripts/coverage <release-dir>` relative to this skill's
   directory, by its absolute path. Every product call it lists as
   unconfirmed goes to the user now. One they let stand: change its tag
   from `[product]` to `[confirmed]`. One they change: record their answer
   as a new `D-` and append `— superseded by D-xx` to the old call's line.
   Run the script until it lists none.

### 7. Hand over

Tell the user the brainstorm is complete, give the transcript path and the
number of decisions, and give them the line to say in a fresh session:
"Write the spec for <release>". Do not write the spec in this session.

## Working across sessions

Every answer is on disk before the next question, so a brainstorm can stop
and continue at any topic.

- **Starting or continuing a session:** read `index.md`, `evidence.md` and
  the topic file in progress. Read a closed topic's Decisions section only
  when the current topic depends on it.
- **When a topic closes** and this session has closed three topics, or the
  harness has compacted the conversation, tell the user this is a good
  place to start a fresh session and give them the line to say: "Continue
  the <release> brainstorm".

## Decision IDs

- User decisions are `D-01`, `D-02`, … in the order they are made, across
  all topic files of the release. What the user said in the evidence, in a
  correction or in an answer is a `D-`.
- Calls you made yourself are `A-01`, `A-02`, … and say why.
  - A call about how it is built has no tag.
  - A call about product behaviour is tagged `[product]` until the user has
    seen it. An assumed line the user let stand becomes `[confirmed]`. One
    they corrected is a `D-` in their words.
  - No `[product]` tag is left when the brainstorm ends.
- IDs start again at 01 in each release folder. To point at another
  release, write the folder first: `0.1.0/D-07`.
- IDs are never reused or renumbered. A changed decision gets a new ID, and
  the old line gets `— superseded by D-xx` appended.
- One decision per ID. An answer that settles two things becomes two IDs.
- Write each decision so it can be read alone, with its exact values: "A
  trial lasts 14 days", not "trial length as discussed".
- Things the user decided not to build are decisions too, and get IDs.

## Transcript format

Each decision is a bullet that starts with its bold ID, exactly as below.
The coverage script finds decisions by that shape.

`index.md`:

```markdown
# <Project> <release> — Brainstorm

## Brief
<the user's brief, in their words>

## Inventory
| Item | Kind | From | Topic |
|------|------|------|-------|
| transport job | record | the planning sheet | 3 |

## Agenda
| # | Topic | File | State | Decisions |
|---|-------|------|-------|-----------|
| 1 | <name> | 01-<name>.md | closed | D-01 to D-06, A-01 to A-04 |
| 2 | <name> | 02-<name>.md | open | |

## Sweep
<what the sweep found and how it was settled>
```

A topic file:

```markdown
# Topic 1: <name>

## Draft
<the draft as shown to the user, with its numbered lines>

## Corrections and Q&A
**On 4 and 7:** <what the user said, as given>

**Q1.** <question>
Options: <option> / <option>, or "asked openly"
**Answer:** <the user's answer, including anything they typed>

## Decisions
- **D-01** <decision with exact values>
- **A-01** [confirmed] <product call the user let stand> — <why>
- **A-02** <call about how it is built> — <why>
```

## Without an ask-question tool

Ask in plain text: one question per message, numbered options where the
question has them, recommended option first, and wait for the reply.

## Common slips

| Slip | Instead |
|------|---------|
| Starting the agenda from the brief alone | Collect the evidence first. The brief is what they remembered to say. |
| Explaining a design in prose and asking "does that sound right?" | Show the table, the worked example, the message text. They correct what they can see. |
| Offering options for how their business works | Ask how it is done today. Options are for choices about the software. |
| Presenting a field found in old code as "what the team uses" | It is an assumed line in the draft until the user says so. |
| Marking a row "from you" because the column is on their sheet | Its meaning and its rules are your guess. The line is assumed, and says which parts. |
| Settling a product call yourself because the answer seems obvious | Draft it as assumed and show it. Only the user confirms it. |
| Several questions in one call | One per call. The next question depends on this answer. |
| Updating the transcript at the end of a topic | Append after every answer. A compacted session loses what was not written. |
| Summarizing the user's answer | Record it as given, including free text they typed. |
| Recording your own choice as a `D-` | Your calls are `A-`. The user only decided what they saw or said. |
| Carrying on into the spec in the same session | Hand over. The spec starts fresh, from the files. |
