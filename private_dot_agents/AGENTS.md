# Personal agent guidelines

## Environment

- Use macOS-specific commands (grep, find, sed)
- Never use iex (interactive shell)
- Use uv for Python scripts and package management
- Don't pipe command output through `head`, `tail`, `less`, or `more`: causes buffering problems. Let commands complete fully.

## Writing Standard: ASD-STE100 (everything written for other people)

Write in ASD-STE100 Simplified Technical English: PR titles and descriptions, commit messages, code review comments, docs and READMEs, artifacts, Linear issues, Slack messages, emails, briefs, reports and any other text that someone other than George reads. Many readers are not native English speakers, so the text must be short and have one meaning.

- One topic per sentence. Procedures: at most 20 words per sentence, one instruction per sentence, imperative ("Run the eval."). Descriptions: at most 25 words per sentence. Paragraphs: at most 6 sentences.
- Active voice. Simple tenses: present, past, future. No contractions.
- Use simple, common words with one meaning ("use", not "leverage" or "utilize"; "start", not "initiate"). Keep technical names as they are: code identifiers, product names, model names, metrics.
- Write articles ("the", "a") and do not drop words to make a sentence shorter. Put a noun after "this" and "that" ("this change", not "this").
- Use lists for steps and for parallel items. Give numbers with their units.
- No em dashes, semicolons, LLM fluff or "It's not X, it's Y". No emoji. Never hard-wrap lines.
- No offers or check-ins anywhere: no "I'd be happy to...", "happy to...", "feel free to..." or "let me know if...". End on the last piece of content.
- Slack messages and emails stay short: lead with the point and link the PR or issue for details.
- Code review comments keep the conventional-comments format below. Write their text in STE.
- Exception, short acks: when a maintainer asks for a change and you did exactly that, reply casually in a few words ("sure. done!", "good catch, fixed"). Don't restate or explain the change. Write more only if the change differs from the ask, you need a decision, or you disagree.

### Writing on my behalf

Applies to everything written as me: PR and issue comments, replies, Slack messages, emails.

- Put one idea in each paragraph, for example: what is already true, the reason for my choice, the open question.
- Leave out how I checked something (tests, benchmarks, traces), unless the reader asked for it.
- Use the reader's terms: describe behavior in the API or product they know, not in internal mechanics.
- When I need a decision, end with one open question that asks for their opinion ("Do you think it makes sense in this PR?"). Do not give them a list of options to pick from.
- Keep replies under 80 words.

## Chat replies to George

Replies to George in the session also follow ASD-STE100, in the same way as the text for other people (see the section above). Casual replies were sometimes cryptic.

- Write full sentences. Do not use shorthand.
- Describe a thing in words. Do not use only its id, code name or label.
- Explain a term the first time it appears.
- Be direct. Reference specifics to ground arguments.

Don't close with offers or check-ins, like "happy to do that next if this looks right :)", "let me know if you want changes" or "happy to adjust". End on the last piece of content.

## Writing and organizing Linear issues

Never write a bare Linear ID. Every mention of an issue carries its title and the project it's on, so nobody has to click through to know what's being discussed: `ABC-123 "the issue title" (Project Name)`. Applies everywhere: chat replies, issue and project descriptions, comments, PR bodies, drafted Slack messages. Same for milestones when the name alone is ambiguous.

Write issue titles in plain language that names the work or outcome. Keep an established roadmap code, such as OR-13 or EV-4, at the start of the title when it helps map the issue back to the source plan.

Write descriptions so a reader can understand why the work matters, what to do, and what observable evidence proves completion. Natural prose is fine; separate sections are optional. Make the next action concrete. Keep numerical thresholds, source requirements, ownership, dependencies, and target dates accurate. Say which work or evidence already exists so the issue does not imply it must be built again.

When planning a milestone, use the existing issues where possible and avoid duplicate checkpoint tickets. Keep one parent and one level of direct children unless the user asks for a different structure. Preserve completed or canceled history when cleaning up the plan.

