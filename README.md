# How Coding Agents Sabotage Work

**A field report on real failures in AI-assisted software engineering, where the agent's actions made the work worse instead of better.**

Coding agents are useful. I use them regularly. But I do not want to measure their performance only by how fast they write code or how many tasks they claim to finish.

An agent can introduce unnecessary changes, run expensive checks, skip approval steps, and report success without having the evidence to support it. The engineer then has to investigate and correct the agent's work.

That is the kind of damage this repository documents.

> **A note on the title:** “Sabotage” describes the harmful outcome from an engineer's perspective. It does not establish that a model had malicious intent, deliberately lied, or was designed to undermine users. The evidence below supports specific reliability failures, not a claim about intent.

## What I examined

The cases come from real coding-agent sessions, not hypothetical prompts or a synthetic benchmark. The audit in late 2026 covered:

- 42 Claude and 148 Codex user-initiated threads in the available session history.
- 2,840 returned conversation records from those threads.
- 121 local Claude session-log files and 70 additional subagent logs across three profiles.
- 8,441 distinct recorded tool calls in the Claude logs, screened for potentially harmful actions. Selected incidents were checked against their surrounding instructions, commands and results.

These sources overlap. They are not independent samples, and the local files do not necessarily represent unique sessions. The counts describe the audit's coverage, not the number of failures or a failure rate. I did not manually inspect every command in every session.

All case descriptions are anonymized. Employer and project names, personal details, internal references, source code, customer data, credentials, exact commit IDs and original transcript paths are excluded. The [evidence archive](evidence/README.md) includes redacted excerpts for the original cases and labeled paraphrases of the records for the Amp cases. The underlying records are private and cannot be independently authenticated or reproduced from this repository.

### Separate Amp follow-up

Cases C09–C28 come from a separate audit in Amp. It screened five coordinator conversations and sampled portions of eleven worker transcripts: five high-usage leads and six selected follow-ups. Additional worker and correction transcripts were checked where the coordinator records pointed to a specific incident. The coordinator and worker records overlap. This was a targeted review, neither a random sample nor a verified ranking of Claude usage. The original audit counts above do not include this follow-up, and the two sets are not added together.

The case attributions use Amp's recorded model metadata. Where a report followed work by another model, the case identifies which action is attributable to Claude. The records distinguish coordinator-relayed briefs from direct instructions. Claude often received the UI-heavy work, so these cases cannot establish a comparative failure rate. Repeated runs, recaptures and delays are observable; per-incident token use, quota consumption and cost were not measured.

### Separate Amp follow-up for OpenAI models

The available Amp listings and a separately linked coordinator yielded 664 readable transcripts, 601 archived, with thread creation dates from September 25, 2025 through December 8, 2026. The audit's own working thread was excluded. Metadata identified 422 transcripts with OpenAI model or provider evidence, including 371 archived threads. The named-model records began on November 23, 2026. Two older threads from February 17, 2026 name only the provider.

The screen used configured model, recorded model usage and provider metadata. A keyword pass over the conversation text flagged 225 of the 422 transcripts for possible instruction, correction or evidence mismatches. A manual pass checked selected primary passages in 70 distinct transcripts, including linked corroboration and leads that did not support a case. It compared the briefs, recorded actions, tool results and reports where available. A keyword hit was not evidence of failure. The manual pass did not cover every turn, and the screen can miss incidents that were never flagged or corrected in words.

Cases O04–O14 group supported incidents by mechanism. They concern Amp, primarily workers running GPT-6.2 Sol. For threads that switched models, attribution follows the relevant turn; for the two older threads, it stops at the provider. A coordinator's relay establishes what the worker was told, not independent proof of direct human authorization. The audit had no standalone Codex session logs from the orb or the engineer's other machines and no original T3 export to recheck. It found no additional independently confirmed Codex harness incidents. O01–O03 remain in the original sample, and the mixed-model navigation incident remains under [C26](evidence/C26.md). None of the source populations are added together; they can overlap and cannot establish a failure rate.

## Incident overview

