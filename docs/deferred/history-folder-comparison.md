# History: folder trees and the comparison down to folders

**Agreed:** 2026-12-14, by the user (plan [010](../plans/010-history/readme.md), "Decisions") · **Due at:** when a user asks
which folder grew, or the 50 MB budget of the app's data is raised

## What is postponed

Part 04 of plan 010. History reads the points only: categories, modules, apps and top-level folders. A comparison of two
dates down to any folder needs the scan's whole tree (a "state") kept for both dates:

- how many states are kept and how they are thinned (plan 010, "Two kinds of memory");
- the merge pass that compares two of them, with the change rolled up to every folder above;
- the screen that opens a folder of the comparison, and says where only the points are left.

## Why

A state of the user's home takes about 6 MB, so the about 18 states of the draft would take about 108 MB, over twice the
budget of the app's data.
