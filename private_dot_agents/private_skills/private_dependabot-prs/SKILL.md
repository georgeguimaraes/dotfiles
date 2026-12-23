---
name: dependabot-prs
description: Review, update, verify and optionally merge Dependabot PRs sequentially across Elixir, npm/pnpm, Python/uv and GitHub Actions.
---

# Process Dependabot pull requests

Follow George's scope, order and instructions for this run. Inspection and reporting do not authorize reviews, pushes, comments, closures or merges. Carry explicit authorization for safe merges through the workflow.

## Identify the scope

List all open Dependabot PRs in this repository. Collect every page before sorting by number. Check for API failures before acting on the list.

```bash
set -o pipefail
gh api --paginate 'repos/{owner}/{repo}/pulls?state=open&per_page=100' | \
  jq -s 'add | map(select(.user.login == "dependabot[bot]")) | sort_by(.number)[] | {number, title, base: .base.ref}'
```

For each number `n`, inspect every changed path. Use the files to classify the update.

```bash
gh api --paginate "repos/{owner}/{repo}/pulls/$n/files?per_page=100" --jq '.[].filename'
```

Process one PR at a time, oldest first by default. Start each review from its current base because a previous merge can change it.

## Check each update

1. Read `gh pr view "$n" --json baseRefName,headRefName,headRefOid,changedFiles`. Check the file count against the listing. Inspect the full diff if the API omitted files.
2. Use `gh pr checkout "$n"` in a clean worktree. Fetch the actual base with `git fetch origin "$base"`. Rebase onto `origin/$base`. Flag conflicts outside the lock or manifest.
3. Identify each project from its lockfile path, workspace configuration and `.github/dependabot.yml`. Keep the intended manifest changes. Restore only the relevant lockfile from the current base with `git checkout "origin/$base" -- "$lock"`.
4. Regenerate each lock in its own project directory. A stale lock can restore dependencies the base already replaced.

| Project | Regeneration |
| --- | --- |
| Hex | Run `mix deps.unlock <package>` for each target, then `mix deps.get`. Avoid `mix deps.update` because it updates unrelated dependencies. |
| pnpm | Run `pnpm install --lockfile-only`. Use `--ignore-workspace` only for independent projects that would otherwise use a parent workspace. Align explicit and catalog pins. |
| uv | Run `uv lock --upgrade-package <package>`. |
| GitHub Actions | Review changed `uses:` references in workflows and action definitions. No lockfile regeneration applies. |

Inspect the final diff against the base. Verify the target versions and platform packages. Investigate unrelated changes and required transitive updates. Flag incompatible or unsafe resolutions.

## Verify impact and source

- Read release notes for every version in the range. Summarize features, fixes, deprecations and breaking changes. Check the latest release and the full dependency chain.
- Trace actual use with `git grep`. If unused, recommend removal and closure. For transitive fixes, prefer updating the parent. Consider an override only when the parent is current.
- Compare the actual source across versions and read the commit list. For actions, verify pinned commits against release tags and check changed inputs and outputs.
- Check advisories, retirement or withdrawal, ownership changes, lookalike names and unexpected dependencies. Inspect unusual network, process, file or secret access, dynamic evaluation, obfuscated code and install hooks.

## Run the project checks

Use the repository's CI, hooks and environment restrictions. Run the relevant build, tests, type checks, lint and format checks after regeneration.

- Hex: fetch dependencies, run `mix compile --warnings-as-errors` and `mix test`. Include Credo, formatting and Dialyzer where applicable.
- pnpm: run `pnpm install --frozen-lockfile` and the affected projects' build, type, lint and test scripts.
- uv: run `uv sync`, `uv run pytest` and the project's lint and type checks.
- Actions: parse the workflow as YAML. Run `actionlint` when available.

## Decide and report

Leave major updates for human review. Skip changes with missing evidence, unexplained differences, unresolved conflicts, relevant breaking changes, failing checks, warnings or supply chain concerns. Explain each concern even if tests passed. Comment only with authorization.

For authorized safe patch or minor updates, commit any regenerated changes and push the reviewed branch with `--force-with-lease`. Verify the remote head and the required checks on that commit. Approve with the reviewed range and rationale. Use `gh pr merge "$n" --squash --match-head-commit "$sha"` with the verified head. Confirm the merge before continuing. Leave branch cleanup to Dependabot and GitHub.

Group results by ecosystem. Give each PR's status, version range and rationale. List skipped PRs last with the specific decision or check that remains.