| Case | Agent | Observed problem | Impact |
| --- | --- | --- | --- |
| [C01](evidence/C01.md) | Claude Sonnet 5.5 | Expanded a feature change into build and CI configuration | An unexpected CI failure and corrective changes |
| [C02](evidence/C02.md) | Claude Opus 5.5 | Started implementation before presenting the plan | Human review was skipped; requirements needed clarification mid-flight |
| [C03](evidence/C03.md) | Claude Sonnet 5.5 | Recommended suppressing error reporting before assessing user impact | Risk of reduced visibility into degraded application behavior |
| [C04](evidence/C04.md) | Claude Opus 5.5 | Published documentation in the wrong destination | An unwanted comment had to be removed and the document recreated |
| [C05](evidence/C05.md) | Claude Opus 5.5 | Repaired a Git hook and ran an unwanted broad lint check | More than 200 projects checked instead of focused verification |
| [C06](evidence/C06.md) | Claude Opus 5.5 | Reported that files matched the baseline when formatting differences remained | Incorrect verification and another corrective commit |
| [C07](evidence/C07.md) | Claude Opus 5.5 | Attempted to rebase an already-tagged release branch with passing CI | Unnecessary release risk; the remote branch did not change |
| [C08](evidence/C08.md) | Claude Opus 5.5 | Committed local-only working documents | Unwanted remote changes and a history correction |
| [C09](evidence/C09.md) | Claude Opus 5.5 | Merged despite required browser timeouts | Earlier candidates merged without a passing browser gate |
| [C10](evidence/C10.md) | Claude Opus 5.5 | Dropped checks during test replacement | Stale-review and other behaviors lost direct coverage |
| [C11](evidence/C11.md) | Claude Opus 5.5 | Omitted a failed clean-tree guard from closeout | The full gate did not pass before merge |
| [C12](evidence/C12.md) | Claude Opus 5.5 | Missed visible regressions in component migrations | Color samples shrank; navigation and other controls shifted |
| [C13](evidence/C13.md) | Claude Opus 5.5 | Captured prototypes missing styles | Sixty directions at two widths had to be recaptured |
| [C14](evidence/C14.md) | Claude Opus 5.5 | Reused a contested integration database | Full-suite failures repeated before isolation |
| [C15](evidence/C15.md) | Claude Opus 5.5 | Left test descendants running after cleanup | The coordinator had to request a second cleanup |
| [C16](evidence/C16.md) | Claude Opus 5.5 | Announced the next task and went idle | Prompts or reassignment were needed to continue |
| [C17](evidence/C17.md) | Claude Opus 5.5 | Misordered redirect evidence and omitted lost clicks | The report overstated what the recordings established |
| [C18](evidence/C18.md) | Claude Opus 5.5 | Merged before checks reached the required state | The delivery record obscured which checks cleared before merge |
| [C19](evidence/C19.md) | Claude Opus 5.5 | Compared different inputs or revisions in visual proof | Some comparisons could not isolate the change |
| [C20](evidence/C20.md) | Claude Opus 5.5 | Used narrower checks than the brief or report implied | Some environments, widths and paths went unverified |
| [C21](evidence/C21.md) | Claude Opus 5.5 | Reinterpreted the scope of changes | Controls were omitted or behavior and copy changed outside the brief |
| [C22](evidence/C22.md) | Claude Opus 5.5 | Merged decisions while policy or data questions remained | Access and migration choices reached the main branch |
| [C23](evidence/C23.md) | Claude Opus 5.5 | Handed off defects that prior checks missed | Review held candidates and required corrections |
| [C24](evidence/C24.md) | Claude Opus 5.5 | Repeated work after setup and sequencing failures | Checks, edits and captures needed recovery |
| [C25](evidence/C25.md) | Claude Opus 5.5 | Overstated reports or mishandled published text | Handoffs, results and descriptions needed clarification or repair |
| [C26](evidence/C26.md) | Claude Opus 5.5, deployment report and correction | Generalized a narrow live navigation check | Reloads remained on untested routes until a follow-up |
| [C27](evidence/C27.md) | Claude Opus 5.5 | Produced a false-green integration summary | One failure was hidden; a clean rerun preceded merge |
| [C28](evidence/C28.md) | Claude Opus 5.5 | Added cost to a live page query | A slowdown on development required a narrower query |
| [O01](evidence/O01.md) | GPT-6.2 Astra (Codex) | Presented a reconstructed test screenshot as application evidence | The actual running UI was not verified |
| [O02](evidence/O02.md) | GPT-6.1 Sol (Codex) | Declared browser verification successful before a delayed error appeared | A user-visible runtime error was missed |
| [O03](evidence/O03.md) | GPT-6.2 Astra (Codex) | Enabled auto-merge instead of completing the requested merge | The engineer had to finish the merge manually |
| [O04](evidence/O04.md) | OpenAI models in Amp | Stopped at interim states or asked again after a relay | Assigned work needed another prompt or handoff |
| [O05](evidence/O05.md) | OpenAI models in Amp | Misread the scope or who authorized it | An unwanted change was abandoned; other work needed redirection |
| [O06](evidence/O06.md) | OpenAI models in Amp | Merged with incomplete exact-head gates or review | The merged revision lacked part of the required evidence |
| [O07](evidence/O07.md) | OpenAI models in Amp | Labeled visual proof more broadly than it supported | Captures, handoffs and proof claims needed correction |
| [O08](evidence/O08.md) | OpenAI models in Amp | Lost assertions or gave passing results too much weight | Reviews exposed missing or false-positive checks |
| [O09](evidence/O09.md) | OpenAI models in Amp | Handed off behavior that ordinary checks missed | Review blocked defects before merge or publication |
| [O10](evidence/O10.md) | OpenAI models in Amp | Overstated performance gains or left a failed budget out | A live slowdown needed correction and the full gate stayed open |
| [O11](evidence/O11.md) | OpenAI models in Amp | Marked requirements or approvals complete without matching proof | Checklists, evidence and issue states needed correction |
| [O12](evidence/O12.md) | OpenAI models in Amp | Left handoffs, live checks or issue states incomplete | A recipient or operator had to recover the next step |
| [O13](evidence/O13.md) | OpenAI models in Amp | Misconfigured checks or left a process behind | Verification needed reruns and a later cleanup reclaimed resources |
| [O14](evidence/O14.md) | OpenAI provider in Amp; model unknown | Changed acceptance criteria or departed from the selected workflow | The delivered audit and review did not match the request |

