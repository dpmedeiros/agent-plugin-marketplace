# Plan: Check how Codex handles the Claude-only `auto-effort` entry

## Goal

Find out what Codex does with the `auto-effort` entry in `.claude-plugin/marketplace.json`, and report what you observe. The user decides what to change.

## What is known

- `README.md` says Codex and Claude Code read the same `.claude-plugin/marketplace.json`, and gives the Codex install commands.
- The catalog pins `engineering-writing` at `dpmedeiros/agent-engineering-writing-plugin` commit `c11c9df`. That commit has a root `plugin.json` with an `extensions.com.openai` block, a `.claude-plugin/plugin.json`, and a `hooks/hooks.json`.
- The `auto-effort` entry pins `https://github.com/dpmedeiros/agent-auto-effort-plugin.git` at commit `2eb8efe`. That commit has a `.claude-plugin/plugin.json`, a `hooks/hooks.json` that loads `hooks/register.tsx`, and no root `plugin.json`. The entry's description and its README row already say "Claude Code only".
- The entry is in pull request 16, on branch `add-auto-effort`.

## What is not known

- As far as the author knows, nobody has run Codex against a catalog that contains this entry. Codex might list it, skip it, fail on `plugin add`, or reject the whole catalog.
- Which manifest file Codex reads, and whether Codex can load anything from `hooks/register.tsx`, which is written against Claude Code's module API. Step 2 looks both up.

## Refs

Use these full commit shas, which cannot move:

- Baseline, without the entry: `8dc7a970539b23c720ba8f91a281f4220e95a5f1`.
- Test, with the entry: `4b328c263c5fb67c7e222ed475c1b96b0186149f`. Its only differences from the baseline are the `auto-effort` object in `.claude-plugin/marketplace.json` and `README.md`, where the plugin table gained a row and its columns were re-padded. Step 1 checks the catalog hunk and the list of changed files.

## Rules for the run

1. **Isolation.** Create each throwaway Codex home once with `mktemp -d` and record its absolute path. Prefix every Codex command with `CODEX_HOME=<that path>`, including the help commands. Do not rely on `export`, because your shell may not keep state between commands. A new `mktemp -d` per command gives every command an empty home. Confirm in Codex's documentation that Codex reads its config from `CODEX_HOME`. If it uses another variable or path, use that one. List each home immediately before its first `marketplace add` and again after it, and confirm the home gained files. After each `marketplace add`, run the command from step 2 that lists configured marketplaces. If any home lists a marketplace other than `agent-plugin-marketplace`, or you cannot confirm isolation, stop. Read from the documentation where Codex keeps marketplace clones, installed plugins and caches. If any of that state lives outside what `CODEX_HOME` isolates, and the documentation names a variable or flag that moves it, set that variable or flag to a path inside the throwaway home on every Codex command, next to `CODEX_HOME`, and confirm in the home listing that it took effect. If such state cannot be redirected, or a redirect cannot be confirmed, stop before running any state-changing Codex command.
2. **Real config.** The real Codex config directory is the value of `CODEX_HOME` in your own environment if it is set, and otherwise the documented default, expected to be `~/.codex`. Report which source you used. A record is the output of `find <dir> | LC_ALL=C sort` and of `find <dir> -type f -exec shasum -a 256 {} +`, without following symlinks, for the real directory and for each other location rule 1 found. If a directory does not exist, the record says so. If a directory cannot be read, stop. Keep records in their own `mktemp -d` directory. Your own running session writes to the real directory, so take record 1, wait 30 seconds with no Codex command running, take record 2, and exclude from later comparisons only the paths that changed between them. List the excluded paths. If an excluded path is a config, auth, marketplace or plugin file, stop. Compare against record 2 right after the help commands in step 2, right after the first `marketplace add` in each home, after each `plugin add`, and again at the end. If anything outside the excluded paths was added, removed or changed, stop, report the differences, and do not try to undo them. A write by your own session after record 2, such as a token refresh, also stops the run. Report it and say that is the likely cause if it fits.
3. **Authentication, prompts and hangs.** Do not log in, and do not copy credentials or config into a throwaway home. Run each Codex command with stdin from `/dev/null`, `GIT_TERMINAL_PROMPT=0`, `GIT_CONFIG_GLOBAL=/dev/null`, `GIT_CONFIG_NOSYSTEM=1`, `GIT_SSH_COMMAND='ssh -F /dev/null -o BatchMode=yes -o IdentitiesOnly=yes -o IdentityFile=/dev/null'` and a timeout of 120 seconds, using `timeout 120` or `gtimeout 120`, and with `env -u SSH_AUTH_SOCK -u GIT_ASKPASS -u SSH_ASKPASS -u GH_TOKEN -u GITHUB_TOKEN`. If neither timeout command exists, stop. Apply stdin from `/dev/null`, `GIT_TERMINAL_PROMPT=0` and the timeout to `git fetch origin` in step 1 too, but keep your git config for it. If a command needs authentication, asks you to approve something such as trusting a plugin or running a hook, or times out, do not approve or retry it. Stop and report the prompt text or the timeout.
4. **Repositories and tools.** Use only `dpmedeiros/agent-plugin-marketplace` and the repositories its entries pin. The user may not use unapproved marketplaces or repositories. You may read official Codex documentation pages. Do not clone or add anything else. Do not install or upgrade Codex.
5. **No changes.** The only command that may write in this repository is `git fetch origin` in step 1. Do not edit, commit, push or check out anything. Read other commits with `git show <sha>:<path>`. Put any proposed change in the report.
6. **Cleanup.** Delete the throwaway homes and the records directory. Delete each by the literal absolute path that `mktemp -d` printed, after checking that its resolved path is under the resolved value of `${TMPDIR:-/tmp}` and is neither the real Codex directory nor this repository. Delete with `rm -rf -- <path>`. If the check rejects a path, leave it and report it. Afterwards confirm each deleted path is gone with `test ! -e <path>`.