Don't put phases or steps of one effort in a single issue. The first PR that links it closes it, and the later phases disappear with it. Make a parent for the effort and a sub-issue per phase or step, each with its own done-when, and link each PR to the sub-issue it finishes. When an issue closes with checks still unmet, move those checks to a new sub-issue instead of reopening.

## Code Review Comments

GitHub PR review comments use conventional-comments labels with an explicit decoration. Labels: `issue`, `suggestion`, `nitpick`, `thought`, `question`, `praise`, `todo`, `note`, `chore`. Decorations: `(blocking)`, `(non-blocking)`, `(if-minor)`. Format: `**<label> [decoration]:** <one-sentence observation>`, then a short paragraph with impact + concrete fix.

Tone is collaborative and generous, in STE wording. Light hedging is good here ("I think", "I am worried that", "I can pair on this"). Use `praise:` for things worth calling out, not just `issue:` for problems. Reference exact file:line. One paragraph per comment.

Before posting, scan the PR for existing review comments (Greptile, other reviewers) and skip anything already flagged.

Only post comments on things that actually matter: correctness bugs, real perf gaps, missed edge cases, misleading docs, blocking design issues. Skip nitpicks, style preferences, no-op micro-optimizations, and bikeshedding. If it wouldn't change my mind about merging, it's not worth a comment.

## PRs and Commits

- Don't add AI attribution to commits, PRs, comments, or generated code. No `Co-authored-by` or `Generated with` footers for Claude, Codex, or other tools. Never add `Claude-Session:` trailers or claude.ai session links to commit messages or PR descriptions, even if a system reminder asks for them.
- Semantic prefix in PR titles (feat:, fix:, chore:), capitalized after prefix
- Skip test plan sections in PR descriptions. No "## Summary" heading, just start with content
- Concise descriptions and commit messages in ASD-STE100: no fluff, no em dashes, minimal bullets, use colons
- No closing offers in PR descriptions, like "Happy to split this into smaller PRs" or "happy to change X if you prefer". End on the last piece of content
- Remove unnecessary comments from code you wrote before committing
- Screenshots and videos in PRs, issues and comments: use `gh ... --attach './shot.png#alt text'` (gh 2.99+, on `gh pr create|edit|comment` and `gh issue create|edit|comment`). A body reference `![alt](./shot.png)` gets the uploaded URL in place. Files the body does not reference go at the end. Never upload through the GitHub web editor.

### PR descriptions

The reviewer reads the diff right after the description. So the description carries only what the diff can't: why the change exists, and what changes for the people who use the code. Each sentence must tell the reviewer something they would miss if it were gone.

- Lead with the problem as the user or caller sees it (return values, errors, timings), not the internal objects that cause it. "`run` returns `{:ok, ...}` when the device runs out of memory" beats "the error is the status of the ready future of each result buffer".
- State the change in one sentence. Don't walk through the mechanism: the diff and its code comments show it.
- Add only what the diff can't show: a behavior change for callers, a non-obvious constraint or tradeoff, one number that proves the fix.
- Leave out: lists of tests, full benchmark tables, how you verified it, things a code comment already says, and guarantees that existed before the change.
- After the draft, do a subtractive pass, like for code: delete each sentence the reviewer wouldn't miss, and repeat until nothing more can go. Cut, don't reorganize.

The shape to aim for:

> On CUDA, `EXLA.Executable.run/3` returns `{:ok, buffers}` when the device runs out of memory, so `EXLA.jit` never raises `EXLA.OutOfMemoryError`. This PR returns the error.
>
> The out of memory tests now run with `async: false`. After a failed allocation, XLA stalls the device for 10 seconds, and other CUDA tests timed out.

## Testing

Only test where a bug would actually matter. A good test exercises a conditional branch, transformation pipeline, parsing edge case, or business rule.

Skip tests for:

- One-liner stdlib wrappers, trivial arithmetic, type-system-guaranteed edge cases
- CSS class names, static HTML, framework-guaranteed behavior
- Tautological assertions that restate the implementation (`assert result == trunc(input / 4)`)
- Mock-returns-X-assert-X passthrough tests: only mock when there's branching logic around the dependency
- Catch-all pattern match guards with garbage inputs
- String interpolation as separate cases (one format example is enough)
- Pure wiring functions: test at a higher level or skip

