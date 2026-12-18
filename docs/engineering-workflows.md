# Working with agents on a software change

Agree on what the software should do. Establish acceptance tests independently before changing production code. Reuse tests that already prove the behavior and review the exact revision you intend to ship. People decide what to approve and release.

## Choose and install a plugin

Each plugin works on its own. [Install the one you need in Codex or Claude Code.](../README.md#install-a-plugin)

| If you want to… | Use |
| --- | --- |
| Work through how a change should behave | [Design Walkthrough](https://github.com/dpmedeiros/agent-design-walkthrough-plugin) |
| Track work, check approvals or coordinate delivery | [Agile Workflow](https://github.com/dpmedeiros/agent-agile-workflow-plugin) |
| Keep testing and review independent of implementation | [Independent Implementation](https://github.com/dpmedeiros/agent-independent-implementation-plugin) |
| Explain a decision, change or test result | [Engineering Writing](https://github.com/dpmedeiros/agent-engineering-writing-plugin) |
| Run agent and plugin checks through hooks | [Harness Gate](https://github.com/dpmedeiros/llm-harness-md-files) |

## Decide what the fix should do

Give Design Walkthrough the issue or draft design. Ask it to work through what people should see when things go right and when they fail. Record the decisions in your project’s usual issue or design document. Agile Workflow can help turn them into work items. [Design Walkthrough setup](https://github.com/dpmedeiros/agent-design-walkthrough-plugin/blob/main/README.md#start-or-resume-a-review) · [Agile Workflow setup](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#use-it-in-a-project)

<a id="review-a-design-and-keep-its-documents-current"></a>

### Choose when to update the design

Design Walkthrough applies authorized edits after each completed topic by default. Use `sync=walkthrough` to save edits for the end or `sync=manual` to apply them on request. Set a team default in `.design-walkthrough.json`. If you need a durable review record, say where it can be saved. Approving the design and authorizing implementation are separate decisions. [Modes, configuration and review records](https://github.com/dpmedeiros/agent-design-walkthrough-plugin/blob/main/README.md#choose-when-design-documents-change)

<a id="establish-acceptance-tests-before-implementation"></a>

## Catch the bug before changing the code

Assign someone other than the implementer to decide what the acceptance tests must prove. You can use a separate agent if you work alone. One implementation authorization covers the tests.

Check existing tests first. If the bug is a retry that creates two exports, a test that counts the exports may already cover it. Add only missing coverage. Record what happens on the original revision and confirm the tests pass on the fix.

By default, the coordinator saves the agreed test files and checks them for changes before and after implementation. The implementer leaves those files alone. If your project requires write protection, verify it before work starts. [Test reuse and protection](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/skills/independent-implementation/references/acceptance-testing.md)

## Review the fix and decide when to ship

Ask the reviewer which revision they checked and which tests ran. If the fix changes after review, rerun the affected checks. When your project allows focused re-review, use a fresh reviewer to check the correction and confirm which earlier coverage still applies.

Record the revision you accept. Follow your project’s rules for authorizing the merge or release to its destination. [Independent review](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/skills/independent-implementation/references/review.md) · [Delivery walkthrough](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#walk-through-a-delivery-and-assess-retention)

<a id="retain-evidence-and-recover-interrupted-work"></a>

### If you have to pick up the work later

Keep decisions and results in the project’s approved records, including failures that explain a correction. If a release times out, check the destination and its history before retrying. [Recording outcomes and recovering an interrupted release](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/skills/agile-workflow/references/evidence-policy.md#record-and-execute)

<a id="enroll-a-project-in-formal-engineering-evidence"></a>

## Add formal evidence when your project needs it

Formal evidence is optional. It lets a project require specific tests, reviews or approvals before an action such as merging. A project with confirmed unenrolled status uses its existing workflow. If you’re unsure of its status, check with the maintainer. [How Agile Workflow checks enrollment](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#check-engineering-evidence)

<a id="select-policies-and-authorities"></a>
<a id="prepare-local-setup"></a>
<a id="check-each-action-in-the-protected-workflow"></a>
<a id="verify-protections-at-each-destination"></a>

1. Choose the rules and who can approve. Policy Authoring can draft a revision. If both the company and the project require a reviewer, both requirements apply. [Draft a policy](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#propose-a-policy)
2. Set up the local declaration and configure the service that can block the action. An offline check reports eligibility. The repository host or release service enforces it. [Installer and setup options](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#prepare-the-local-declaration)
3. Verify that the service refuses a change with missing evidence and allows an authorized change before activating the policy. [Verify protection and activate](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#verify-protection-and-activate)
