# 0015. Untimed levels repeat at their default interval

- **Date:** 2026-12-06
- **Status:** Accepted

## Context
An untimed `RESCON n` did one run and stopped; repeated runs only happened inside a timed window. The maintainer expected RESCON 4 to keep running every 12h. After a 7-day window ended on 29 Nov, the bulletin went a full week without an update, which is the wrong default for a news product. Separately, the first dispatcher session grew to 542k tokens and cost about $2.50 per firing by 26 Nov, more than the runs it started, because each firing adds ~40k tokens and the prompt cache expires between firings.

## Decision
- An untimed level 1–4 runs now and then repeats at its default interval (or `every I`) until the maintainer changes it. RESCON 5 means no scheduled runs.
- It is scheduled as one recurring task, `RESCON recurring run`, which a maintainer session creates or replaces on every untimed level change. Runs still never touch scheduled tasks; decision 0014's reason for one-shots was expiry, and untimed levels don't expire.
- Timed windows keep their one-shot firings. The recurring task stays underneath; while a window is active the dispatcher reads `data/state/rescon.json` and skips the recurring firing instead of starting a run.
- The dispatcher is rotated at ~200k tokens instead of ~300k. Runs check the dispatcher's size (it is their parent session) and raise an inbox item when it crosses 200k.

## Alternatives considered
- Keep untimed = one run, and renew long timed windows: the bulletin silently goes stale whenever a renewal is missed.
- Let the recurring task fire during windows and have the run stop early: a whole run session per skipped firing (~$0.80) instead of one line in the dispatcher.
- Pause or disable the recurring task during windows: needs a session at expiry to re-enable it, and runs can't change tasks.

## Consequences
Steady-state cost at RESCON 4 is two runs a day (~$3.40/day at recent averages) plus the dispatcher's cost per firing, which grows until rotation. Indefinite schedules make dispatcher rotation routine, roughly weekly at RESCON 4 and more often at higher levels. During a timed window the dispatcher reads one extra small file per firing.