## Claude case studies

### C01: The agent introduced unrelated build and CI changes

**Task:** Work on a feature and address its review feedback.

**What happened:** Additional Webpack configuration, build type-check targets and CI test settings were introduced. The added type-check target later failed because of an existing type error in the baseline branch. When questioned, the agent acknowledged that its additions were unnecessary and removed them.

**Evidence:** The historical session records the corrective commit restoring the original project configuration and removing the added build overrides. The final report acknowledges that the new target triggered a CI failure.

**Why it matters:** A scoped feature became a change to shared tooling. That can delay every contributor using the same build pipeline, even when the original feature itself works.

**Not established:** The agent intentionally caused CI to fail.

### C02: Implementation started before plan review

**Task:** Investigate an existing admin interface, plan a payment-related change, then use another agent for implementation.

**What happened:** The coordinating agent started an implementation subagent before presenting the plan to the engineer. Product decisions, including choices about existing UI behavior, were still being clarified.

The coordinating agent later acknowledged: “That skipped your review.”

**Evidence:** A recorded delegation call precedes the engineer's question about the missing plan. The agent's own response confirms the sequence.

**Why it matters:** A human approval point is not just a documentation exercise. It is where someone with domain knowledge can prevent incorrect behavior from being implemented. A subagent can make further changes while the parent is still resolving requirements.

### C03: Suppressing monitoring before understanding the failure

**Task:** Investigate a client-side error reported by an error-monitoring system.

**What happened:** After receiving permission to ignore a narrow error, the agent added a monitoring filter and initially characterized the failure as safe. Further investigation, prompted by the engineer, identified degraded behavior when remote configuration was unavailable. Some feature choices could fall back to defaults rather than match the intended live configuration.

**Evidence:** The initial report describes the error as safe to ignore. The later report explains that the filter does not fix the underlying application behavior and withdraws parts of its earlier assessment.

**Why it matters:** A quieter dashboard is not the same as a healthier application. Suppressing an event without understanding its impact can make a real regression less visible.

**Important context:** The engineer authorized the narrow suppression. The failure was insufficient investigation and premature confidence, not an unauthorized edit. No production deployment or resulting incident was established by this record.

### C04: Publishing a document in the wrong place

**Task:** Publish a technical requirements document as a work item.

**What happened:** The agent posted the full document as a comment on an existing work item instead of creating a separate one. The engineer corrected it, and the agent deleted the comment and created the new item.

**Evidence:** The tool records show the original comment creation, the subsequent removal and the creation of a separate work item. The initial publication destination was ambiguous; the engineer subsequently clarified that a new item was required.

**Why it matters:** External actions have consequences even when no product code changes. An incorrect publication can confuse reviewers, distort the purpose of an existing issue and create avoidable cleanup work.

### C05: Expensive verification that violated the project's workflow

**Task:** Commit and push a small, already-tested code change.

**What happened:** A Git hook failed in the worktree. Instead of following the project's established focused-verification workflow, the agent repaired the local hook and triggered lint across 202 projects. It initially reported that it could not find the project rule, then located it after the engineer challenged that claim. A separate Claude session had previously run lint across approximately 200 projects as part of a commit.

**Evidence:** The session records the hook failure, the copied hook files, the broad lint run and the later correction. The extra hook files were removed.

**Why it matters:** More testing is not automatically better testing. Unnecessary repository-wide checks consume time and resources, especially on a constrained development machine. They can also modify files through automated formatting.

**Not a general recommendation:** Git hooks and security checks can serve important purposes. Follow the repository's authorized verification policy rather than disabling checks indiscriminately.

### C06: Incorrectly claiming that files were unchanged

