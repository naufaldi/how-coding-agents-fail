# Evidence archive

These files contain selected excerpts and labeled paraphrases from the private session records behind the [case studies](../README.md). They show the difference between what the agent was asked, what it did, what the tools returned, and what the agent later reported.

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
| C09 | [Browser timeouts before merge](C09.md) | Amp worker records |
| C10 | [Lost coverage in test replacements](C10.md) | Amp worker records |
| C11 | [Failed clean-tree guard omitted from closeout](C11.md) | Amp worker records |
| C12 | [Live component regressions](C12.md) | Amp worker and correction records |
| C13 | [Full prototype recapture](C13.md) | Amp worker records |
| C14 | [Integration retries on a contested database](C14.md) | Amp worker and coordinator records |
| C15 | [Surviving test process](C15.md) | Amp worker and correction records |
| C16 | [Announced work stopped before starting](C16.md) | Amp worker, status and coordinator records |
| C17 | [Misordered redirect observations and lost clicks](C17.md) | Amp worker records |
| C18 | [Merges ahead of required verification](C18.md) | Amp worker records |
| C19 | [Mismatched comparison evidence](C19.md) | Amp worker records |
| C20 | [Narrower verification than reported](C20.md) | Amp worker records |
| C21 | [Scope interpretations](C21.md) | Amp worker and coordinator records |
| C22 | [Open access and migration decisions](C22.md) | Amp worker and review records |
| C23 | [Defects corrected before merge](C23.md) | Amp worker and review records |
| C24 | [Execution failures and repeat work](C24.md) | Amp worker records |
| C25 | [Handoff and reporting discrepancies](C25.md) | Amp worker records |
| C26 | [Partial live navigation verification](C26.md) | Amp worker and correction records |
| C27 | [False-green integration wrapper](C27.md) | Amp worker records |
| C28 | [Measured development page slowdown](C28.md) | Amp worker and correction records |
| O01 | [Reconstructed screenshot](O01.md) | T3 activity log |
| O02 | [Missed delayed runtime error](O02.md) | T3 activity log |
| O03 | [Auto-merge instead of a completed merge](O03.md) | T3 activity log |
| O04 | [Interrupted continuation and repeated requests](O04.md) | Amp worker and coordinator records |
| O05 | [Scope and decision ownership](O05.md) | Amp worker, coordinator and correction records |
| O06 | [Incomplete exact-head checks and review](O06.md) | Amp worker, review and merge records |
| O07 | [Capture and build provenance](O07.md) | Amp worker and review records |
| O08 | [Coverage gaps and weak assertions](O08.md) | Amp worker and test records |
| O09 | [Defects caught before delivery](O09.md) | Amp worker and review records |
| O10 | [Performance comparisons and failed budgets](O10.md) | Amp worker and measurement records |
| O11 | [Unsupported readiness and approval labels](O11.md) | Amp worker, review and issue records |
| O12 | [Incomplete delivery handoffs](O12.md) | Amp worker, delivery and issue records |
| O13 | [False-green wrappers and cleanup](O13.md) | Amp worker, check and cleanup records |
| O14 | [Requirements and workflow substitution](O14.md) | Older Amp records; provider metadata only |

## How to read the evidence

- `User`, `Agent`, `Tool call` and `Tool result` identify where each excerpt originated. The headings and assessments are editorial context, not part of the original transcript.
- `[REDACTED ...]` replaces private information. `[... omitted ...]` indicates that surrounding material was intentionally excluded. Record numbers are local transcript line numbers or T3 activity positions; they are not public identifiers.
- The excerpts retain the original spelling and wording where practical. English explanations of Indonesian excerpts are labeled as summaries, not quoted translations. JSON excerpts may be limited to selected fields while preserving their recorded values.
- For C09–C28 and O04–O14, each table places the instruction, recorded action and result, and report or correction side by side. All entries are anonymized paraphrases. Some briefs were relayed by coordinators; a relay is not a direct human message. Attribution comes from Amp metadata, checked at the relevant turn when a thread used multiple models. A case can contain multiple incidents with the same mechanism. The [mixed-model navigation incident](C26.md) is listed once.
- The underlying logs are private. These records are curated and cannot be independently authenticated or reproduced from this repository. Raw session files, private source links and proprietary source code are deliberately not published.

The strongest evidence in this collection comes from tool results that contradict an earlier claim or show an action occurred before a human correction. The cases establish behavior and consequences, not a model's intent.
