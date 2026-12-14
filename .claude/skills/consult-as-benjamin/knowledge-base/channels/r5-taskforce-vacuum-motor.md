# #r5-taskforce-vacuum-motor
**Slack channel ID:** C0C8LEW0WP5
**Purpose:** Task force on R5 vacuum-motor failures in the field: SOP for "Vacuum Motor Not working", error definitions and software thresholds.

**Added 2026-12-14.** New channel, not in the original seed.

## Decisions & Reasoning (Benjamin)

- **[2026-10-13] Posted the working SOP and asked software for the detection logic behind each error.** Linked the Notion SOP "Vacuum Motor Not working" ("will add more info as we go along"), then: "Will need help from software side to see what exactly triggers each of these errors. e.g. what are the thresholds set, what value is being read to trigger the thresholds, and if there is any timeouts."
- **[2026-10-15] Pressed for the failure signal in its simplest form:** "how about fuse error and stall error?" then "So binary, have FG or no FG?"

## Notable Exchanges
- The questions go to thresholds, read values and timeouts before any hardware theory, the same order as in the R5 returned-motor work (`r5-mech-architecture.md`, `r5-trials-support.md`).

## Recurring Themes / Principles Observed
- Wants each error defined by the exact signal and threshold that raises it.

## Referenced Files (not content-readable)
- Notion "Vacuum Motor Not working" SOP (linked 2026-10-13), not opened.

## Coverage note
**Thin.** Built 2026-12-14 from his 4 messages (2026-10-13 → 10-15); surrounding threads not read.