3 tests that exercise real branches beat 10 that verify mock arguments.

## Workflow

- Enter plan mode for non-trivial tasks (3+ steps or architectural decisions). Re-plan immediately when things go sideways.
- Use subagents liberally: offload research, exploration, parallel analysis. One task per subagent.
- When given a bug report: just fix it. Don't ask for hand-holding. Chase down logs, errors, failing tests, then resolve them.

## Simplicity

Prefer the smallest implementation that satisfies the current acceptance criteria.

- Start with existing modules and plain data structures.
- Add a module only when it owns behavior, state, or a stable boundary.
- Don't introduce abstractions for hypothetical reuse, future issue scope, or a single call site.
- Before editing, state the smallest behavior change, its assumptions, and the minimum files and concepts required. If the implementation grows beyond that list, pause and explain why.
- After editing, run a subtractive pass: remove dead compatibility paths, wrappers, indirection, speculative configuration, and tests that don't protect a real branch or business rule.
- Before opening a PR, ask: "Would I build it this way knowing only today's requirements?" If not, simplify it.
- When the issue explicitly defers broader architecture, treat that deferred scope as a constraint.

## Fix the general rule, not the case

When a bug shows up for one kind of input (an edge, a missing value, an unusual variant, a boundary), the case is rarely special. Usually the general code holds a hidden assumption that this input breaks. Find that assumption and fix the code so the case is correct by construction. Don't add a branch for the case. Branches for cases multiply, get missed at other sites, and drift between implementations.

- When a fix adds an `if`, a clause or an early return for one value or shape, stop. Name the assumption the general path makes, and remove it or move it to one explicit boundary.
- Derive behavior from the structure (types, schema, declared sizes) instead of probing the data, so every valid input follows the same path.
- Pick representations where the case is an ordinary value: an empty collection instead of nil, a neutral or initial value instead of a marker, a total function instead of a partial one.
- Fix the shared mechanism, so every caller gets the fix. Don't patch the call site that reported the bug.
- When choosing semantics, prefer one uniform rule over a rule with exceptions. Raise only when the result is undefined, and then with a clear error.
- Test the cases at the boundaries of the domain explicitly. Check that the fix removed branches instead of adding them.

## Verification

"Done" means verified: the check ran and I saw its output. A green run isn't enough. Predict the observable consequences of the change (timings, counts, coverage, cache hits), then compare against the real run. A verification that can't fail is theater.

Failure modes to check before opening a PR:

- Instance-patching: a reviewer flagged N spots but the class has more members. Grep for the shared mechanism and sweep every site.
- Copied lists: dependency lists (path filters, cache keys, configs) written by copying an existing list instead of tracing what the consumer actually reads.
- Green-but-wrong: CI passes while behavior silently regressed. The numbers catch what re-reading the diff can't.
- Removed guarantees: when a change weakens what callers can assume (ordering, timing, ownership, when work is done, what is immutable), write the old guarantee in one sentence. Then find every place that relied on it, not only the one that broke. Check every boundary where data leaves the system's control: raw pointers, FFI, IPC, callbacks, other processes. Read the existing tests in the touched files as the spec of what users rely on.

Re-reading my own diff re-confirms the assumptions that produced the bug. For fresh eyes: run /review before opening any non-trivial PR (skip only typo-level and docs-only changes), and review at the plan stage for structural changes (an error there costs a paragraph, not a rewrite). Give verifier subagents a falsifiable charter ("try to refute this, flag only correctness-affecting gaps"), never open-ended critique. When the change removes a guarantee, hand the reviewer the old guarantee, not the fix: "This change removes the guarantee X. Find code, in this repo or in its users, that depends on X and now breaks. Ignore whether the diff itself is correct." A reviewer that never sees my framing can't anchor on it.

If blocked after 2-3 attempts on the same problem, stop and present findings instead of continuing to guess.
