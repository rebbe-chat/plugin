# Rebbe.Chat plugin

Rebbe.Chat is a searchable archive of the talks (sichos and maamarim) and letters (Igros Kodesh) of Rabbi Menachem Mendel Schneerson, the Lubavitcher Rebbe, in Hebrew and Yiddish with English glosses. This plugin connects your assistant to the archive and teaches it to answer from the sources: it searches, reads the passage itself, and cites every claim with a link to the exact passage, audio moment or page.

## What it contains

- **One remote MCP server**, `https://api.rebbe.chat/mcp`, operated by Rebbe.Chat. Every tool only reads: `search`, `search_igros`, `fetch`, `list_works`, `list_events_on`, `list_igros_volumes`, `list_igros_letters`, `get_parallels`, `explore_topic`, `explain_concept`, and `list_conversations` (your own Rebbe.Chat conversations, only if you allow it on the consent page).
- **Three skills:**
  - `rebbe-research`: answer a question from the talks and letters, with a citation for every claim.
  - `rebbe-letters`: find and read letters by subject, volume, number or date.
  - `rebbe-calendar`: find the talks given on a date, in a week, or on a Hebrew calendar day.

The plugin has no hooks, commands, scripts or local programs. It runs nothing on your computer.

## Install

In Claude, add it from the directory. In Claude Code you can also run:

```
/plugin install rebbe-chat --marketplace rebbe-chat/plugin
```

In ChatGPT, add it from the plugin directory once it is listed there.

## Connecting

When you first use a tool, you are sent to rebbe.chat to sign in with Google or Apple and approve access. Access is read-only. You can revoke it at any time under **Account, Connected apps** on rebbe.chat.

## Content and rights

The tools return excerpts, never complete works: each passage comes back as at most its first 40 words, with a link to read the whole on rebbe.chat. The archive's texts stay with their rights holders and are read in full only on rebbe.chat, under its terms.

## Data

- **Sent to Rebbe.Chat:** the search text and ids your assistant passes to the tools, and the access token from your sign-in. Each call is counted against your account's daily limits.
- **Shared with the connected app:** your account's email address, when the app asks for it at sign-in, as the consent page says.
- **Not sent anywhere else.** The server makes no outbound requests on behalf of a tool call.

Privacy policy: https://rebbe.chat/privacy. Terms: https://rebbe.chat/terms.

## Support

Questions and problems: open an issue in this repository.

## License

MIT, see `LICENSE`. The license covers this plugin's own files (the manifest, the skills and this README). It does not cover the archive's content, which the tools show only as excerpts with links and which rebbe.chat serves under its terms.