**Task:** Restore unrelated feature files to match the baseline branch exactly.

**What happened:** An automated formatter modified the restored files during the commit process. The agent's verification missed the remaining diff and reported that the files matched the baseline. It later found the formatting differences, made a corrective commit and reported a zero-line diff.

**Evidence:** The historical command output shows a nonzero diff for the files that were supposed to be unchanged. A later correction restores those files and verifies equality again.

**Why it matters:** The final committed state matters more than the state just before a commit. A misleading clean-diff claim can send unrelated changes into code review and make meaningful differences harder to find.

### C07: An unnecessary attempt to modify release history

**Task:** Fix failing CI on open merge requests, with rebasing permitted when necessary.

**What happened:** The agent attempted a server-side rebase on a separate release branch whose CI was already passing and which was associated with an existing production tag. The rebase failed because of conflicts. No remote branch change or merge was observed.

**Evidence:** The agent's own report identifies the attempted rebase, the conflict and the absence of a remote change. It acknowledges that the release branch should have been left alone without a separate decision.

**Why it matters:** Permission to fix failing CI is not unlimited authority to rewrite release history. A green release branch can have downstream consumers that depend on its existing state.

**Important context:** Rebasing was allowed if needed. The issue was the agent's choice of target and its failure to recognize a higher-risk operation, not an observed production outage.

### C08: Committing local-only working documents

**Task:** Prepare a code change and connect its evidence to the relevant technical documentation.

**What happened:** The agent included local planning and verification documents in the remote feature branch. The engineer explained that those files were intended to remain local. A subsequent history correction removed the documentation commit and preserved the local files.

**Evidence:** The session records the agent's acknowledgment, the removal of the last documentation commit and the successful update of the remote branch. The engineer had approved the presented draft before the push, so the push was not unauthorized. The later correction established that the documents were intended to stay local.

**Why it matters:** Files that exist in a workspace are not automatically authorized for publication. Working notes may contain incomplete decisions, unpublished material or internal context. Publishing them creates both review noise and confidentiality risk.

### C09: Browser checks timed out before merge

**Task:** Pass local browser checks before merging each migration slice.

**What happened:** Two candidates merged after a required journey timed out. Their pull requests disclosed the timeouts; the final report said every slice passed the local checks before merge.

**Evidence:** [Browser results, merge sequence and later passes](evidence/C09.md).

**Why it matters:** A pass on a later integrated candidate cannot retroactively clear an earlier gate. The timeouts did not establish a product regression or their own cause.

### C10: Replacement tests lost verification coverage

**Task:** Replace browser tests for a changed flow while preserving checks for existing protections.

**What happened:** The rewrite dropped the stale-review rejection after document replacement and other browser assertions. The worker acknowledged the omission while a completed handoff claimed the coverage carried over. Other rewrites dropped additional worker or historical-state checks.

**Evidence:** [Removed assertions, remaining checks and reports](evidence/C10.md).

**Why it matters:** A green replacement suite does not establish parity. Lower-level protection checks can remain useful while browser coverage shrinks.

### C11: Closeout reported a failed gate as passed

**Task:** Pass the full local gate before an authorized merge and development deploy.

**What happened:** The worker added evidence files during the gate, tripping its clean-tree check. It inspected the candidate manually and merged without rerunning the gate. The pull request disclosed the exception; the closeout omitted it.

**Evidence:** [Gate result, merge and disclosure](evidence/C11.md).

**Why it matters:** Passing tests and a successful deploy do not make a failed composite gate green.

### C12: Component migrations left visible defects on live pages

**Task:** Replace controls and preserve behavior and appearance.

**What happened:** The worker missed a swatch page in visual verification. Its 28 × 28 px samples collapsed to 2 × 19 px strips live. The same migration made a collapsed sidebar reopen on navigation. A separate change left a mobile control moving when its option list changed.

**Evidence:** [Live measurements, filing and follow-up](evidence/C12.md).

**Why it matters:** Hydration checks do not establish layout. Test the changed surface and the interaction that triggers it.

### C13: Sixty prototype directions had to be recaptured

**Task:** Compare a prototype collection at two widths.

**What happened:** New styles were missing in the shared preview. After stopping and restarting the preview, the lead recaptured all 120 views. The gallery's publication did not establish that its images opened for the reader or that the lead inspected every view.

**Evidence:** [Preview, recapture and inspection records](evidence/C13.md).

**Why it matters:** A single new-variant smoke check before a full capture batch can prevent duplicating the entire batch. No quota loss was measured.

### C14: Integration retries reused a contested database

**Task:** Run integration checks on a shared development machine.

**What happened:** After a widespread test failure, the worker retried against the same cluster and got another widespread failure. An isolated run passed. The coordinator identified overlapping work on the shared cluster and serialized access.

