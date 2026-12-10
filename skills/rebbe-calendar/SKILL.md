---
name: rebbe-calendar
description: Find which talks Rabbi Menachem Mendel Schneerson, the Lubavitcher Rebbe, gave on a given date, in a given week, or on a Hebrew calendar day (for example Yud Shvat or Yud-Tes Kislev) across the years, through the Rebbe.Chat tools. Use when the user asks what the Rebbe said on a date, a yahrzeit or a festival.
---

# Find talks by date

## Steps

1. **Pick one date form** for `list_events_on`:
   - a civil date (`date`, YYYY-MM-DD) for one day;
   - `week` with a civil date for the week around it;
   - a Hebrew day (`hm` month and `hd` day, with `hy` year when the user names one) for the same day across years.
   Give exactly one form per call.
2. **Read an event:** call `fetch` with `event:<key>` from the result to see its talks and passages. Follow a work with `fetch` on `work:<id>`, a page at a time with `metadata.next_cursor`.
3. **Search within the occasion** when the user asks what was said on a subject that day: call `search` with the subject, then keep the results whose event matches.
4. **Answer** with each talk's date (Hebrew and civil when both are given), its title and its link, and cite each claim with `[P:<passage id>]`.

## Notes

- `list_events_on` returns at most 60 events, newest first. Say so when a list may be cut.
- `list_works` lists only works that are linked; most passages are not yet linked to a work, so an empty list does not mean the archive has nothing for that date.
