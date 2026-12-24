# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A plugin catalog for Codex and Claude Code. It contains no plugin code, build or test suite. Each plugin lives in its own repository, `dpmedeiros/agent-<plugin-name>-plugin`, and the catalogs pin it to an exact commit through `source.sha`. Both clients install from `main`, so a merged pin is a release.

There are two catalogs:

- `.agents/plugins/marketplace.json` for Codex
- `.claude-plugin/marketplace.json` for Claude Code

A plugin that supports both clients has the same pin and description in both files. A plugin that supports only one client is listed only in that client's catalog.

## Updating a pin

1. Use the full SHA of a commit already merged to the plugin repository's `main`.
2. Check that the version matches in both manifests at that commit. Codex reads the root `plugin.json` and Claude Code reads `.claude-plugin/plugin.json`.
3. Update `source.sha` in every catalog that lists the plugin.
4. Name the plugin and version in the commit subject, for example `Pin Engineering Writing 0.5.22`.
5. After the change reaches `main`, read back the published pins.

Read the manifest versions at a commit:

```sh
for f in plugin.json .claude-plugin/plugin.json; do
  gh api "repos/dpmedeiros/agent-<plugin-name>-plugin/contents/$f?ref=<sha>" \
    -H "Accept: application/vnd.github.raw" | jq -r .version
done
```

## Checks

```sh
# Validate the Claude Code catalog (does not cover the Codex catalog)
claude plugin validate .

# Compare the catalogs; any output must be an intentional host-specific difference
diff <(jq -S . .agents/plugins/marketplace.json) <(jq -S . .claude-plugin/marketplace.json)
```

## Documentation

- `README.md` has the plugin table and install commands. Update it when adding or removing a plugin or changing which clients it supports.
- `docs/engineering-workflows.md` has example prompts for each plugin except Auto Effort, Usage Meter and Worklog, which link to their own READMEs. Its links point to headings in the plugin repositories, some at `main` and some at a fixed commit. Check them when a plugin's README changes.
