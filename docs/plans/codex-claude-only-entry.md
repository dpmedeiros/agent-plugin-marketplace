# Verify that the published Codex catalog excludes Auto Effort

This historical procedure applies to marketplace revisions before Auto Effort gained Conocidex support. For current installations, see the [Auto Effort setup guide](https://github.com/dpmedeiros/agent-auto-effort-plugin#install).

The marketplace publishes two catalogs from the same repository. Codex uses [the Codex catalog](../../.agents/plugins/marketplace.json) and Claude Code uses [the Claude Code catalog](../../.claude-plugin/marketplace.json). Verify that a fresh Codex install can use a shared plugin and cannot install Auto Effort from the published catalog. Read the Claude Code catalog to confirm Auto Effort is still offered there.

## Published behavior and earlier evidence

The current shared entries are `agile-workflow`, `design-walkthrough`, `engineering-writing` and `independent-implementation`. They use the same source URLs and commit pins in both catalogs. The Claude Code catalog also lists `auto-effort`. Use the [current catalogs](../../README.md#maintain-the-catalog) to derive the expected list on each run.

The original experiment compared two commits from when the repository had only a Claude-compatible catalog. Its baseline was `8dc7a970539b23c720ba8f91a281f4220e95a5f1`. The test commit `4b328c263c5fb67c7e222ed475c1b96b0186149f` added Auto Effort to that catalog. The change that followed reported that Codex could offer Auto Effort from the legacy catalog and that its hook loader rejected the Claude Code `modules` registration. The same PR reported that Codex 0.179.0 omitted Auto Effort from the new catalog and rejected an install request for it. Claude Code 2.1.288 validated its catalog and the Auto Effort package. The dual-catalog change is merged. The original pins remain available for reproducing the legacy behavior on a specific client version. [PR #16](https://github.com/dpmedeiros/agent-plugin-marketplace/pull/16) · [PR #20](https://github.com/dpmedeiros/agent-plugin-marketplace/pull/20)

## Prepare an isolated run

1. Wait for other agents using the same Codex home to finish. From the marketplace checkout, record `git status --porcelain`, `HEAD` and the origin URL. Fetch origin. Use `git ls-remote --symref origin HEAD` to confirm the default branch and record its commit. Verify that the fetched commit matches the advertised tip before using it. Keep that commit fixed for the run. Read both catalogs from it with `git show <sha>:<path>`. Confirm they have the same marketplace name and that both catalogs use the same source URLs and commit pins for every shared entry. Confirm that Auto Effort appears only in the Claude Code catalog.
2. Create one empty Codex home and a separate records directory with `mktemp -d`. Keep both absolute paths. Run all Codex commands from this home with `CODEX_HOME` set to it. Use the installed CLI. Run version and help after taking both initial snapshots. Confirm the marketplace and plugin commands from help and the [CLI reference](https://learn.chatgpt.com/docs/cli/reference). If an available-plugin listing command is missing, use the registered manifest as evidence of the catalog contents and report that the client's listing remains unverified.
3. Resolve the real Codex directory from the caller's `CODEX_HOME` or the documented default, `~/.codex`. Record its paths with `find <dir> | LC_ALL=C sort` and its file hashes with `find <dir> -type f -exec shasum -a 256 {} +`. Use the same method for any external configuration or catalog paths in use, including `~/.agents/plugins` and `/etc/codex` on Linux. Record absences and stop on unreadable locations. Keep the snapshots in the records directory and leave symlinks unfollowed. Repeat after 30 seconds without test CLI activity. [Codex state locations](https://learn.chatgpt.com/docs/config-file/config-advanced#config-and-state-locations)
4. Compare the second snapshot with the first. Repeat the comparison against the second snapshot after help, marketplace registration, and each install attempt. Stop if real configuration, authentication, marketplace or installed plugin state changes, or if a changed path cannot be identified. Report runtime activity separately. Known runtime artifacts include Codex's local SQLite databases and sidecars, session transcripts, log and event files, model and tool caches, and temporary helper or thread-lock files. Compare their paths and hashes too. A new runtime artifact during the test can be reported without treating it as a configuration change. Keep marketplace snapshots, plugin caches and plugin data in the protected comparison.
5. Run each Codex command with stdin from `/dev/null` and a 120-second timeout. Set `GIT_TERMINAL_PROMPT=0`, `GIT_CONFIG_GLOBAL=/dev/null`, `GIT_CONFIG_NOSYSTEM=1` and `GIT_SSH_COMMAND='ssh -F /dev/null -o BatchMode=yes -o IdentitiesOnly=yes -o IdentityFile=/dev/null'`. Unset `SSH_AUTH_SOCK`, `GIT_ASKPASS`, `SSH_ASKPASS`, `GH_TOKEN`, `GITHUB_TOKEN`, `OPENAI_API_KEY` and `CODEX_API_KEY` for those commands. Apply the timeout, closed stdin and `GIT_TERMINAL_PROMPT=0` to repository fetch and remote checks while keeping the usual Git config. Use only this marketplace and its pinned sources. Stop on authentication or approval prompts, transport errors or timeouts. Keep the test home free of copied credentials and do not trust or run hooks.

## Verify the published catalog

1. List the test home. Add the marketplace from the commit recorded above, list the home again to verify that it gained files, and run `codex plugin marketplace list --json`. Confirm that the only configured marketplace is `agent-plugin-marketplace` and its root is inside the test home. Inspect the registered marketplace's files if the CLI has no listing command. Stop if you cannot confirm isolation. If the CLI rejects a commit for `--ref`, report the exact result before changing the ref.

   ```sh
   codex plugin marketplace add dpmedeiros/agent-plugin-marketplace --ref "<published-sha>"
   ```

2. List the available entries. Compare the IDs with the Codex catalog at the recorded commit. Auto Effort must be absent. If it is listed, capture the output and report a regression before attempting any install of Auto Effort.

   ```sh
   codex plugin list --marketplace agent-plugin-marketplace --available --json
   ```

3. Install Engineering Writing as a shared-plugin control. Compare the test home before and after, including the plugin cache and configuration. Confirm the install uses the expected marketplace and report the installed version and path. Installing a plugin does not establish that its hooks ran. [Codex plugin hooks](https://learn.chatgpt.com/docs/hooks#plugin-bundled-hooks)

   ```sh
   codex plugin add engineering-writing@agent-plugin-marketplace --json
   ```

4. Request Auto Effort by its fully qualified ID. Expect Codex to reject the request because the plugin is absent. Check that the attempt added no Auto Effort cache, configuration or hook files. Record the exact result. A transport, authentication or timeout failure makes the request inconclusive.

   ```sh
   codex plugin add auto-effort@agent-plugin-marketplace
   ```

5. Complete the final real-directory comparison even if the run stopped early. Check the checkout's status and `HEAD` against the initial record. The test itself permits only the fetch to write to the checkout. Confirm that each temporary directory resolves under `${TMPDIR:-/tmp}` and is distinct from the checkout and the real Codex directory. Delete each by the absolute path printed by `mktemp -d` using `rm -rf -- <path>`. Confirm each deletion with `test ! -e <path>`. Leave any path that fails the safety check and report it.

## Report

- Give the published commit, client version, catalog paths, shared pin check, and the Auto Effort entry in the Claude Code catalog.
- Record the marketplace listing, available plugin IDs, Engineering Writing result, and exact Auto Effort response. Include relevant files gained by the test home or say where the run stopped.
- Report the protected state comparisons and any runtime changes, the final Git status and commit, and cleanup results.
- Attribute the legacy result to PR #20. Identify anything verified only by reading the catalog, including Claude Code availability unless the Claude Code client was run in a separate authorized test.
