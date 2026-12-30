# Splatchat for Cursor, Grok Build and Kiro

The [Splatchat](https://splatchat.com) plugin for Cursor and Grok Build, and an install link for Kiro. Splatchat characters are AI characters with a face, a voice and a personality. Once you sign in, your editor's agent can find your characters, chat with them and manage what they remember. If you allow it when you sign in, it can also manage knowledge bases, send characters into video meetings, and run their broadcasts, clips, website widgets and X accounts.

## Install

1. Add Splatchat to your editor:
   - **Cursor:** add this repository as a plugin.
   - **Grok Build:** run `grok plugin install splatchatdotcom/splatchat-cursor --trust`.
   - **Kiro:** choose Add to Kiro. It adds the MCP server only, without the skills below.

     [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=splatchat&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.splatchat.com%2Fmcp%22%7D)
2. When your editor opens splatchat.com, sign in, tick what your editor may do and choose Connect.

To disconnect, open [Workspace](https://splatchat.com/workspace?tab=keys) and choose Disconnect next to your editor under Connected apps.

## Connection

| | |
| --- | --- |
| MCP URL | `https://mcp.splatchat.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with your Splatchat account |
| Docs | [splatchat.com/docs/mcp](https://splatchat.com/docs/mcp) |

```json
{
  "mcpServers": {
    "splatchat": {
      "url": "https://mcp.splatchat.com/mcp"
    }
  }
}
```

When you sign in, Splatchat lists what the app may do, and you tick what you allow. Nothing is ticked at the start. To allow more later, disconnect Splatchat and sign in again. Chats, meetings, clips and broadcasts use your Splatchat credits. A new account gets free credits, and no payment goes through the plugin. For scripts, create an API key in [Workspace](https://splatchat.com/workspace?tab=keys) with the scopes you need and send it as `Authorization: Bearer pk_…` in the server's `headers`.

## Skills (Cursor and Grok Build)

- `splatchat-connect`: install, sign in, check the connection and pick scopes.
- `splatchat-meeting-bot`: send an `avatar_ready` character into a video meeting and collect the notes (needs Characters and Meeting Bots ticked at sign-in).

## Safety

- Anyone who can use this connection can use what you ticked. That can include sending characters into meetings and posting from a character's X account. Ask the user before those actions.
- Characters join meetings under a name that says AI, and say they are an AI. In Google Meet the guest is called `Splatchat AI`. In other meetings it has the character's name and an AI label, such as `Name (AI)` or, in Teams, `Name - AI`.

## Privacy and support

Read the [privacy policy](https://splatchat.com/privacy). For help, write to support@splatchat.com.

## License

MIT