## Steps

1. Record `git status --porcelain` and `HEAD` for this repository. Confirm `git remote get-url origin` is `dpmedeiros/agent-plugin-marketplace` on GitHub. Run `git fetch origin`, confirm both refs exist with `git cat-file -t <sha>`, and confirm each is reachable on the remote: `git ls-remote origin` lists a branch tip, and `git merge-base --is-ancestor <sha> <tip>` succeeds for it. Apply rule 3 to the fetch. Run `git diff <baseline> <test> -- .claude-plugin/marketplace.json` and confirm its only hunk adds the `auto-effort` object. Run `git diff --stat <baseline> <test>` and confirm only that file and `README.md` differ. Confirm `auto-effort` appears only in the test commit's catalog. If a check fails, or the fetch fails, stop and say which.
2. In this order:
   1. Read Codex's current documentation, without running Codex: which variable or path holds its config, where it stores marketplaces, plugins and caches, which marketplace manifest and plugin manifest files it reads, which entry fields it accepts, what it requires from each entry's source, and whether it can load a hooks module such as `hooks/register.tsx`.
   2. Create the throwaway homes and the records directory. Take record 1, wait, and take record 2 (rule 2).
   3. Using the first home, run `codex --version`, `codex plugin --help`, `codex plugin marketplace add --help` and `codex plugin add --help`. If `codex` or `codex plugin` is unavailable, stop. Name the command that lists a marketplace's plugins, the command that lists configured marketplaces, and the command that shows what an installed plugin added. If there is no command that lists configured marketplaces, inspect the home's marketplace files after each `marketplace add` instead. If there is no plugin-listing command, record "none" and skip listing checks. Note whether `marketplace add` accepts a commit sha for `--ref`. If the help text says `--ref` takes only a branch or tag name, stop and ask the user for a branch that lacks the entry (baseline) and one that has it (test).
   4. Compare against record 2 (rule 2). Record the Codex version and the documentation URLs.
