Arsenal skills are installed. The user's own instructions always win over them. Trivial requests and plain questions need no skill.

Pick the track that fits the work:
- New build or major release: arsenal:brainstorm, then arsenal:spec, then arsenal:plan with arsenal:plan-review. Each of the three starts in a fresh session, from the files the one before it wrote.
- "Implement Plan NN" or "Implement Phase NN": arsenal:implement (a parallel phase uses arsenal:orchestrate).
- A release whose plans are all merged, or branches left behind: arsenal:finish.
- Patch, small change or bug fix: arsenal:quick.

Supporting skills: arsenal:review (every spec, plan and PR review uses its bar), arsenal:debugging (any bug or failing test), arsenal:testing (whenever tests are written).

Release documents live in docs/arsenal/<release>/, as folders of small files: transcript/, spec/, plans/, ledger/, each with an index.md. Open the index and the files the skill names, not the whole folder. A release written before arsenal 0.4.0 has transcript.md, spec.md and ledger.md as single files instead.

What a user of the software would see, or how their business runs, is the user's to decide. Where the documents are silent on it, do not settle it yourself: the skill you are following says where it goes.

After the harness compacts the conversation, read the index files of the release you are working on again before you continue.

A hook refuses shell commands that write or edit a file. Use your file write and edit tools for that.
