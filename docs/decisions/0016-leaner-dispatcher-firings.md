# 0016. Leaner dispatcher firings

- **Date:** 2026-12-21
- **Status:** Accepted

## Context
With untimed levels repeating (0015), the dispatcher fires twice a day indefinitely. The 11 Dec dispatcher went from 88k tokens at setup to 594k after 21 firings (about 24k per firing) and cost $92.66 in 10 days, more than twice what the runs it started cost. Runs flagged it in the inbox from 12 Dec, but nobody saw the flag for 9 days. Its log showed where the growth came from: every run sent a "done" message back to it, so each firing was two turns; it listed 10 sessions on every firing; and each archive call returned a full session record.

## Decision
- The dispatcher lists 3 sessions on run firings and archives only on the weekly source report firing.
- Runs and source reports report in their own session and don't message the dispatcher. If a message arrives anyway, the dispatcher replies with one word and calls no tools.
- Runs post the rotation alert to `#rescon-staff` as well as the inbox: once when the dispatcher passes 200k, and again for each further 100k.

## Alternatives considered
- Rotate more often by hand, twice a week at the old growth rate: depends on someone noticing, which failed this month.
- Remove the dispatcher: sessions started directly by a scheduled task have had no repository. Worth testing later whether such a session can attach the repository itself; not assumed here.

## Consequences
Finished run sessions stay unarchived for up to a week (about 14 at RESCON 4). Each firing should add well under 10k tokens, so rotation drops to roughly every week or two at RESCON 4. Maintainers get a Discord alert instead of having to find an inbox line.