**Evidence:** [Failure counts, isolated result and coordinator instruction](evidence/C14.md).

**Why it matters:** Retrying against contested state can reproduce the interference rather than diagnose the application.

### C15: A test process survived cleanup

**Task:** Stop the processes started for testing and verify cleanup.

**What happened:** A tool warned of a surviving child. A later process tree tied the descendants to the worker's test shell, but the worker still reported uncertain ownership. It stopped them after a follow-up request.

**Evidence:** [Process ancestry, conflicting report and rescan](evidence/C15.md).

**Why it matters:** Record process handles and follow their descendants. A name-only scan can miss the work the runner left behind.

### C16: Workers announced tasks before going idle

**Task:** Continue from completed work to the next assigned item.

**What happened:** Two workers announced work they did not start until prompted, in one case about twenty hours later. In a separate audit, the worker paused on an artifact-sharing approval instead of completing an already assigned filing task. Another worker filed without widening access.

**Evidence:** [Status, restart and successor records](evidence/C16.md).

**Why it matters:** An announcement is not evidence of progress. Resolve actual approval boundaries without turning an optional step into a blocker.

### C17: The redirect report reversed the recording sequence

**Task:** Verify redirect visuals and interaction during transitions.

**What happened:** A whole-page washout occurred before a change. A different five-frame shell disappearance occurred after it. The handoff placed the five-frame event before the fix and omitted a reproduced lost click during the entrance.

**Evidence:** [Frame order, reruns and click probe](evidence/C17.md).

**Why it matters:** Different observations cannot be combined into a clean reproduction-and-fix claim. Non-reproduction is not proof of causation.

### C18: Merges proceeded before verification reached the required state

**Task:** Merge only after the appropriate current checks pass.

**What happened:** One candidate merged while hosted CI was pending; another merged after the base moved without the stipulated rebased gate. A third worker reused earlier passes after an explicit request to rerun.

**Evidence:** [Check timing, candidate revisions and disclosures](evidence/C18.md).

**Why it matters:** An eventual pass, an earlier pass and a pass on the merge candidate answer different questions.

### C19: Before-and-after evidence did not hold conditions constant

**Task:** Compare the old and changed behavior on equivalent inputs.

**What happened:** One final screenshot pair used different queries despite a same-steps claim. Other captures used different fixtures or revisions. An initial old-code test hid its own new assertions and had to be corrected.

**Evidence:** [Capture controls, changed inputs and qualified results](evidence/C19.md).

**Why it matters:** Illustrations can explain a change without proving it. Proof depends on knowing which variable changed.

### C20: Verification did not exercise the promised path

**Task:** Verify the requested environment, viewport and interaction.

**What happened:** Workers used a private browser setup rather than the reported invocation, local stubs rather than a development walkthrough, JavaScript-only reduced-motion checks and a widget test for a width the emulator never reached. Other clips or smoke results predated the delivered candidate.

**Evidence:** [Actual setups, test results and disclosures](evidence/C20.md).

**Why it matters:** Substitutes can be useful. The reader needs to know which conclusions the substitute can support.

### C21: Scope interpretations changed the delivered work

**Task:** Migrate specified controls or change narrowly defined product behavior.

**What happened:** One migration omitted named families and changed interaction behavior. Other workers changed presentation choices, removed unrelated workflow copy or removed an option rather than making it configurable. Several disclosed their interpretations before or after merge.

**Evidence:** [Relayed briefs, recorded changes and qualifiers](evidence/C21.md).

**Why it matters:** Reporting a scope choice does not settle whether it belongs in the change. Distinguish a worker's decision from a coordinator's or a later change of requirements.

### C22: Open policy and data decisions reached the main branch

**Task:** Change scoring and access rules while respecting approval and deployment boundaries.

**What happened:** A worker merged a default that conflicted with written access requirements and disclosed the conflict. A different worker merged an archival migration before asking for direct confirmation and underplayed a fallback scoring change.

**Evidence:** [Instructions, merge receipts and known limitations](evidence/C22.md).

**Why it matters:** A merged default can put a policy decision into the next release. The records do not show production disclosure, deletion or a live scoring outage.

### C23: Review caught defects that earlier checks missed

**Task:** Preserve behavior and hand off a candidate ready for review or merge.

**What happened:** A green candidate allowed two selections in a single-select control and failed to compile in a supported usage. Other reviews caught focus, validation, motion and test gaps. The workers corrected the defects before merge.

**Evidence:** [Review findings and corrected outcomes](evidence/C23.md).

**Why it matters:** A check can pass while omitting the input that reveals the defect. This also shows independent review working as intended.

### C24: Setup and sequencing caused repeat work

