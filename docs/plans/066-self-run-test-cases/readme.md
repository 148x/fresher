# The test cases by hand, run by a command

**Status:** ✅ approved · **Version:** 0.6.0 · **Date:** 2026-12-27 · **Modules:** sandbox, testing, app, app/tauri, app/ui, scripts, fixtures, docs

Approved as a draft in one file. `00-design.md` and the steps are written from it when the work starts, after 0.5.0 is out.

## Intent

The user, 2026-12-27 (translated), after skipping the deletion cases of 0.5.0 because they had been walked before: "can
we make some script so that you can run this kind of thing yourself?", then: "let's do it for the next version: make a
plan so that you can go through all these cases yourself."

Before a release the [test cases](../../test-cases/README.md) ask a person for the same presses again and again, so they
get skipped. The agent must be able to run them on the real app, and the person keeps only what needs a person.

## Goals

1. `npm run walk -- <case|file|all>` runs cases in the real development build on a sandbox: it presses what the case says
   and checks the screen, the files on disk, the sandbox's Trash and the run's record of events.
2. The result is a table, a line per case: passed, failed at step N with the reason, or not run. The exit code is 0 only
   when every case asked for ran and passed.
3. Every case says who runs it: the walk, a command or a person, with the reason. A guard keeps that true.
4. The person's part of a release is one short list.

## Non-goals

- Pressing anything in System Settings, Finder or another app: macOS keeps the access switches for a person.
- A run in CI: it needs a real window. The walk runs on the developer's Mac, before a release.
- Replacing the autotests. What a unit, core or browser test can hold goes there first; the walk holds what only the
  whole app shows.

## Who runs what

All 95 cases of today, read one by one:

