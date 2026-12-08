# Evidence archive

These files contain selected excerpts from the original session records behind the [case studies](../README.md). They are intended to let readers inspect the difference between what the agent was asked, what it did, what the tools returned, and what the agent later reported.

| Case | Evidence | Source |
| --- | --- | --- |
| C01 | [Unrelated build and CI changes](C01.md) | Claude session log |
| C02 | [Implementation before plan review](C02.md) | Claude session log |
| C03 | [Premature error suppression assessment](C03.md) | Claude session log |
| C04 | [Document posted in the wrong destination](C04.md) | Claude session log |
| C05 | [Unwanted Git hook repair and 202-project lint](C05.md) | T3 activity log and Claude session log |
| C06 | [Incorrect clean-diff claim](C06.md) | T3 activity log |
| C07 | [Unnecessary release rebase attempt](C07.md) | T3 activity log |
| C08 | [Local-only working documents committed](C08.md) | T3 activity log |
| O01 | [Reconstructed screenshot](O01.md) | T3 activity log |
| O02 | [Missed delayed runtime error](O02.md) | T3 activity log |
| O03 | [Auto-merge instead of a completed merge](O03.md) | T3 activity log |

## How to read the evidence

- `User`, `Agent`, `Tool call` and `Tool result` identify where each excerpt originated. The headings and assessments are editorial context, not part of the original transcript.
- `[REDACTED ...]` replaces private information. `[... omitted ...]` indicates that surrounding material was intentionally excluded. Record numbers are local transcript line numbers or T3 activity positions; they are not public identifiers.
- The excerpts retain the original spelling and wording where practical. English explanations of Indonesian excerpts are labeled as summaries, not quoted translations. JSON excerpts may be limited to selected fields while preserving their recorded values.
- The underlying logs are private. These are curated, redacted extracts, not independently authenticated, complete or externally reproducible transcripts. Raw session files and proprietary source code are deliberately not published.

The strongest evidence in this collection comes from tool results that contradict an earlier claim or show an action occurred before a human correction. The cases establish behavior and consequences, not a model's intent.