3. Baseline. In the first home, run the Codex install commands from `git show 8dc7a970539b23c720ba8f91a281f4220e95a5f1:README.md`, with `--ref main` replaced by `--ref 8dc7a970539b23c720ba8f91a281f4220e95a5f1`, and install `engineering-writing`. Apply the rule 1 listing and the rule 2 comparison around the first `marketplace add`, and the rule 2 comparison after the `plugin add`. Run the listing command and confirm it shows only the baseline catalog's plugins. If any command fails or the listing differs, stop. A failing baseline means the test cannot be interpreted. Likely causes are network limits in your sandbox, missing authentication, or a Codex version without the `plugin` subcommands. If the failure message is about the ref, stop and ask the user for branches as in step 2.3.
4. Test. In the second home, add the marketplace the same way with `--ref 4b328c263c5fb67c7e222ed475c1b96b0186149f`, with the same rule 1 listing and rule 2 comparison. Take a record of the home, by rule 2's method, before and after each `plugin add` and report the difference, in addition to the added-components command if Codex has one. Record whether each command succeeded and its exact output:
   - `codex plugin marketplace add`
   - the listing command, and whether `auto-effort` appears in it
   - `codex plugin add engineering-writing@agent-plugin-marketplace`, first, to check that an unchanged entry still installs
   - `codex plugin add auto-effort@agent-plugin-marketplace`
   - what each install added, from the listings above and the added-components command
5. If any command in step 3 or 4 fails with a transport error (a ref that is unknown, DNS, TLS, an HTTP status or authentication), stop and report it. That is not evidence about the catalog. A message about cloned content, such as a missing or invalid manifest, is a catalog result. Otherwise classify the result and quote the Codex message that the decision rests on. When unsure which kind a message is, quote it and choose D.
   - **C.** `marketplace add` fails with a message about the catalog or one of its entries, or `engineering-writing` does not install from the catalog that has the entry although the baseline passed.
   - Otherwise `engineering-writing` installed, and:
   - **A.** `auto-effort` does not install and its failed install added nothing, and either the listing shows it absent or Codex's message says it is unsupported.
   - **B.** `auto-effort` installs, or its failed install left something behind, or it is listed and its install fails with a message that does not say it is unsupported. Record what an install added, including any hook Codex registers from `hooks/hooks.json`.
   - **D.** None of the above settles it. For example, there is no listing command and the install fails with a message that does not say it is unsupported. Report the exact outputs and do not classify.
6. For B, C and D, search Codex's documentation for a field or filter that keeps an entry out of Codex. If one exists, write the exact catalog change as a proposal, and mark it as the report describes. List any other fallbacks you see, such as a separate Claude-only catalog.
7. For whatever exists so far, run the final comparison (rule 2), check `git status --porcelain` and `HEAD` against the step 1 record, then clean up (rule 6), then report. Every stop in the rules and steps does the same.

## Report

Reply with the items below. This list owns what the report contains.

- which stop condition fired, if one did, and any question for the user
- the Codex version and the documentation URLs, including what they say about the config variable, where Codex stores state, which manifest Codex reads, which entry fields and sources it accepts, and whether Codex can load `hooks/register.tsx`
- the throwaway home paths and the files each home gained
- the record from step 1, the final `git status --porcelain` and `HEAD`, and whether they match
- the real config directory, which source gave it, any other locations you recorded, and the comparisons with the excluded paths listed
- the plugin-listing command, the marketplace-listing command or the fallback you used, the added-components command or the fallback you used, and whether `marketplace add` accepts a commit sha
- a table of every command run, with its real output trimmed to the relevant lines, and the text of any prompt you did not approve
- the classification, the quoted message it rests on, and the evidence for it
- for B, C and D, the documentation search result, the proposal if one exists (marked as not tested with Codex and not validated in either client), and the other fallbacks, all as options for the user
- confirmation that cleanup succeeded, and anything you could not verify

Separate what you observed from what you inferred from documentation.

## Done when

- The report is complete, or a stop condition fired and the report says which.
- For whatever exists so far, the rule 2 comparisons were run and reported, and every `test ! -e` check in rule 6 passed.
- `git status --porcelain` and `HEAD` in this repository match the record from step 1.