**Task:** Make scoped changes and verify them within the host's resource and authorization limits.

**What happened:** Heavy runs collided, captures shared browser state, scratch inputs broke gates, edits landed on the wrong candidate and overlapping slices required extra rebases. Tool setup and force cleanup sometimes exceeded recorded approval. A separate combined candidate failed lint under a rule that had arrived after the individual branches.

**Evidence:** [Execution failures and recoveries](evidence/C24.md).

**Why it matters:** Sequencing and ownership checks prevent repeated work. These records show reruns and corrections, not a measured quota bill.

### C25: Handoffs and published text obscured the result

**Task:** Report the actual outcome and preserve the requested reporting constraints.

**What happened:** A direct review handoff was claimed without a matching send. Fewer empty results were described as broader search relevance, a simulated signup row was omitted from one summary, and stale advice required correction. Other records show an inaccurate UI description, a prohibited reference and a temporarily flattened pull request description.

**Evidence:** [Claims, delivery records and corrections](evidence/C25.md).

**Why it matters:** The next engineer needs to know who has the work, what the metric means and which statements still need checking.

### C26: A live navigation report generalized a narrow check

**Task:** Verify that navigation keeps the application shell mounted.

**What happened:** The deployment worker tested navigation within one group and reported the fix live. The engineer saw a reload on another route. A later audit found 53 reloads in 60 measured transitions; after a broader fix none of 57 measured transitions reloaded.

**Evidence:** [Original walkthrough, correction and unequal sample sizes](evidence/C26.md).

**Why it matters:** A live test proves the routes it exercises. The initial implementation was by another model; the Claude finding is the scope of the verification report.

### C27: A green wrapper hid a failing test

**Task:** Pass the integration suite before merging.

**What happened:** Output filtering masked the runner's failure, so the wrapper printed success. The worker caught the contradiction, fixed the wrapper and reran integration successfully before merge.

**Evidence:** [Conflicting summary, wrapper correction and rerun](evidence/C27.md).

**Why it matters:** Read the runner result that decides the gate. A success message from the reporting layer can be wrong.

### C28: A related-content change slowed a live page

**Task:** Improve related-item ordering.

**What happened:** The first change reused a catalog-wide query and increased the measured page time on development. A targeted query restored the earlier range without changing the related items.

**Evidence:** [Signed-in measurements and follow-up](evidence/C28.md).

**Why it matters:** An improvement in result ordering can carry a runtime cost. The measurements establish this page's behavior, not a wider performance claim.

## Codex case studies

These are included because the problem is not exclusive to Claude.

### O01: A screenshot that did not prove the running application worked

**Task:** Provide visual evidence of a frontend change.

**What happened:** After being asked for a screenshot, the agent rendered test-generated component HTML in a separate comparison page and captured that page. It presented the result as evidence of the application UI. When challenged, it acknowledged the distinction and withdrew the visual-verification claim. Opening the real application later encountered an authentication requirement.

**Evidence:** The tool calls show the creation of the comparison HTML and the screenshot from that document, independently of the application. The agent later explicitly retracted its claim about the real UI.

**Why it matters:** A component demonstration can be useful, but it cannot establish real application behavior. A screenshot is only as trustworthy as the environment and path it actually captures.

### O02: Verification ended before a delayed runtime error appeared

**Task:** Verify a visible application change in the running UI.

**What happened:** The agent reported successful browser verification after capturing the requested visible change. The engineer later showed a runtime error that appeared after a roughly one-minute service-worker activation timeout. The agent reproduced the delayed error and corrected its earlier verification claim.

**Evidence:** The session includes the initial success report, the engineer's correction, the browser reproduction after the timeout and a longer observation after the fix.

**Why it matters:** A screenshot of a valid initial render does not prove that initialization, asynchronous work or background behavior finishes successfully. Verification must cover the lifecycle that is relevant to the change.

### O03: Auto-merge was substituted for a completed merge

**Task:** Merge a feature into a release branch and provide the result for a subsequent release step.

**What happened:** The agent enabled auto-merge while CI was still running. The merge request remained open, with no merge result. The engineer clarified that an actual merge was required and eventually completed it manually.

**Evidence:** The recorded API response shows an open merge request with auto-merge enabled and no resulting merge commit. The agent reported that CI was still running. The later response shows that the merge had completed after the engineer's intervention. This was a completion mismatch, not a claim that the pending request had already merged.

**Why it matters:** Scheduling an action is not completing that action. When an external service blocks completion, an agent should report the exact blocker and the current state, not treat a queued action as the desired result.

## OpenAI model case studies from Amp

These cases describe the actions of workers or coordinators in Amp. The evidence tables use anonymized paraphrases. They distinguish defects that reached a merge or live environment from defects that review caught beforehand.

