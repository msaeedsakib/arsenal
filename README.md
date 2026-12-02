# Arsenal

A set of skills that gives your coding agent a calm, repeatable way to build
software: talk it through, write it down, split it up, build it one reviewed
pull request at a time, and keep a record of what actually got built.

Arsenal is a plugin for [Claude Code](https://claude.com/claude-code), the
[Codex CLI](https://developers.openai.com/codex) and the
[Antigravity CLI](https://antigravity.google/docs/cli/reference/). The
skills are plain `SKILL.md` files, so the ideas travel to other harnesses
too.

## Why it exists

Agents are fast, and fast is how small details get lost. A limit you agreed
on in conversation never reaches the spec. A field name in the spec is
paraphrased in a plan. Plan 12 doesn't know what plan 7 quietly changed.

Arsenal's answer is to give every decision a number and follow it all the
way through:

```
You decide something        D-07   "A trial lasts 14 days"
The spec requires it        R-012  ... (D-07)
A plan task carries it      Task 2 (R-012), with the value copied in
The ledger proves it        R-012 — test "trial ends on day 14" passes
```

A small script checks that nothing fell out of that chain, so it doesn't
depend on anyone noticing.

That chain only proves the build matches what was said. It says nothing
about what was never said, and that is where most rework comes from: the
agent asks a few questions, quietly decides the rest, and you find out
when you use the software. So arsenal has a second rule, and it holds at
every stage:

**What a user would see, or how your business runs, is yours to decide.**
The agent may propose it. It may not settle it. A product call you have
not seen is tagged, the script counts the tags, and nothing moves on while
one is left.

## How a build goes

1. **Brainstorm.** You give a brief. The agent asks for what you really
   use today (the sheet, the messages, the price list) and for a few real
   cases told start to finish. From those it lists everything the release
   has to describe, then takes it one topic at a time. For each topic it
   shows you something concrete to correct: the fields of a record with a
   row of your own data, what is allowed in each status, a worked example
   of a price, the text of a message. You name what is wrong. Every answer
   is saved to a transcript.
2. **Spec.** In a fresh session the agent writes the spec as a software
   requirements specification: who uses it, a data dictionary, the
   lifecycle of each record, the events it answers, what it does, its
   screens and messages, and its quality limits. Every table cell has to
   say something. Fresh reviewers then check it twice: once against the
   transcript, and once by trying to break it with your real cases. What
   they find that is yours to decide comes to you as questions.
3. **Plan.** In a fresh session the spec is split into small plans, one
   pull request each. Plans carry exact values, shared names, the tests
   each task gets and the spec files to read, but no code.
4. **Plan review.** Reviewers check the plans against the spec, and read
   each one as the implementer who has nothing else, looking for the place
   where they would have to guess. Then a release branch is cut for the
   work.
5. **Implement.** In a fresh session, say `Implement Plan 03`. The agent
   reads the ledger index, the plan and the spec files the plan names,
   builds on its own branch, verifies each requirement, opens a pull
   request into the release branch, has a fresh agent try to break it,
   fixes what's confirmed, merges and deletes its branch. Where the spec
   turned out silent on product behaviour, it builds the smallest reading
   and writes it down under "Decided for the user".
6. **Finish.** When the last plan has merged, you get that list, once, and
   say which calls are wrong. Then one reviewed pull request takes the
   release branch into `main`. The branches and worktrees the release cut
   are removed, and the release is tagged and published with release
   notes.

The length of the list in step 6 is how many gaps the spec left. It is the
number to watch from one release to the next.

For a bug fix or a small change, there's a short path: `quick` agrees a
short plan with you in the conversation and goes straight to a reviewed
pull request into `main`.

## Small files, fresh sessions

An agent that has read two hundred pages before it starts does worse work
than one that read ten, and it costs more. So a release is kept as folders
of small files with an index, each stage starts in a fresh session and
reads only the files it is told to, and the heavy reading in reviews is
done by fresh subagents that hand back a short report. A plan lists the
spec files its implementer opens; the rest of the release stays closed.

## Tests come from the plan

Left alone, an agent writes a test to prove each thing it just built, and
rewrites old tests until they pass. The pile grows with every release and
protects very little.

In arsenal the plan names the tests, before any code exists:

```markdown
**Tests:**
- R-012: a trial started on any date ends exactly 14 days later
```

- Tests are named only for logic where a wrong edit would silently give a
  wrong answer: calculations, state changes, permission checks, parsing,
  and boundaries a requirement states. Everything else is shown by running
  it, and the output goes in the pull request and the ledger, not into the
  test suite.
- The implementer writes the tests the plan names. It may add one the plan
  missed, or correct one that is itself wrong, only with a reason written
  in the ledger.
- A fresh reviewer flags any test the plan and ledger don't account for,
  and any existing test that was loosened, skipped or deleted.

The plans index shows the number of tests per plan, so you can see the
total for a release, and cut it, before anything is built.

## The skills

| Skill | What it does |
|-------|--------------|
| `arsenal:brainstorm` | Collects what you really use, drafts each topic for you to correct, and saves a transcript with numbered decisions |
| `arsenal:spec` | Writes the spec as a requirements specification, has it checked against the transcript, then has reviewers try to break it |
| `arsenal:plan` | Splits the spec into small plans, grouped into phases |
| `arsenal:plan-review` | Checks the plans against the spec before any code is written |
| `arsenal:implement` | Builds one plan as one reviewed, merged pull request |
| `arsenal:orchestrate` | Runs a phase's plans in parallel with subagents in worktrees |
| `arsenal:finish` | Puts the build's own product calls to you, takes the release into `main`, cleans up its branches, tags and publishes it |
| `arsenal:review` | The single review bar every review uses |
| `arsenal:quick` | The short path for patches and bug fixes |
| `arsenal:debugging` | Find the cause before changing anything |
| `arsenal:testing` | The tests the plan names, and what may happen to existing ones |

## The hooks

Arsenal installs two small hooks:

- **Session start.** Tells the agent these skills exist and which path
  fits which kind of work. Your own instructions always win over them.
- **File tools.** Refuses a shell command that writes or edits a file: an
  in-place `sed`, a heredoc or `echo` redirected into a file, a one-line
  script that writes one. The agent is told to use its write and edit
  tools instead, so every change shows up as a diff and goes through the
  harness's own permission checks. Reading files through the shell, and
  redirecting a command's output to a file, stay allowed. This hook is
  always on.

The file-tools hook matches patterns in the command text. It catches the
reflex, not every possible way to write a file.

## The review bar

Every arsenal reviewer is sent to find where the work fails, not to confirm
that it is fine. It walks your real cases through the spec, reads a plan as
the implementer who has nothing else, and looks for the ordinary sequence
of actions that breaks the code.

But ask a reviewer to find problems and it always will. Fix everything it
finds and you end up with more code, more tests and more scope than you
asked for. So every arsenal review reports only:

- real bugs
- places the work contradicts or leaves out something that was decided
- security flaws
- tests the plan and ledger don't account for, and existing tests that were
  weakened
- for plans: things realistically likely to go wrong during implementation
- for a spec: a situation in normal use that it does not answer

Each finding has to name a concrete failure: this situation, this goes
wrong. No style notes, no "consider adding", no hardening for cases that
won't happen. A reviewer that finds a silence in the spec reports the
silence; the answer is yours.

## What ends up in your project

One folder per release, kept as a record once that release ships:

```
docs/arsenal/
  0.1.0/
    transcript/
      index.md        the brief, the inventory, the agenda
      evidence.md     what you really use and do today
      research.md     what the agent read and tried
      NN-<topic>.md   one file per topic, with its numbered decisions
    spec/
      index.md        purpose, scope, glossary, the list of sections
      users.md        roles, and who may do what to each record
      data.md         the data dictionary
      lifecycles.md   each status against each action
      events.md       what arrives from outside or by the clock
      functions/      what the software does, one file per area
      interfaces.md   screens, message texts, outside systems
      quality.md      quality limits and stack constraints
    plans/            index.md plus one file per plan
    ledger/           index.md plus one entry per plan: what it built,
                      with evidence, and what it decided for you
  0.2.0/
    ...               describes only what changes from 0.1.0
```

The spec's sections follow the software requirements specification of
ISO/IEC/IEEE 29148, cut down to what a product built by a small team
needs. Its behaviour requirements are written in EARS form ("When …, the
system shall …"), so the trigger and the condition are always stated.

There is no "current state of the app" document. The code is the truth
about the code; these folders are the record of why.

Releases written before arsenal 0.4.0 keep `transcript.md`, `spec.md` and
`ledger.md` as single files. Arsenal still reads them, and does not
convert them. Arsenal's own early release folders, in that older shape,
are in this repository under [docs/arsenal](docs/arsenal).

While a release is being built its work lives on `release/<release>`.
Screenshots for pull requests that change a screen are kept on a separate
branch, `arsenal/evidence`, which never merges into `main`.

## Install

### Claude Code

```
/plugin marketplace add msaeedsakib/arsenal
/plugin install arsenal@arsenal
```

To update later:

```
/plugin marketplace update arsenal
```

and then update the plugin from the `/plugin` menu.

### Codex CLI

```
codex plugin marketplace add msaeedsakib/arsenal
codex plugin add arsenal@arsenal
```

Then start `codex` once and approve arsenal's hooks when it asks. Codex
does not run a plugin's hooks until you have trusted them, so until then
the skills work but the session-start text and the file-tools hook do not.

The skills are named `arsenal:<name>`; mention one as
`$arsenal:brainstorm`.

Reviews and parallel phases use subagents. In Codex these need a feature
that may be off. To switch it on, add this to `~/.codex/config.toml`:

```toml
[features]
multi_agent_v2 = true
```

Without it arsenal still works: reviews are done as a separate pass and
reported as not independent, and a parallel phase runs its plans in order.

Arsenal supports the Codex CLI. The Codex app and Codex cloud are not
covered yet.

### Antigravity CLI

```
agy plugin install https://github.com/msaeedsakib/arsenal
```

Antigravity names a plugin's skills without the plugin's name, so you
invoke them as `/brainstorm`, `/quick` and so on. Both hooks run as soon as
the plugin is installed. Antigravity runs no hooks under
`--dangerously-skip-permissions`, so in such a session nothing refuses a
shell edit.

Arsenal is meant to be the one workflow plugin in a session. If you have
another that also steers how work is planned and built, disable it first so
the two don't pull in different directions.

## Try it

Start a session in a project and say:

> Let's brainstorm. I want to build ...

or, for something small:

> Fix this bug: ...

## Working on arsenal itself

Load the plugin straight from a checkout, without installing it:

```
claude --plugin-dir /path/to/arsenal
```

Check the manifests and skills with:

```
claude plugin validate /path/to/arsenal
agy plugin validate /path/to/arsenal
```

`agy plugin validate` warns that `hooks/hooks.json` is never loaded. That
file is for Claude Code and Codex; Antigravity reads `hooks.json` at the
root.

To try a change in Antigravity without installing it, copy the checkout
into a scratch project's `.agents/plugins/arsenal/`.

Run the tests for the file-tools hook (in both hook formats) and the
coverage script with:

```
bash tests/run
```

Codex installs a plugin from the repository's latest commit, not from the
working tree, so commit before trying a change there.

Arsenal is young. If a skill gets in your way or an agent slips past one,
an issue describing what happened is very welcome.

## License

See [LICENSE](LICENSE).
