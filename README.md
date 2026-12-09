# Rebbe.Chat plugin

Rebbe.Chat is a searchable archive of the Lubavitcher Rebbe's talks (sichos and maamarim) and the letters of Igros Kodesh, in Hebrew and Yiddish with English glosses. This plugin connects your assistant to the archive and teaches it to answer from the sources: it searches, reads the passage itself, and cites every claim with a link to the exact passage, audio moment or page.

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

## Data

- **Sent to Rebbe.Chat:** the search text and ids your assistant passes to the tools, and the access token from your sign-in. Each call is counted against your account's daily limits.
- **Shared with the connected app:** your account's email address, when the app asks for it at sign-in, as the consent page says.
- **Not sent anywhere else.** The server makes no outbound requests on behalf of a tool call.

Privacy policy: https://rebbe.chat/privacy. Terms: https://rebbe.chat/terms.

## Support

Questions and problems: open an issue in this repository.

## License

MIT, see `LICENSE`. The archive's content is not covered by this license; it is served under the Rebbe.Chat terms.
