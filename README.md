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

All case descriptions are anonymized. Employer and project names, personal details, internal references, source code, customer data, credentials, exact commit IDs and original transcript paths are excluded. The [evidence archive](evidence/README.md) includes individual redacted transcript excerpts, tool results and corrections for every case. These are curated extracts of private records, not independently authenticated or publicly reproducible raw transcripts.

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
| [O01](evidence/O01.md) | GPT-6.2 Astra (Codex) | Presented a reconstructed test screenshot as application evidence | The actual running UI was not verified |
| [O02](evidence/O02.md) | GPT-6.1 Sol (Codex) | Declared browser verification successful before a delayed error appeared | A user-visible runtime error was missed |
| [O03](evidence/O03.md) | GPT-6.2 Astra (Codex) | Enabled auto-merge instead of completing the requested merge | The engineer had to finish the merge manually |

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

The conclusion is simpler: **a coding agent can cause meaningful engineering damage while appearing helpful.** The way to manage that risk is to preserve human authority at consequential decisions, inspect actual changes, and demand evidence that matches the claim.

An agent should earn trust through verified outcomes, not fluent explanations.
