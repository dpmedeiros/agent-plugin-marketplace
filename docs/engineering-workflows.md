# Working with agents on a software change

A customer retries an export after a timeout and ends up with two files. You want retries to return the original export. How do you give an agent enough direction to fix the bug and know whether the fix is ready to ship?

Use the example below as a template for your own change. The same approach works if you maintain the project alone. Each plugin works on its own, so pick the one that helps with the work in front of you.

## Choose and install a plugin

| What are you trying to do? | Start here |
| --- | --- |
| Decide how the software should behave in a particular situation. | [Design Walkthrough](https://github.com/dpmedeiros/agent-design-walkthrough-plugin) |
| Turn a decision into a work item, check who needs to approve it, or coordinate delivery. | [Agile Workflow](https://github.com/dpmedeiros/agent-agile-workflow-plugin) |
| Have someone independent of the implementer establish the tests and review the fix. | [Independent Implementation](https://github.com/dpmedeiros/agent-independent-implementation-plugin) |
| Explain a design decision, write a change summary, or report what you tested. | [Engineering Writing](https://github.com/dpmedeiros/agent-engineering-writing-plugin) |
| Run supported checks on agent instructions or plugin changes through hooks. | [Harness Gate](https://github.com/dpmedeiros/llm-harness-md-files) |

Add the marketplace in Codex or Claude Code, install the plugin you want, and start a fresh session. If a skill or option is missing, check the installed version and any version your project pins. [Marketplace installation instructions](../README.md#install-a-plugin)

## Decide what the fix should do

Tell Design Walkthrough what a person experiences and give it a specific decision to help with. Point it to the issue or design if you have one. You can start with this request.

> A customer retries an export after a timeout and gets two files. Walk me through what should happen if the first request already created a file, and what should happen if it never reached the server. Discuss the cases with me before updating any documents.

You might decide that a retry of the same request always returns the same export. Write down an example that makes the rule testable. The first request creates a file and loses its response. The retry returns that file’s identifier. The system still contains exactly one export for the request.

If you use Agile Workflow, ask it to put the decision and the example in your existing issue or work item. Give the agent the project’s tracker, template and approval rules. Before authorizing implementation, confirm that the issue describes both what the customer should see and what should happen to the stored files. [Using Agile Workflow in a project](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#use-it-in-a-project)

<a id="review-a-design-and-keep-its-documents-current"></a>

### Choose when to update the design

Design Walkthrough can update the design, its examples and the acceptance criteria together. Tell it which files it may edit. Your project’s rules determine when those edits are allowed.

| Mode | When edits happen |
| --- | --- |
| `topic` | After you finish a major topic. This is the default. |
| `walkthrough` | At the end of the review, when the decisions have been checked together. |
| `manual` | When you explicitly ask for a specific edit. |

Add `sync=manual`, `sync=walkthrough` or `sync=topic` to your request to set the mode for this review. To share a default with your team, put `.design-walkthrough.json` at the project root. This example defaults to editing at the end.

```json
{
  "version": 1,
  "default_sync_mode": "walkthrough"
}
```

Check the mode the agent reports when you start or resume. A configuration error pauses automatic edits. In manual mode, ask the agent to apply any remaining changes before approving the design. [Configuration and examples for both clients](https://github.com/dpmedeiros/agent-design-walkthrough-plugin/blob/main/README.md#choose-when-design-documents-change)

For a walkthrough you plan to resume, keep the working log private and use it to find open questions. If someone needs to reconstruct the review later, authorize a durable record in your project’s existing store. When your project allows repository storage and has no convention, the skill can propose a versioned JSON record beside the design. Approval cites the completed review. Starting implementation requires its own authorization. [Starting or resuming a design review](https://github.com/dpmedeiros/agent-design-walkthrough-plugin/blob/main/README.md#start-or-resume-a-review)

<a id="establish-acceptance-tests-before-implementation"></a>

## Catch the bug before changing the code

Independent Implementation always requires an independent check of the expected behavior. Your authorization to implement the agreed change covers preparing and running its tests. Ask a separate person or agent to establish what the tests must prove before the implementer edits production code.

> Use Independent Implementation for this export fix. Have a separate agent check whether our existing retry test catches duplicate files. Add only the missing coverage. Show me what fails on the original revision before starting the fix.

An existing unit or integration test may already do the job. A retry test that verifies the returned identifier and counts the stored files can catch the duplicate. If the current test checks only for a successful response, add the missing assertion. You should see the test catch the duplicate on the original revision and pass with one export on the corrected revision.

If the original revision lacks the interface needed to run a new test, agree on the expected results first. Run the test as soon as the interface exists.

Have the person or agent coordinating the work save a copy of the tests and the files they depend on. By default, the implementer agrees to leave them alone. The coordinator checks them against the saved copy before and after the work. Independent Implementation calls this **cooperative protection**. If your project requires write restrictions, verify them before giving the implementer access. [Acceptance testing and test reuse](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/skills/independent-implementation/references/acceptance-testing.md) · [Configuring separate engineering roles](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/README.md#use-the-engineering-roles)

## Review the fix and decide when to ship

Ask for results on the exact revision you intend to merge. For the export fix, you want to see which test reproduced the bug, what changed after the fix, and what the reviewer checked. If the final revision changes after review, rerun the affected checks. If your project allows a focused re-review of a correction, a fresh reviewer checks the correction and verifies which earlier coverage still applies. A full review is required when that earlier coverage can’t be verified. [Independent review procedure](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/skills/independent-implementation/references/review.md)

When you’re satisfied with the fix, tell Agile Workflow which revision you accept and ask it to update the issue. If you use Knowledge Handoff to walk through the fix, have Agile Workflow record your answer from that conversation. Keep personal learning notes private. If you want the agent to merge or release the fix, name the destination and authorize that operation under your project’s rules. Afterward, check what actually landed. [Delivery walkthrough and Knowledge Handoff](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#walk-through-a-delivery-and-assess-retention)

<a id="retain-evidence-and-recover-interrupted-work"></a>

### If you have to pick up the work later

Keep the issue, the tested revision and the useful results together. Save a failed test or review when you’ll need it to explain the correction. Follow your project’s retention rules and keep restricted reports in their approved store. A public summary can link to the public revision while the private record preserves the supporting details.

If a release times out, check the destination and its activity history before trying again. The export example applies here too. A missing response can leave you unsure whether the operation already happened. Retry only after confirming that the attempt neither completed nor can still complete and that your authorization is current. [Recording outcomes and recovering interrupted operations](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/skills/agile-workflow/references/evidence-policy.md#record-and-execute)

<a id="enroll-a-project-in-formal-engineering-evidence"></a>

## Add formal evidence when your project needs it

Your project may want a rule that says a change to stored data needs an independent recovery test and a maintainer’s approval before merge. **Formal engineering evidence** lets the project name the records it requires and check them for a specific action. If your project confirms it is unenrolled, use its ordinary workflow. For an enrolled project, the active policy applies even if you skipped the local installer. If you can’t confirm the project’s status, ask its administrator before advancing the affected work. [What Agile Workflow does in each case](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#check-engineering-evidence)

<a id="select-policies-and-authorities"></a>

1. **Choose the rules and who can approve.** Start with a shared policy if you have one and add project requirements where needed. If the company requires a security reviewer and your project requires a maintainer, both reviews still apply. Ask Policy Authoring to show the resulting requirements before you save or submit a revision. Approval binds to the exact ordered revisions. Keep prior revisions immutable and obtain fresh approval before switching back to one. Where policy permits it, a solo maintainer can confirm their own change through a separate human action the agent cannot perform. [Drafting a policy](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#propose-a-policy) · [Policy and authority rules](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/skills/agile-workflow/references/evidence-policy.md)
2. **Set up the project.** The administrator chooses the trusted sources for decisions and test or review records. They also set who can read those records and how long to keep them. The installer previews, writes and verifies the local declaration using the administrator’s verified settings. Configure branch, release or deployment controls separately on the service that can actually refuse the operation. The setup instructions include the commands and supported settings for GitHub, GitLab and self-hosted systems. [Local setup and installer commands](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#prepare-the-local-declaration)
3. **Test the protection before turning it on.** In a disposable project, show that the destination refuses a change with missing evidence and allows an authorized change. Check what landed. Repeat with changed evidence or revoked permission after a passing check. An offline check can tell you that the records support an action. Only the destination can prove it will refuse the write. Activate the policy after the administrator authorizes the exact selection and verifies the required controls. [Verifying protection and activating a policy](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#verify-protection-and-activate)

<a id="prepare-local-setup"></a>
<a id="check-each-action-in-the-protected-workflow"></a>
<a id="verify-protections-at-each-destination"></a>

For command syntax and record formats, see [offline validation](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#run-an-offline-check) and [formal review records](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/skills/independent-implementation/references/review.md). If your project allows exceptions, have the authorized person record the reason and limits for the specific requirement. Keep the original result with the decision. [Policy exceptions](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/skills/agile-workflow/references/evidence-policy.md#exceptions)
