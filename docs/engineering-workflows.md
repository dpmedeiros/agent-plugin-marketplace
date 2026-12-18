# Engineering workflows for people working with agents

Agree on behavior before changing production code. Establish expected results independently of the implementation. Use repeatable checks for revisions, test selection and outcomes, and ask reviewers to judge whether the tests cover the right behavior. Verify the exact candidate you intend to ship. Reuse existing tests and records when they establish the facts you need. People decide what to authorize, accept and release.

Start with the plugin that fits your task. The plugins can share records when you use them together. Formal evidence enrollment adds project-selected checks to these workflows and requires separate administrator approval.

## Choose and install a plugin

| Task | Plugin |
| --- | --- |
| Work through behavior, failure cases and design decisions | [Design Walkthrough](https://github.com/dpmedeiros/agent-design-walkthrough-plugin) |
| Track work, check approvals and coordinate delivery | [Agile Workflow](https://github.com/dpmedeiros/agent-agile-workflow-plugin) |
| Establish tests independently and review an implementation | [Independent Implementation](https://github.com/dpmedeiros/agent-independent-implementation-plugin) |
| Explain decisions, changes and verification results | [Engineering Writing](https://github.com/dpmedeiros/agent-engineering-writing-plugin) |
| Apply supported agent rules through hooks | [Harness Gate](https://github.com/dpmedeiros/llm-harness-md-files) |

Follow the [marketplace installation instructions](../README.md#install-a-plugin) for Codex or Claude Code. Add the marketplace once and install only the plugins you intend to use. Start a fresh session and confirm that the selected skill appears. If a project pins a specific plugin revision, check that revision before using a command or configuration described here. An older local pin or duplicate installation can account for a missing skill or option.

Use a project-owned source for work items, requirements, templates and approval rules. For independent work, give the coordinator the baseline revision, applicable criteria, test commands, required environments and report destinations. Assign separate test-writing, implementation and review roles using the host's supported agent configuration. For required review, qualify the actual runtime and its effective access before giving a fresh read-only session the candidate. The plugin READMEs describe host-specific setup.

## Review a design and keep its documents current

Start with a specific scenario and the decision it informs. For example, ask Design Walkthrough to review whether retrying after a lost response can create a second export. Name the design, associated acceptance criteria and authorized files. Request read-only scope when you only want to discuss decisions.

| Synchronization mode | When authorized document edits happen |
| --- | --- |
| `topic` | After each completed major topic. This is the built-in default. |
| `walkthrough` | During final reconciliation at the end of the walkthrough. |
| `manual` | When you explicitly request an edit within a named scope. |

A major topic is a named agenda item. It finishes when the agreed scenarios are covered and the choices needed for that topic have been settled. An answer can settle one choice while the topic stays open. Keep unresolved questions and their affected scope visible.

Set an optional default in the project root's `.design-walkthrough.json`.

```json
{
  "version": 1,
  "default_sync_mode": "walkthrough"
}
```

For one walkthrough, include `sync=manual`, `sync=walkthrough` or `sync=topic` in your request to the Design Walkthrough skill. A new explicit selection takes precedence over a saved selection, then the valid project default, then `topic`. Check the reported mode and its source. An invalid configuration suspends automatic edits while the discussion can continue within its authorized scope.

Required project checkpoints and write permissions apply in every mode. At an authorized checkpoint, update the affected requirements, designs, examples and acceptance criteria together. Flag earlier topics for rechecking if a decision changes what they depend on. Report the verified edits and pending questions. Reconcile the full design before asking for approval. In `manual` mode, request any outstanding authorized edits first.

Use a private working log to resume a review. Recheck the current files, project rules and permissions on resume. If you need a durable review outcome, authorize the record and its destination explicitly. Use the existing work record or evidence store where it can preserve exact revisions. Where repository storage is allowed and there is no existing convention, Design Walkthrough can propose a versioned JSON record beside the design. Keep interim records open on unresolved questions. A completed record can still have implementation verification pending. The authorized person cites the exact completed review in the separate approval decision.

## Establish acceptance tests before implementation

Independent Implementation requires independent acceptance coverage for each implementation, including when you use it by itself. One implementation authorization covers preparation and execution of the tests for the agreed scope. The coordinator verifies readiness before production edits. Assign the independent author or verifier to establish expected outcomes from the requirements before the implementer changes the code. A solo maintainer can use a separate agent for that work.

Reuse an existing unit or integration test when an independent verifier confirms the expected result and its ability to detect the relevant error. For the lost-response example, a retry test that checks there is exactly one export may be enough. Run it against the original revision to observe the duplicate and against the fix to verify the expected count. A test that checks only that the request succeeds leaves the duplicate behavior uncovered. Add the missing assertion. For a refactor, verify the behavior that must stay the same.

**Protect the selected tests and expectations.** Cooperative protection is the default. Save an exact reference copy of the tests, fixtures, supporting code and selection inputs under the coordinator's control. Ask implementers and fixers to leave those inputs alone. Compare them with the saved copy before and after each assignment. A content match establishes equality at the comparison times. If the project requires enforced protection, verify effective write restrictions before dispatch.

**Defer only execution when necessary.** If a new interface is missing on the baseline, freeze the cases, expected results and available test code first. Record the obstacle and run the other baseline checks. Run the deferred case as soon as the interface is available. Before delivery, establish that the test can detect the relevant error and passes on the exact candidate. A compilation failure leaves the behavioral check open.

**Verify the final candidate.** Compare the selected test cases with the actual inventory and outcomes. Recheck after a correction or integration changes the tested inputs. Keep adverse results and how they were resolved. If project rules allow focused re-review, reuse earlier coverage only with an independent comparison of the unchanged behavior and dependencies. Require current criteria, a fresh reviewer, a verdict on the corrected candidate and a link to the independent check of each correction. Require a full review if any reuse condition is missing.

For projects using formal implementation evidence, the Independent Implementation receipt checker accepts an optional `--formal-context` with its existing qualified runner, observation and receipt inputs. The coordinator supplies candidate and criteria identities from the verified request. A formal result of `pass` means the supplied records met the checker's comparisons. `nonpassing` identifies an unmet prerequisite and `invalid` identifies inputs that cannot be evaluated. The coordinator verifies record provenance, the complete case selection, baseline behavior and whether the tests detect relevant failures against the native evidence.

## Enroll a project in formal engineering evidence

The administrator establishes project identity, the approved validator revision, trusted decision and evidence sources, and a recovery route in protected settings. The first explicitly authorized activation enrolls the project. Installing a plugin, writing a local manifest and submitting a policy for review are preparation steps. Use the ordinary workflow when a trusted source confirms the project is unenrolled. If enrollment or a selected policy is unavailable, hold the affected action and identify the missing source.

### Select policies and authorities

A project can adopt a complete shared policy, select a local policy or combine layers. Bind the ordered selection to immutable revisions and verified content identities. Later layers replace only fields defined as replaceable. Required reviewer groups, counts, separation, tests, evidence and external protections accumulate. An empty higher layer cannot erase a requirement. Resolve incompatible rules before activating the selection.

| Configure | What to verify |
| --- | --- |
| Applicability | Match every part of the actual change against approved kinds and risk classes. Keep test identities in the reviewed verification plan. Ask an authorized person to record the reason when impact is uncertain. A qualifying classification dispute needs its own authorized human disposition. |
| Authority | Assign explicit actions to roles and identify any required distinct people. Verify the authenticated event, scope and role at decision time and recheck current authority at use. An agent can execute a delegated action for its accountable person. Obtain required human confirmation through a channel the agent cannot use to issue it. |
| Enforcement | Name each protected action and the mechanism that can refuse it. A cooperating workflow can pause for review. Required external refusal needs protection at the actual destination. |
| Storage | Set destinations, access, permitted fields, retention periods and triggers, holds and the owner responsible for recovery. Require archive confirmation at a specific action only where policy calls for it. |
| Exceptions | Default to none. Where permitted, an authorized human can except a named additional source obligation for an exact scope and action. Check the time limit, current authority, compensating evidence and revocation. Keep the underlying test or review outcome visible. |

Agile Workflow's `policy-authoring` skill can preview the affected rules and their sources. Ask it to draft a new revision or submit it for review only for those steps you authorize. The current trusted path governs approval and activation. A reorder, rollback or validator replacement requires fresh authority. For a validator change, compare both versions outside the authoritative job on identical read-only inputs. Include current pending work and past blocks. Resolve unexpected differences before adopting the change. Use the prior trust configuration for administrative confirmation.

### Prepare local setup

Agile Workflow's local setup helper takes a version 1 JSON readback from an authorized administrator. Keep it outside the project and under the administrator's control. The readback binds the authorized checkout to the project and records the host, approved validator SHA-256 and verified capabilities for the selected operations. The helper requires Python 3 and a platform with directory-relative operations and symlink protection.

With write authorization, `apply` copies the fields approved for the project audience into the local `engineering/evidence-integration.json` manifest. The external `checkout` binding and raw `capability.source` references stay in the administrator's readback. Use a project label approved for everyone who can read the manifest because the label is copied into the project.

Run these commands from the approved Agile Workflow plugin root. Set `project_root` to the project's absolute path and `readback` to the trusted external file.

```sh
python3 skills/agile-workflow/scripts/install_evidence.py plan --project-root "$project_root" --configuration "$readback"
python3 skills/agile-workflow/scripts/install_evidence.py apply --project-root "$project_root" --configuration "$readback"
python3 skills/agile-workflow/scripts/install_evidence.py verify --project-root "$project_root" --configuration "$readback"
```

Use `plan` for a preview. Use `verify` to compare the local declaration with the approved fields in the readback and check the sibling validator's digest. Repeat the plan to confirm that it proposes no further local writes. Reconcile a conflicting manifest with its owner before retrying. The helper reads supplied capability records offline. Host administrators configure and verify the actual controls through the host.

### Check each action in the protected workflow

Use a trusted coordinator to verify enrollment, policy, identity, evidence and complete history independently of the proposed change. It supplies a version 1 snapshot for the exact project, work, scope, candidate, target, action and check time. Keep the executable and evidence inputs outside the candidate's control in continuous integration. A developer can run the same approved offline evaluator on a coordinator-provided snapshot.

```sh
python3 skills/agile-workflow/scripts/evidence_policy.py check "$snapshot"
```

Read the JSON result as well as the exit code. `eligible` and `unenrolled` both exit `0` and have different consequences. `blocked` exits `1` for a policy block and `2` for malformed, unreadable or unsupported input. An enrolled action can advance only on a current `eligible` result with the required sources. Report the missing or failed obligation and its next owner. Preserve exceptions, open questions and adverse findings in their appropriate records.

Check applicable prerequisites on direct entry and resume. Close the design review and verify implementation authority before starting. Verify protected expectations before production edits. Before asking for acceptance, create an immutable presentation record for the exact combined candidate. Identify the selected verification results, reviews, exceptions and any limitations shown to the approver. The acceptance decision must cite the exact earlier presentation. If a relied-on result, exception or limitation changes, present the updated evidence and obtain fresh acceptance before delivery.

Use one project-designated acceptance conversation. If Knowledge Handoff is selected, have Agile Workflow refer to the same verified answer. Keep personal assessments private. By default, accept the presented result and authorize delivery separately. Combine confirmations only when policy permits the exact pair of decision stages and one person with both authorities explicitly makes both decisions. For example, a combined acceptance and publication confirmation authorizes publication to its named destination. Deployment requires its own authority for the exact destination. Honor any requirement for different people. Opening a draft pull request is a separate action and can precede acceptance when the project allows it.

### Verify protections at each destination

| Destination | What the administrator must verify |
| --- | --- |
| GitHub repository | Check the branch or ruleset, approved check source and all accounts or routes that can write to the protected target. Verify the actual human decision separately. |
| GitLab repository | Check protected branch permissions, the required pipeline and merge request approval rules. Inspect direct push and alternate merge paths. |
| Self-hosted repository | Demonstrate server-side refusal at the intended target and verify the identity and decision source. |
| Release or deployment | The offline evaluator checks `merge`, `publish` and `deploy` separately. For deployment, supply the authority and protection evidence required for that exact target. Verify that each live endpoint can refuse an ineligible request. Protect its credentials and check alternate write paths. |

The protected executor must bind the operation to current authority, the exact candidate and policy, the evidence and history identities, expected destination state and any one-use grant. Recheck the result on revocation, a new blocking finding or changed target. A local hook or successful offline check provides evidence about a specific evaluation. It takes an endpoint control to refuse a write. Identity-provider integration and execution-time protections still require live verification at each endpoint. Before relying on protected merge, demonstrate an otherwise permitted merge being refused for a missing prerequisite and an authorized merge completing in a disposable repository. Repeat with a changed candidate and separately with new adverse history or revoked authority.

## Retain evidence and recover interrupted work

Keep each decision and observed result in the designated record. Use stable versions that authorized readers can retrieve after temporary links or worktree paths change. Retain the source report when it carries essential facts or policy requires it. Keep failed attempts and corrective evidence. Apply retention periods to new records unless an authorized rule includes earlier records. Honor existing holds and verify access through the required period.

When work needs both public and restricted records, keep complementary records with their own permitted fields. A restricted record can point to the public revision. Use a minimal authorized confirmation for a public claim that depends on restricted proof. Keep private identifiers, credentials and personal learning records out of public output. If one write fails, reconcile the record that succeeded before retrying the missing write.

- **Document edits stopped midway.** Compare the files with the walkthrough log and apply only the remaining authorized changes. Recheck dependent topics and required examples before requesting approval.
- **A check changed or lost its evidence.** Verify the current candidate, suite, policy and original record. Rerun dependent checks when inputs change. Report a preservation gap even when the action has no archive prerequisite.
- **A release response was lost.** Reconcile authoritative execution history with the actual destination. Recover a confirmed result without publishing twice. Investigate a pending or unknown outcome before issuing another write.
- **The earlier attempt definitively did nothing.** Retry the same operation only if it cannot complete later, the grant is still unused and current, and all checks are repeated. If the target advanced, use a new operation and verify the scope of any existing delegation on the new combined candidate.
- **A required protection is unavailable.** Hold the affected action. Have the responsible administrator restore the approved control and demonstrate refusal before relying on it again.
