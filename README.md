# Splatchat for Cursor, Grok Build and Kiro

The [Splatchat](https://splatchat.com) plugin for Cursor and Grok Build, and an install link for Kiro. Splatchat characters are AI characters with a face, a voice and a personality. Once you sign in, your editor's agent can find your characters, chat with them and manage what they remember. With more scopes, or a Splatchat API key, it can also manage knowledge bases, send characters into video meetings, and run their broadcasts, clips, website widgets and X accounts.

## Install

1. Add Splatchat to your editor:
   - **Cursor:** add this repository as a plugin.
   - **Grok Build:** run `grok plugin install splatchatdotcom/splatchat-cursor --trust`.
   - **Kiro:** choose Add to Kiro. It adds the MCP server only, without the skills below.

     [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=splatchat&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.splatchat.com%2Fmcp%22%7D)
2. When your editor opens splatchat.com, sign in, check the access it asks for and choose Connect.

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

A sign-in gives the `characters`, `sessions` and `memory` scopes unless the app asks for more. For the other tools, create an API key in [Workspace](https://splatchat.com/workspace?tab=keys) with the scopes you need and send it as `Authorization: Bearer pk_…` in the server's `headers`.

## Skills (Cursor and Grok Build)

- `splatchat-connect`: install, sign in, check the connection and pick scopes.
- `splatchat-meeting-bot`: send an `avatar_ready` character into a video meeting and collect the notes (needs an API key with `bots`).

## Safety

- Anyone who can use this connection can send characters into meetings and post from a character's X account. Ask the user before those actions.
- Characters join meetings as `Name (AI)` and say they are an AI.

## Privacy and support

Read the [privacy policy](https://splatchat.com/privacy). For help, write to support@splatchat.com.

## License

MIT
