---
name: file-organizer
description: Inspect folders, identify duplicates, plan a structure and organize files with approval.
---

# Organize files

## Inspect the requested scope

Confirm the target directory, goal, exclusions and depth of cleanup if unclear. Limit inspection to the requested locations. Preserve sensitive files and active projects.

Use an absolute path for `target`. These macOS commands show the directory, a sample of file types and the largest immediate entries.

```bash
ls -la "$target"
find "$target" -type f -exec file {} + | sed -n '1,20p'
find "$target" -mindepth 1 -maxdepth 1 -exec du -sk {} + | sort -nr | sed -n '1,20p'
```

Use the output for inspection only. Use `find -print0` or Python paths with `uv run` for operations on filenames. Do not follow symbolic links outside the selected directory.

Summarize file and folder counts, types, sizes, dates and organization problems. Respect existing conventions. Separate active projects from archives and work files from personal files. Use capture dates for photos when available. Use modification dates as a fallback.

## Check duplicates on request

Group candidates by size. Compare file contents before calling them duplicates. Distinguish hard links from independent copies. Show every path, size and modification date. Recommend a copy to keep and explain why.

## Plan and execute

1. Show the proposed folders, moves, renames, archive candidates and possible deletions. Identify files that need a decision.
2. Get approval for the plan before changing files. Always obtain explicit confirmation for deletions.
3. Preserve modification dates and log each original and final path for reversal. Never overwrite a collision. Pause for a decision if the destination or ownership is unclear.
4. Verify each move against the log. Report completed changes, skipped files, errors and measured space savings.

Prefer descriptive names. Use `YYYY-MM-DD` when a date helps sorting. Archive uncertain files with approval. Include maintenance steps or targeted commands when useful.
