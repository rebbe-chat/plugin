---
name: rebbe-letters
description: Find, list and read letters of Rabbi Menachem Mendel Schneerson, the Lubavitcher Rebbe, in Igros Kodesh by subject, volume, letter number or date range, through the Rebbe.Chat tools. Use when the user asks for a letter, the letters of a volume, or what the Rebbe wrote in a letter about something.
---

# Read the letters of Igros Kodesh

## Steps

1. **By subject:** call `search_igros` with the subject. Narrow it with a volume or a date range when the user gives one.
2. **By volume or number:** call `list_igros_volumes` to see the volumes and their letter-number ranges, then `list_igros_letters` for one volume (a page at a time, `limit` up to 100). Each row has a letter id.
3. **Read a letter:** call `fetch` with `letter:<id>`. It returns an excerpt of each passage with the letter's link, not the whole letter; a long letter comes a page at a time: pass `metadata.next_cursor` back as `cursor` until there is none. Never reconstruct the rest of a letter: give the link.
4. **Answer** in the language of the question. Give the volume and letter number, the date the letter carries, and the link the tool returned. Cite each claim with `[P:<passage id>]` when a search result gave one. Keep quotes in the original Hebrew or Yiddish with a translation in brackets.

## Notes

- A letter's recipient and date are what the letter carries. When a field is empty, say it is not given rather than guessing.
- Use only ids and links a tool returned in this conversation.
