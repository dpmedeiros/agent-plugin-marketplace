# Engineering plugins by task

Pick a plugin for the work in front of you. Each works on its own. [Marketplace installation commands](../README.md#install-a-plugin)

Start a new session in your project after installing the plugin. In Codex, select the skill from the `$` menu. In Claude Code, select the plugin’s slash command from the `/` menu. Copy an example prompt below and adapt the file paths or work items to your project.

## Agile Workflow

Use Agile Workflow when a feature needs to be broken into reviewable pieces or you need to find out what is ready to start or accept. It uses the project’s work records and approval rules. Those records might be GitHub issues, Jira tickets or Markdown files.

**Example prompt** · Plan a feature

> Use Agile Workflow to split scheduled report delivery into Stories I can accept one at a time. Show me the proposed split before creating or editing any work items.

[Plan work in a project](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#use-it-in-a-project)

**Example prompt** · Check readiness

> Check whether Story REPORT-42 is ready to implement. Point to the current scope, approval and any missing prerequisites.

[Check implementation readiness](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#use-it-in-a-project)

**Example prompt** · Check a project with a formal evidence policy

> Check whether this pull request is eligible to merge under our engineering evidence policy. Tell me which required tests, reviews or approvals are missing for this revision.

[Check a project’s engineering evidence](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/ecc83991f0f9838be5af7b222a6d3911d96013f5/README.md#check-engineering-evidence)

**Example prompt** · Propose evidence rules

> Use Policy Authoring to propose an independent recovery test requirement for changes that write to persistent storage. Show which actions the proposal would affect.

[Propose a policy](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/ecc83991f0f9838be5af7b222a6d3911d96013f5/README.md#propose-a-policy)

**Example prompt** · Walk through a delivery

> Use Knowledge Handoff to walk me through REPORT-42 before I decide whether to accept it. Show how a scheduled report reaches its recipients and which test verifies that path.

[Walk through a delivery and practice what you learned](https://github.com/dpmedeiros/agent-agile-workflow-plugin/blob/main/README.md#walk-through-a-delivery-and-assess-retention)

## Design Walkthrough

Use Design Walkthrough when a design choice needs a decision or you want to see how a finished change behaves. It takes you through one scenario at a time so you can settle questions and see their consequences.

**Example prompt** · Explore a design

> Use Design Walkthrough to review `docs/team-exports.md`. Start with a team administrator setting an export format. Then cover what happens if the format is removed.

[Start or resume a review](https://github.com/dpmedeiros/agent-design-walkthrough-plugin/blob/main/README.md#start-or-resume-a-review)

**Example prompt** · Choose when edits land

> Use Design Walkthrough with `sync=manual` for `docs/team-exports.md`. Discuss the design with me and apply settled decisions when I ask.

[Choose when design documents change](https://github.com/dpmedeiros/agent-design-walkthrough-plugin/blob/a9ec1e1196683c11fc28e16564a63acb16685799/README.md#choose-when-design-documents-change)

**Example prompt** · Simplify a proposal

> Run an Architectural Reduction Review on `docs/team-exports.md`. Check whether we still need a second scheduling service and trace what we could remove with it.

[Run an architectural reduction review](https://github.com/dpmedeiros/agent-design-walkthrough-plugin/blob/main/README.md#run-an-architectural-reduction-review)

**Example prompt** · Inspect delivered behavior

> Walk me through the export change using the design, this pull request and its test results. Show what happens when a user exports a report with the team default and what the tests verify.

[Review delivered behavior](https://github.com/dpmedeiros/agent-design-walkthrough-plugin/blob/main/README.md#start-or-resume-a-review)

## Independent Implementation

Use Independent Implementation when you want tests and review to check the required behavior independently of the production code. Separate agents establish coverage, make changes and review the candidate. Use its companion skills for code review, review source selection and skill authoring.

In Codex, [set up the engineering roles](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/README.md#use-the-engineering-roles) once after installation. Rerun setup only when `get-agent-args` reports a [stale role definition](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/skills/setup-engineering-roles/SKILL.md#refresh-a-stale-codex-role). Claude Code loads the roles directly from the plugin.

**Example prompt** · Fix a bug with independent tests

> Use Independent Implementation for this authorized fix. Submitting the same export request twice creates two files. Have a separate agent check whether an existing test catches that bug and add coverage only if needed. Show the test result before changing production code.

[Verify acceptance behavior independently](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/README.md#use-the-skill)

**Example prompt** · Review or re-review a candidate

> Use Independent Implementation to review this pull request against issue #42. Identify the revision and tests you checked. If a correction changes the revision, check the changed behavior and say which earlier checks still apply.

[Prepare an independent review](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/skills/independent-implementation/references/review.md)

**Example prompt** · Investigate costly rework

> Run an Implementation Post-Mortem on the export fix. Trace why the restart case surfaced after two rounds of fixes and identify the earliest check that could have caught it.

[Run an Implementation Post-Mortem](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/skills/implementation-post-mortem/SKILL.md)

**Example prompt** · Check agent instructions and plugin changes

> Use Skill Authoring on the staged `AGENTS.md` and skill edits. Flag conflicting rules and check the plugin version and behavioral eval coverage.

[Check instruction and plugin changes](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/skills/skill-authoring/SKILL.md)

**Example prompt** · Choose review sources

> Use Review Sources to check which release-policy documents apply to this pull request. Read each candidate’s opening and headings before deciding whether to exclude it.

[Select review sources](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/skills/review-sources/SKILL.md)

**Example prompt** · Review code

> Use Independent Implementation’s Code Review skill on this branch. Check the complete diff against `main` and cite the file and line for each issue you find.

[Review code](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/skills/code-review/SKILL.md)

In Claude Code, the Independent Implementation hooks can require the agent to read the applicable guide before editing instructions or code. [Claude Code hooks](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/docs/hooks.md#claude-code)

**Example prompt** · Inspect a Java dependency

> Use Inspect Java Dependencies to find where our pinned Jackson version handles unknown JSON fields. Read the source JAR for that version and point me to the method.

[Inspect Java dependencies](https://github.com/dpmedeiros/agent-independent-implementation-plugin/blob/main/skills/inspect-java-dependencies/SKILL.md)

## Engineering Writing

Use Engineering Writing when a reader needs to follow instructions, make a decision or act on a finding. Give it the draft or source material and say who will read it.

**Example prompt** · Revise documentation

> Use Engineering Writing to revise `docs/setup.md` for a developer on their first day. Get them to a successful local run before introducing optional settings. Preserve the working commands.

[Write technical documentation](https://github.com/dpmedeiros/agent-engineering-writing-plugin/blob/main/README.md#rewrite-a-setup-guide)

**Example prompt** · Draft a change summary

> Draft the pull request description from this diff and the test output. Explain what changed for users, which checks ran and which platforms still need verification.

[Write change summaries](https://github.com/dpmedeiros/agent-engineering-writing-plugin/blob/main/README.md#draft-a-pull-request-description)

**Example prompt** · Explain a review finding

> Rewrite this review comment so the author can reproduce the empty-batch failure. Say which input triggers it and what the caller sees.

[Write review comments](https://github.com/dpmedeiros/agent-engineering-writing-plugin/blob/main/README.md#write-a-review-comment)
