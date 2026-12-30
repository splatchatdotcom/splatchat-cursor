---
name: splatchat-connect
description: Connect your editor or coding agent to Splatchat. Use when installing the plugin, signing in, checking the connection or choosing scopes.
---

# Connect to Splatchat

Splatchat's MCP server is Streamable HTTP at `https://mcp.splatchat.com/mcp`. Don't use any other URL.

## Install and sign in

1. In Cursor, use the Add to Cursor button at [splatchat.com/docs/mcp](https://splatchat.com/docs/mcp#cursor). In Grok Build, run `grok plugin install splatchatdotcom/splatchat-cursor`.
2. The first time a Splatchat tool runs, the app opens splatchat.com. Sign in, tick what the app may do and choose Connect.
3. To disconnect, open [Workspace](https://splatchat.com/workspace?tab=keys) and choose Disconnect next to the app under Connected apps.

The user ticks what the app may do on the Splatchat page. Nothing is ticked at the start, and a tool they didn't allow isn't listed. To add one, disconnect Splatchat, connect it again and tick it. A script can use an API key instead: the user creates one in [Workspace](https://splatchat.com/workspace?tab=keys) with the scopes the job needs, and the app sends it as `Authorization: Bearer pk_…` in the `splatchat` server's `headers`.

## Check the connection

Call `list_characters`, which needs Characters ticked. It lists public characters, so any reply means the connection works.

A 401 means the sign-in expired or the app was disconnected: sign in again. A 403 means the sign-in or key lacks the scope the tool needs: connect again and tick it, or use a key with that scope.

## Scopes

Each row is one box on the sign-in page, or one scope on an API key.

| Box | Scope | For | Main tools |
| --- | --- | --- | --- |
| Characters | `characters` | Create and inspect characters | `list_characters`, `get_character`, `create_character`, `start_avatar_training`, `get_avatar_status` |
| Edit characters | `characters_write` | Edit a character's text, or create a private one from text | `update_character`, `create_character` |
| Chats | `sessions` | Text chat | `chat`, `ask_characters`, `list_sessions` |
| Transcripts | `transcripts` | The words of a past conversation, and what came out of a call | `get_session`, `list_calls`, `get_call` |
| Memory | `memory` | What the user's own characters remember about them | `read_memories`, `write_memory`, `delete_memories`, `delete_memory` |
| Knowledge | `kb` | Knowledge bases | `list_kb_documents`, `get_kb_document`, `add_kb_document`, `upload_kb_document`, `delete_kb_document`, `search_kb` |
| Meeting Bots | `bots` | Meetings | `join_meeting`, `leave_meeting`, `get_meeting_bot`, `list_meeting_bots`, `get_bot_recording`, `get_bot_deliverables` |
| Broadcasts | `broadcasts` | Live streams | `start_broadcast`, `stop_broadcast`, `get_broadcast`, `list_broadcasts`, `send_broadcast_chat` |
| Avatar Clips | `clips` | Talking clips | `create_clip`, `get_clip`, `list_clips` |
| Embeds | `embeds` | Website widgets | `list_embed_tokens`, `create_embed_token`, `update_embed_token`, `delete_embed_token` |
| X Posting | `x` | A character's X account | `x_status`, `x_post`, `x_reply`, `x_quote`, `x_read_mentions`, `x_search`, `x_send_dm`, `x_like`, `x_follow`, `x_observe` |

The page also has boxes for Phone Calls, Social, Account, Organizations, Integrations and Webhooks.

## Rules

- Ask the user before meetings, broadcasts, clips, phone calls and X posts: they spend credits or reach other people.
- Chats and meetings use the user's Splatchat credits. A new account gets free credits. No payment goes through the plugin.
- Characters say they are an AI in meetings. Don't try to hide that.
- For meetings, use `splatchat-meeting-bot`.
