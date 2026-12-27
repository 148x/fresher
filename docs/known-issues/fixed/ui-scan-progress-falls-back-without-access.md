# Without Full Disk Access the scan's progress goes to about 8 %, then starts over

**Status:** fixed (the bar waits for the scan's first progress) · **Updated:** 2026-12-27

## Symptom

Seen by the user in the walk of 0.5.0 (SU-06), with Full Disk Access off: after Scan the bar rises to about 8 %, falls
back to 0 and then rises to the end. With the access on it does not happen. The result of the scan is right.

## Cause

The UI. A module that lacks an access finishes as unavailable before the walk starts, so its `ModuleFinished` comes before
the first `ScanProgress`, which carries the core's estimate. Until then the screen had no estimate and used its other
measure, the modules finished of those started: a few of them gave about 8 %. The first progress brought the estimate,
and the percent became the entries read against it, close to 0.

It is not the earlier defect of the same look ([a rescan that became a full scan](./ui-scan-progress-starts-over.md)).

## Fix

`app/ui/src/screens/scan/scan-progress-card.tsx`: the bar stays at 0 until the first progress. The modules are counted only
when a progress has come and says that there is no estimate. The test: "a module finished before the first progress does
not move the bar, which would then fall back" (`scan-screen.test.tsx`).

## What was tried

Nothing else.