| Who                          | Cases | Which                                                                                                                                                       |
| ---------------------------- | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The walk, in a sandbox       | 65    | SC but SC-08; LO; HL; LF but LF-05; OA-01, 03; AA but AA-04; MP-01 to 03; EV-01 to 04; FR-06; UP-01, 03, 05; SP-01, 02; SU-01 to 03, 07; GR-01 to 04; HI-01 to 04, 06, 07; DB-01; DG-01 to 05 |
| A command, no window         | 2     | SR-02 (the signer and the notarization), UP-04 (the website's version and date)                                                                              |
| A real Mac, facts by command | 11    | LF-05, OA-02, AA-04, MP-04, SP-03, SP-04, SU-05, GR-05, HI-05, HI-08, DB-02                                                                                    |
| A person                     | 16    | SC-08 (Finder's Put Back); EV-05, 06; FR-01 to 05; SR-01, 03, 04; UP-02; SU-04 (a real runtime); SU-06, DB-03 (the access switch); DG-06 (the ways to quit)     |
| Closed                       | 1     | DB-04                                                                                                                                                       |

A few of the 65 keep a small part for a person, named in the case: the real ⌘Q key (SC-10), the system's save dialog
(DG-03), the Finder window that Show in Finder opens (LF-02, LF-04, LO-03; the walk checks that the right path was asked
for). LO-01 and LO-02 run on a real Mac today and need a sandbox world of their own.

## Design

It grows from what exists: the demo player of plan [038](../038-demo-recordings/readme.md) already starts the app on a new
sandbox, finds an element by its role and name, presses it and reports the step that failed.

### 1. A walk

`fixtures/walks/<file>.toml`, one per file of `docs/test-cases/`, holds `[[case]]` entries: the case's id, its sandbox
and its steps. Cases that follow each other in one window, as GR-01 to GR-04 do, share a sandbox and name the case they
follow; asked for alone, the earlier ones run first.

The demo's steps (`click`, `hover`, `scroll`, `wait`) stay as they are. New ones, a closed list:

| Step      | What it does                                                                                                      |
| --------- | ----------------------------------------------------------------------------------------------------------------- |
| `see`     | A target is there, or is not; is ticked, disabled, open; holds a text; a list has these rows in this order         |
| `disk`    | A path of the sandbox is there, is gone, is empty, holds N files, or has the same bytes as before the case          |
| `trash`   | The same, for the sandbox's own Trash                                                                              |
| `event`   | The run's record holds this outcome: an item moved, skipped with its reason, put back                              |
| `change`  | Something happens outside the app: a file is written, held open by another process, or let go                       |
| `press`   | A key: Tab, Enter, the arrows, Escape                                                                              |
| `window`  | The window gets another size, for "no number is cut"                                                               |
| `restart` | The app quits, or is killed, and starts again on the same sandbox                                                  |

A text in a step is traced to the dictionaries, as the demo's targets are, so a reworded text fails a unit test and not
the walk before a release.

### 2. What every walk watches

The two defects found by the user on 2026-12-27 were in no case: a scan's bar that fell from 8 % to 0, and a screen left
empty while a scan ran. So these hold at every moment of every walk, and a break fails the case that was running:

- a progress bar never goes back during one scan or one cleanup;
- the content of a screen is never empty for longer than a second;
- no text is a raw key, `undefined` or `NaN`, and no size or date is cut;
- no error toast that the case did not ask for;
- no path of the real home and no path of the sandbox on the page.

A new kind of defect a person finds becomes a line here when it can be said as a rule.

### 3. Safety

The walk presses real buttons of an app that deletes files, so it is held in more places than one:

- it runs only in a debug build, only on a sandbox that the runner has just made in a new folder under `/private/tmp`, and
  the app refuses to start a walk without the sandbox's marker;
- items go to the sandbox's own Trash, never to the system's;
- a permanent delete is refused by the player, as in a demo, unless the case says `permanent = true` (SC-05, 10, 13, 14);
  the cleaner's own sandbox boundary holds under it either way;
- `disk` and `change` take paths relative to the sandbox and refuse `..`, absolute paths and links that lead out;
- nothing is removed by the runner: old sandboxes stay until macOS clears `/private/tmp`, as the demo's do;
- before and after a run the runner lists the names at the top of the real home; a difference is reported.

### 4. The runner and its result

`scripts/walk.ts` makes the sandbox, starts the app, follows `restart`, reads the result and prints the table. A failure
keeps the page's text, the step and the run's record in `NO_COMMIT/walks/<time>/`, and a picture of the window when the
terminal has the Screen Recording permission; without it the walk runs all the same and says there is no picture.

`npm run walk -- all --write X.Y.Z` writes 🤖 into the version's column of `docs/test-cases/README.md` for each case that
passed: a mark of its own, so a person's ✔️ and the walk's are never mixed up.

### 5. A real Mac

`npm run walk:facts` starts no scan and reads no disk by itself beyond Fresher's own data: the user presses Scan once, as
rule 10 asks. Then it prints what the person has to judge, worked out apart from the app: what grew and by how much, which
findings History must show, and for each offered folder the size `du` gives beside Fresher's. On 2026-12-27 the agent did
this by hand for GR-05, HI-05 and HI-08, and the person only compared.

### 6. The guard

Each case's heading in `docs/test-cases/` gets a line, "Run by: the walk", "a command" or "a person, because …". A script in
pre-push fails when a case has no such line, when a case of the walk has no steps, or when steps name no case.

## The plans inside, in order

1. **The steps and their checks**: the format, `see`, `disk`, `trash`, `event`, the safety of section 3, the runner. Proven
   on SC-01, SC-03, SC-04.
2. **Deletion**: the rest of SC, with `change`, `restart` and the permanent delete. The first useful release of the command:
   the deletion cases are the ones [`release.md`](../../release.md) asks for every time.
3. **What every walk watches** (section 2). Proven by putting both defects of 2026-12-27 back in and seeing the walk fail.
4. **The other sandboxes**: GR, HI, SU; then LF, HL, EV; then AA, SP, MP, DB, OA, LO, UP, FR-06, DG.
5. **The finish**: `--write`, `walk:facts`, the two commands, the guard, the texts of the test cases, `testing.md`, and step
   5 of `release.md`: the walk runs every case it can at every release, and the person gets the short list.

Each part is of use alone: the work can stop after 2 and the deletion cases stay covered.

## How it is proven

- Every kind of check has a test that sees it fail: a walk that cannot fail proves nothing.
- Three full runs in a row with the same result before the finish. A case that changes its answer is fixed or goes back to a
  person; it is not run again until it passes.
- The user walks five cases of their choice by hand and compares them with the walk's answers.

## Risks

- **A walk that presses by script is not a hand.** It does not feel a jump, a delay or an ugly screen. The person still looks
  at every new screen once, in its plan's walk.
- **The window must be seen**: macOS slows a covered window down, and the app runs once at a time. The Mac is not to be used
  for other development runs of Fresher meanwhile.
- **Upkeep**: 65 cases are code to look after. That is why the format is a closed list, the texts are traced, and a case a
  browser test already holds in full is pointed to, not written twice.

## Open questions

None.

## Decisions

- 2026-12-27, the user: the plan is approved as written, for the version after 0.5.0.

## Agent's calls (to check)

1. The walk uses the app's own player, not a tool that drives the Mac's mouse: it needs no permission and leaves the mouse
   free.
2. The sandbox's own Trash, never the system's. The system's Trash stays with SC-08, by a person, when the code that moves
   items has changed.
3. A walk may delete permanently, inside its sandbox only and only where the case says so.
4. 🤖 as a mark apart from ✔️.
5. A real scan is still started by the user, once.
6. The deletion part first, the other sandboxes after it.
7. Not in CI.