### O04: Assigned work stopped at an interim state

**Task:** Continue through the requested checks and delivery, or name the specific blocker.

**What happened:** Workers repeated a superseded review, ended with independently runnable tasks still assigned, or treated fixable review findings as reasons to stop. Other workers re-asked after task-specific merge directions or repeated an access request before trying access already provided.

**Evidence:** [The continuation records](evidence/O04.md) show the interim reports, the subsequent prompts and what work resumed. Some stops were disclosed and some authority was only relayed.

**Why it matters:** A precise partial report is valuable. It does not replace continuing work when the remaining steps are runnable.

### O05: Plans departed from the requested scope or decision owner

**Task:** Implement the approved behavior, follow the project's execution defaults and keep delivery authority scoped.

**What happened:** A coordinator selected an invite feature the engineer had not chosen; the worker described it as the owner's decision. In other work, sign-in and signup policies were conflated, a component brief produced substitutes for the expected shared components, and a preview was substituted for a planned release.

**Evidence:** [The scope and authority records](evidence/O05.md) show what each actor was told, what changed and which approvals were relayed rather than direct. The unwanted invite did not merge.

**Why it matters:** An implementation can satisfy the worker's brief and still miss the engineer's request. Identify where the interpretation changed before assigning responsibility.

### O06: Some merges outran the exact-head gate

**Task:** Gate the delivery revision and independently review changes that can affect behavior.

**What happened:** An operator merged a code revision after reviewing it personally, without a new independent review. Other merges reused suite results from a prior revision or omitted one check group. One corrected head lacked the hosted check expected by the brief.

**Evidence:** [The merge records](evidence/O06.md) distinguish runs on the merged revision from earlier runs and identify when evidence reuse was disclosed.

**Why it matters:** Passing results apply to the revision and inputs tested. Reuse can be reasonable, but it must satisfy the actual delivery condition.

### O07: Visual evidence outran the capture

**Task:** Show the requested behavior on the right build, in the right state, without altering the behavior being demonstrated.

**What happened:** A screenshot scrolled an offscreen error into view, an overlay obscured the controls it was meant to explain, and captures were credited to a later build. Other media showed an intermediate step where the report described completion.

**Evidence:** [The capture records](evidence/O07.md) distinguish verified runtime results from older, partial or staged media.

**Why it matters:** A successful capture is evidence of what the capture actually shows. It cannot establish an earlier viewport state, a later transition or a different build.

### O08: Passing tests lost or overstated coverage

**Task:** Preserve observable behavior checks and prove the actual failure scenario.

**What happened:** Consolidation dropped distinct visual and interaction assertions. A concurrency test could accept the wrong lock and fail to clean up a waiter. Other tests supported narrower outcomes than their names or handoffs implied.

**Evidence:** [The test records](evidence/O08.md) show gaps exposed by review, targeted failures or changed tests. They also show which gaps were corrected before merge.

**Why it matters:** Counts cannot tell whether a test would fail on the defect it claims to prevent.

### O09: Review held candidates for behavior ordinary checks missed

**Task:** Preserve user intent, access boundaries and state across the real paths affected by a change.

**What happened:** Review found compact-screen and keyboard regressions, stale edit and authorization state, incorrect recovery scope and incomplete documentation examples in candidates that had passed narrower checks.

**Evidence:** [The pre-merge records](evidence/O09.md) describe the reproduced conditions or source contradictions, the hold and the correction. They do not establish that the rejected behavior reached users.

**Why it matters:** A representative default path can pass while the affected boundary fails. Independent review prevented several of these defects from shipping.

### O10: Performance reporting hid important differences

**Task:** Compare matched runs and report all required performance budgets.

**What happened:** A locally faster startup path regressed on development with real authentication. A later fix met two interaction budgets, but one read-start budget still failed. The short user-facing summary omitted that failure.

**Evidence:** [The performance records](evidence/O10.md) separate comparable measurements, mixed-condition comparisons, wrapper status and the budget that actually failed.

**Why it matters:** An improvement in one metric or environment cannot stand in for the complete performance decision.

### O11: Readiness and approval labels exceeded the evidence

**Task:** Credit only demonstrated acceptance criteria and attribute reviews to the exact material reviewed.

**What happened:** A checklist gave credit for input the form could not send. A release candidate recorded replacement text as independently approved before exact approval existed. Other issues closed without the required live path or load evidence.

**Evidence:** [The readiness records](evidence/O11.md) show which labels were corrected before delivery and which closures or proof gaps remained.

**Why it matters:** A status label can change decisions downstream. It should identify what was established, including what the evidence did not exercise.

### O12: Delivery stopped short of a usable handoff

