---
name: review
description: Use when a spec, a set of plans, or a pull request needs reviewing, when dispatching a reviewer subagent, and when review findings come back and you must decide what to fix.
---

# Review

Every arsenal reviewer is sent to find where the work fails, and every
review uses one bar: real bugs, contradictions with or omissions of what
was decided, security flaws, tests that are not accounted for, for plans
the things realistically likely to go wrong during implementation, and for
a spec the situations in normal use it does not answer. Nothing below that
bar is reported, and nothing below it is fixed.

The bar and the output format live in `reviewer.md` in this skill's
directory. Reviewers read that file; you do not restate it.

## Dispatching a reviewer

Use a fresh subagent that has seen none of your session.

Its prompt contains only:

1. The kind of review: spec fidelity, spec completeness, plan or code.
2. "Read `<absolute path to reviewer.md>` first and follow it."
3. Absolute paths to what it reads:
   - spec fidelity review: the transcript folder and the spec folder
   - spec completeness review: the spec folder and the transcript's
     `evidence.md`, plus its line of attack: the real cases, the grids or
     the crossings
   - plan review: the transcript folder, the spec folder, the plans index
     and the plan files in its batch
   - code review: the plan, the spec files the plan lists under `Reads`,
     the ledger index and the entries the plan depends on, and the diff as
     a file outside the repository (`git diff <base>...HEAD > <file>`),
     plus the repository path. For a release written before arsenal 0.4.0,
     whose plans have no `Reads` line, give it `spec.md` and `ledger.md`. For an arsenal:quick change, the plan is the
     file holding the accepted Now / After / Unchanged plan, and there is
     no spec or ledger. For the final pull request of a release, the plan
     is every plan file of the release.
4. For large inputs, the slice it owns ("topics 1–4 of the transcript",
   "the booking and job records", "plans 01–06").

Give it paths, never pasted content or a summary of what you did. Do not
tell it what to ignore or what you think is fine. If the harness lets you
restrict a subagent's tools, make the reviewer read-only.

## When findings come back

For each finding:

1. **Check it has a concrete failure.** A finding without a specific
   situation and outcome is discarded.
2. **Verify it against the documents or the code.** Reviewers are sometimes
   wrong. Read the cited place yourself.
3. **Confirmed:** fix it. In code, a bug fix gets one test that fails
   before the fix when the project has tests for that area, as
   arsenal:testing says.
4. **Not confirmed:** leave the work as it is and note in one line why.

Fix only what the findings name. A finding is not a reason to improve
nearby code or documents.

**A confirmed silence about product behaviour is not yours to fill.** When
a finding shows the spec does not say what a user would see or how the
business runs in some situation, the answer is the user's: ask them, record
it in the transcript as their decision, and then fix the spec. Where the
silence is about how something is built, decide it and record your call.
The same goes for an untagged call of yours that a reviewer shows to be
product behaviour: tag it `[product]` and put it to the user.

If a finding shows the spec and the transcript disagree, or the plan and
the spec disagree, the earlier document wins: transcript over spec, spec
over plan. If the earlier document is itself the problem, that is the
user's decision; ask them.

## Recording a code review

Post the findings and what you did about each as one comment on the pull
request, so the record stays with the PR:

```
## Review

1. <title> — fixed in <commit>
2. <title> — not confirmed: <one line>
```

or `## Review` followed by `No findings.`

## Without subagents

Do the review yourself as a separate pass, reading `reviewer.md` first and
working only from the files, not from memory of writing them. Tell the user
the review was not independent.

## Common slips

| Slip | Instead |
|------|---------|
| Pasting the diff or your summary into the reviewer's prompt | Paths only. The reviewer reads the files. |
| Telling the reviewer "X is intentional, don't flag it" | Let it flag X. You judge the finding when it comes back. |
| Fixing a finding without reading the cited place | Verify first. A wrong fix for a wrong finding is two mistakes. |
| Answering a product silence yourself because the answer seems obvious | Ask the user. That is how gaps got built before. |
| Fixing extra things "while here" | Only confirmed findings get fixed. |
| Asking for a second full review after fixes | Verify the fixes by running the checks. Only the spec has two rounds, and they ask different questions. |
