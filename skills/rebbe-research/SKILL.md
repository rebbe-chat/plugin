---
name: rebbe-research
description: Answer a question about the teachings of Rabbi Menachem Mendel Schneerson, the Lubavitcher Rebbe, a concept of Chassidus, or what the Rebbe said on a subject, from the Rebbe.Chat archive of talks and letters, with a citation for every claim. Use when the user asks what the Rebbe said, taught or wrote about something, in English, Hebrew or Yiddish.
---

# Research a question in the Rebbe's talks and letters

The Rebbe.Chat tools read a fixed archive: the Rebbe's talks (sichos and maamarim) and the letters of Igros Kodesh, in Hebrew and Yiddish, with English glosses. Every tool only reads. Answer only from what the tools return; the archive is the source, not the model's memory.

## Steps

1. **Search both corpora.** Call `search` (talks) and `search_igros` (letters) with the user's question. Search in the language the question was asked in, and also in Hebrew when the question is in English, because most source text is Hebrew or Yiddish. Use `k` of 8 to 12.
2. **Read before quoting.** Call `fetch` with the id a result gives (`passage:<id>`, `letter:<id>`, `work:<id>`, `event:<key>`), written kind first as the result writes it. The tools return excerpts of at most 40 words with a link, never a whole text: state only what the excerpt supports, never fill in the rest from memory, and send the user to the link to read the whole.
3. **Widen when a result is thin.**
   - A word or idea of Chassidus (bittul, dira betachtonim, ahavas Yisroel): call `explain_concept`. Its passages come from Sefer HaErachim, a secondary source; say so and never present them as the Rebbe's own words.
   - The same talk in another edition or language: call `get_parallels` with the passage id.
   - A topic slug from a result: call `explore_topic`. Its orientation text is machine-written navigation, not a source.
4. **Answer.**
   - Answer in the language of the question.
   - End every sentence that states a fact with its citation: `[P:<passage id>]` and the link the tool returned. A letter is cited by the passage id and link that `search_igros` or `fetch` returned.
   - Keep any quoted Hebrew or Yiddish in the original script, then give a translation in brackets.
   - Separate what the source says from your own explanation, and label the explanation.
5. **When nothing supports an answer,** say that the archive does not answer it, list the closest passages with their links, and stop. Do not fill the gap from general knowledge.

## Notes

- Many passages are machine transcripts that people have not yet reviewed. When a quote matters, tell the user to check it against the audio or the page through the link.
- Do not invent passage ids or links. Use only ids and links a tool returned in this conversation.
