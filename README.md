# Agent Plugin Marketplace

Install Daniel Medeiros's agent plugins in Codex and Claude Code from a single marketplace. Each entry points to a specific commit in the plugin's source repository. Plugins available in both clients use the same revision.

## Install a plugin

Add the marketplace once in each client you use. The commands below install Engineering Writing. For another plugin that your client supports, use its ID from the table before `@agent-plugin-marketplace`.

**Auto Effort is available only in Claude Code.** Install it with `claude plugin install auto-effort@agent-plugin-marketplace` after adding the marketplace in Claude Code. It uses Claude Code’s mod API, and the Codex hook loader rejects its `modules` configuration.

### Codex

```sh
codex plugin marketplace add dpmedeiros/agent-plugin-marketplace --ref main
codex plugin add engineering-writing@agent-plugin-marketplace
```

### Claude Code

```sh
claude plugin marketplace add dpmedeiros/agent-plugin-marketplace
claude plugin install engineering-writing@agent-plugin-marketplace
```

## Plugins

| Plugin ID                    | What it does                                                                                                      | Source                                                                                              |
|------------------------------|-------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| `agile-workflow`             | Plan, review, and deliver project work.                                                                           | [Agile Workflow](https://github.com/dpmedeiros/agent-agile-workflow-plugin)                         |
| `auto-effort`                | Pick reasoning effort for each prompt and show the prompt-cache countdown. Claude Code only.                      | [Auto Effort](https://github.com/dpmedeiros/agent-auto-effort-plugin)                               |
| `design-walkthrough`         | Work through software designs and review delivered behavior.                                                      | [Design Walkthrough](https://github.com/dpmedeiros/agent-design-walkthrough-plugin)                 |
| `engineering-writing`        | Draft and revise engineering documentation and messages.                                                          | [Engineering Writing](https://github.com/dpmedeiros/agent-engineering-writing-plugin)               |
| `harness-gate`               | Enforce supported agent rules through hooks.                                                                      | [LLM harness](https://github.com/dpmedeiros/llm-harness-md-files)                                   |
| `independent-implementation` | Assign test writing, implementation, fixes, and review to separate agents. Run post-mortems after implementation. | [Independent Implementation](https://github.com/dpmedeiros/agent-independent-implementation-plugin) |

## Maintain the catalog

Update the entry's `source.sha` in each catalog that lists the plugin. Keep the pins for shared plugins in sync. Add Claude Code mods such as Auto Effort to the Claude Code catalog. [Codex catalog](.agents/plugins/marketplace.json) · [Claude Code catalog](.claude-plugin/marketplace.json)

## License

The marketplace is licensed under [Apache License 2.0](LICENSE). Each plugin's license is in its source repository.
