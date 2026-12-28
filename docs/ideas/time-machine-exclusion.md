# Keeping build folders out of Time Machine

**Since:** 2026-12-28

## Problem

Build output changes with every build and can be made again, yet Time Machine may copy it each time: many small files
make a backup slow and fill the backup drive. A user of Bazel 9 with a big C++ project named this, not the disk space,
as their problem, and said that excluding the folder by hand did not help. Cleaning does not solve it: the next build
brings the files back.

The same user later (2026-12-28) named `~/Library` as the place with the most junk, and why excluding is hard: Time
Machine's settings let you exclude a folder, but `~/Library` and folders whose name starts with a dot are not shown there
by default.

## Direction

- Fresher already knows the projects' build and dependency folders (the stale-projects module): Suggestions could show
  which of them Time Machine backs up, with their size and the steps to exclude them.
- Advice only: the app changes no Time Machine setting. An action would need a design of its own, as in
  [Keeping build folders out of Spotlight](./spotlight-exclusion.md); the two may be one suggestion.

Open questions:

- How to read whether a folder is excluded: `tmutil isexcluded` asks for Full Disk Access.
- `tmutil` reported `~/Library/Caches` as excluded on the developer's Mac (2026-12-28), and Bazel 9 writes there by
  default. Why is that user's output backed up: another output root, or an exclusion that does not hold?
- Which kind of exclusion to advise: by its manual, `tmutil addexclusion` marks the folder itself by default, so a folder
  deleted and made again by a clean build should lose the mark (not tested; it may be why excluding by hand did not
  help); with `-p` the path is excluded, whatever is there.
- An excluded folder is not in the backup: the advice must say so, and name only what can be made again.
