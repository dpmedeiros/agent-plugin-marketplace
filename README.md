# Agent Plugin Marketplace

Install Daniel Medeiros’s agent plugins in Codex and Claude Code. Plugins available in both clients use the same pinned revision.

The plugins follow an opinionated engineering workflow:

- Agree on what the software should do before coding using Agile practices and a thorough design authoring and review workflow
- Use TDD development practices
- Implementation and testing should be done independently by separate agents without bias
- Review the exact revision you plan to ship and leave approval and release decisions to people

Use the plugin that helps with the step you’re on.

## Plugins

| Plugin ID | When to use it |
| --- | --- |
| `agile-workflow` | Split a feature into work items, check whether a Story is ready or walk through a delivery. [Agile Workflow examples](docs/engineering-workflows.md#agile-workflow) |
| `auto-effort` | Pick reasoning effort for each prompt and show the prompt-cache countdown in Claude Code. [Auto Effort](https://github.com/dpmedeiros/agent-auto-effort-plugin#readme) |
| `design-walkthrough` | Work through a design choice, simplify a proposal or review how a finished feature behaves. [Design Walkthrough examples](docs/engineering-workflows.md#design-walkthrough) |
| `independent-implementation` | Have separate agents establish tests, implement a change and review the result. [Independent Implementation examples](docs/engineering-workflows.md#independent-implementation) |
| `engineering-writing` | Revise a setup guide, explain a pull request or write a review finding someone can act on. [Engineering Writing examples](docs/engineering-workflows.md#engineering-writing) |
| `harness-gate` | Review instruction changes before committing, inspect an exact Java dependency version or check which sources a review covers. [Harness Gate examples](docs/engineering-workflows.md#harness-gate) |

## Install a plugin

Add the marketplace once in each client you use. The commands install Engineering Writing. For another plugin available in your client, substitute its ID from the table for `engineering-writing`.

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

## Maintain the catalog

Update the entry's `source.sha` in each catalog that lists the plugin. Keep the pins for shared plugins in sync. Add Claude Code mods such as Auto Effort to the Claude Code catalog. [Codex catalog](.agents/plugins/marketplace.json) · [Claude Code catalog](.claude-plugin/marketplace.json)

## License

The marketplace is licensed under [Apache License 2.0](LICENSE). Each plugin’s license is in its source repository.
