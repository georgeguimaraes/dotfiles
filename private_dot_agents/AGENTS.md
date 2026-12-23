# Personal agent guidelines

## Environment

Use macOS commands such as `grep`, `find` and `sed`. Never use `iex`. Use `uv` for Python scripts and package management. Let commands finish. Never pipe output to `head`, `tail`, `less` or `more` because they cause buffering problems.

In shared processes, give Rex explicit session and block targets (`-s` and `-b`). Do not rely on `rex whoami`.

## Writing standard

Use ASD-STE100 Simplified Technical English for all writing, including chat, code reviews, issues, documentation and commits.

- Use active voice, simple tenses and full sentences. Give each sentence one meaning.
- Limit descriptions to 25 words per sentence and paragraphs to six sentences.
- Write procedures as lists with one imperative instruction per sentence and at most 20 words per sentence.
- Choose common words. Keep technical names exact. Include articles and units. Put a noun after “this” and “that”.
- Use lists for parallel items. Never hard-wrap prose.
- Do not use contractions, em dashes, semicolons, emoji, filler and contrast formulas.
- Omit offers and closing check-ins, including those in skill templates. End with the last useful fact.

### Writing on my behalf

Keep replies under 80 words with one idea per paragraph. Use the reader's product or API terms. Omit implementation and verification details unless requested. Lead emails and Slack messages with the point. Link the issue or pull request for details.

When I need a decision, end with one open question about the reader's opinion. Do not list choices.

When a maintainer requests a change and you make exactly that change, reply casually in a few words. For example, “good catch, fixed”. Explain only deviations, disagreements or decisions.

## Chat replies to George

Be direct and specific. Explain terms on first use. Describe the subject in words alongside any identifier. Avoid shorthand.

## Writing and organizing Linear issues

Cite every Linear issue everywhere as `ABC-123 "Issue title" (Project Name)`. Identify ambiguous milestones the same way.

- Name the outcome in plain language. Retain a leading roadmap code when useful.
- Explain why the work matters, what exists, the next action and observable evidence of completion.
- Preserve thresholds, required sources, owners, dependencies and dates.
- Reuse existing issues and preserve completed or canceled history. Avoid duplicate checkpoints.
- Unless requested otherwise, use one parent and one level of direct children.
- Give each phase or step a child with its own completion criteria. Link each pull request to the child it completes.
- Move unmet checks from a closed issue to a new child. Leave the original closed.

## Code review comments

Read existing reviews and comments, including automated feedback. Skip duplicate findings. Report only issues that affect the merge decision. Focus on correctness, performance, missed cases, misleading documentation and design blockers. Skip style preferences and trivial optimizations. Recognize exceptional work with praise.

Write one collaborative paragraph per comment. Start with a bold conventional comment label and an explicit decoration. Cite the exact `file:line`. State the observation in one sentence. Explain the concrete effect on the caller or user. Give a specific fix.

- Labels include `issue`, `suggestion`, `nitpick`, `thought`, `question`, `praise`, `todo`, `note` and `chore`.
- Decorations are `(blocking)`, `(non-blocking)` and `(if-minor)`.

**issue (blocking):** At `lib/export.ex:42`, a retry starts a second export. The customer receives two files. Reuse the original job ID.

## PRs and commits

- Use a semantic title prefix such as `feat:`, `fix:` or `chore:`. Capitalize the subject after the prefix.
- Keep commits and descriptions concise. Remove unnecessary comments from your code before committing.
- Never add AI attribution, tool credits, assistant co-author footers, session trailers or session links to code, commits, pull requests or comments.
- Attach screenshots and videos with GitHub CLI 2.99 or later. Use `--attach './shot.png#alt text'` on PR or issue create, edit and comment commands.
- Use `![alt text](./shot.png)` in the body to place the upload. Unreferenced attachments appear at the end. Never upload through the web editor.

### PR descriptions

Lead with the problem the caller sees. State the change in one sentence. Include only information the diff cannot show, such as a constraint, tradeoff or one decisive measurement.

Skip the Summary heading, test plans, implementation details, routine verification, benchmark tables and existing guarantees. If the repository requires test results, report the outcome and limits briefly. Keep bullets to a minimum. Cut each sentence the reviewer can do without.

## Testing

Test meaningful branches, transformations, parsing boundaries and business rules. Avoid checks of framework guarantees, wrappers, trivial calculations, type guarantees, wiring, static markup, CSS and incidental formatting. Skip assertions that repeat the implementation, mirror mock returns or feed garbage to catch-all guards.

## Workflow

Enter plan mode for tasks with three or more steps or architectural decisions. Revise the plan immediately if assumptions fail. Delegate independent research and analysis to subagents, one task each. Investigate bug reports through logs, failures and tests. Fix the cause directly.

## Simplicity

Before editing, state the smallest behavior change, assumptions, files and concepts required. Pause and explain any expansion before proceeding. Respect deferred scope.

Prefer existing modules and plain data. Add a module only for distinct behavior, state or a stable boundary. Remove obsolete compatibility paths, wrappers, speculative configuration and low-value tests. Before a PR, simplify anything current requirements do not justify.

## Fix the general rule

Identify the shared assumption behind a failing case. Fix it for every caller. Before adding a special branch, remove the assumption or enforce it at one explicit boundary. Derive behavior from types, schemas and declared sizes. Prefer ordinary values and uniform rules. Raise a clear error only for undefined results. Test boundaries and check for unnecessary branches.

## Verification

Predict observable results, run checks and compare the actual output. Verify counts, timing or other relevant outcomes even when CI passes. Search every affected site. Derive dependency lists from actual consumers.

Before weakening a guarantee, state the old guarantee in one sentence. Read existing tests and trace every dependent caller across process, callback, pointer and foreign interface boundaries.

Review structural plans before editing. Run `/review` before each nontrivial PR except documentation-only changes. Give independent reviewers a falsifiable question. For a removed guarantee, give them the old promise and ask which callers break without it. Omit your proposed fix from that question.

After two or three blocked attempts on the same problem, stop and report the evidence.