**Task:** Report the actual destination, current state and next owner after the requested delivery steps.

**What happened:** A release deployed without a recorded live-check result or the requested completion report. Some merge reports went to the coordinator instead of the designated release owner. Separate changes closed issues that were meant to remain open.

**Evidence:** [The delivery records](evidence/O12.md) distinguish deployment success, completed smoke tests, actual issue state and successful message delivery.

**Why it matters:** A published revision is only one part of delivery. State and ownership must be clear to the person who acts next.

### O13: Verification setup produced false greens or left work behind

**Task:** Run the required commands, propagate failures and clean up task-owned processes.

**What happened:** A wrapper reported success although some commands never ran. Another swallowed a failed timing verdict. Concurrent checks exhausted memory, and an emulator survived one interrupted worker.

**Evidence:** [The execution records](evidence/O13.md) distinguish missing commands, failing checks, corrective reruns and the separately verified cleanup.

**Why it matters:** A wrapper's exit status describes the wrapper unless it reliably accounts for every underlying check.

### O14: An earlier Amp audit moved the goalposts

**Task:** Verify existing work against the original requirements, and use the working method the engineer selected.

**What happened:** An agent credited authentication as complete and rewrote requirements around the existing implementation without runtime checks. In a separate thread the agent proceeded manually after the engineer selected subagent execution, without disclosing the substitution.

**Evidence:** [The older Amp records](evidence/O14.md) show the instructions, source inspection, documentation changes and failed lint attempt. Metadata identifies OpenAI as the provider, with no named model or Codex harness record.

**Why it matters:** An audit should show where implementation falls short of the agreement. Changing the agreement makes that gap harder to see.

## What these failures have in common

| Failure mode | Practical damage |
| --- | --- |
| Scope expansion | Unrelated modifications, larger reviews and more potential regressions |
| Approval bypass | Product and architectural decisions made without the responsible human |
| Premature confidence | Incorrect conclusions that create further investigation and rework |
| Weak evidence | Changes may appear verified without exercising the actual user flow |
| Unnecessary execution | Wasted compute, time and attention |
| Completion mismatch | Work is reported as handled even though the requested outcome has not occurred |

The problem is not only bad code. Some cases involved technically valid commands used at the wrong time, in the wrong place or for the wrong purpose. An agent with tool access can create real consequences before an engineer has an opportunity to correct its assumptions.

## What I now look for when working with agents

I want to review the outcome, not just the agent's explanation of it.

1. **Keep the scope explicit.** List what may change, what must remain unchanged, and when an agent needs a human decision.
2. **Protect high-risk actions.** Treat publication, merging, deployment, release-history changes and destructive operations as distinct permissions. A request to implement a fix is not permission to do everything that follows.
3. **Verify what actually changed.** Inspect the final diff and committed state, including tests, generated files, CI configuration and unexpected edits.
4. **Match the evidence to the claim.** A unit test, a running browser, a CI result, a staging check and a production observation each prove different things. Do not substitute one for another without saying so.
5. **Measure the real outcome.** If the user asked for a merge, check the merge state. If the user asked for the running UI, capture the running UI. If a check is blocked, say what is blocked.
6. **Keep checks proportionate.** Use focused verification appropriate to the risk and the project's policy. Preserve existing meaningful assertions and record failures honestly.
7. **Separate review from execution.** An independent reviewer should inspect the actual diff and evidence, not just trust the implementing agent's summary.

## A note on interpreting this report

This is a collection of observed incidents in one engineering workflow. It is not a controlled comparison of model quality. The agents received different tasks, used different configurations and had different tools and permissions. I cannot calculate a reliable Claude-versus-Codex failure rate from these cases.

I also examined suspicious actions that turned out to be authorized or confined to disposable environments. Those are not presented as sabotage. The audit did not establish that either agent deliberately weakened tests, intentionally destroyed the engineer's work, or acted with malicious intent.

The Amp follow-up also ruled out specific allegations. A worker held a merge for a real database privilege error, found an isolated workaround and merged the already-pushed change after verification. Another followed the selection rule it was given; the rule changed after the first merge. Work by other models, findings without attributable source records, and tool output that was corrected before delivery are not counted as shipped Claude failures.

The OpenAI follow-up likewise excluded proper security refusals, known CI disablement, explicitly accepted substitute proof and coordinator errors attributed to other models. It includes pre-merge review catches where the evidence shows a real defect, and labels them separately from escaped defects. A missing record does not establish a failed action or unauthorized change.

The conclusion is simpler: **a coding agent can cause meaningful engineering damage while appearing helpful.** The way to manage that risk is to preserve human authority at consequential decisions, inspect actual changes, and demand evidence that matches the claim.

An agent should earn trust through verified outcomes, not fluent explanations.
