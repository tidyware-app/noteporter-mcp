# NotePorter — Apple Notes MCP server for Mac

Let Claude, Cursor and other MCP clients **search, read, create and append to your Apple Notes** through a local MCP server on your Mac.
NotePorter is a native macOS app with a built-in MCP server (stdio). The server runs on your Mac; note content your AI app reads through it may be sent to that app's AI provider (with cloud models such as Claude, it is).

- Website: https://tidyware.app/noteporter/
- Compared with the open-source apple-notes-mcp (sweetrb): https://tidyware.app/noteporter/notes-connectors-alternative
- For AI agents: https://tidyware.app/noteporter/llms.txt
- Availability: not for sale right now. The free 3-day trial download still works, and licenses bought before 18 December 2026 keep working.
- Requirements: macOS 14 Sonoma or later · Apple silicon & Intel
- NotePorter is closed-source software (licenses were sold until 18 December 2026; it is not for sale right now); the [MIT License](LICENSE) covers only this repository's docs and config files (see [License](#license)).
- Support: support@tidyware.app

## What your AI can do

| Tool | What it does | Changes notes? |
|---|---|---|
| `search_notes` | Full-text search across all notes (title + body, case- and accent-insensitive). Args: `query`, `folder`, `limit` | No |
| `get_note` | Read the full text of one note by id or exact title. Args: `id`, `offset` | No |
| `list_notes` | List notes, newest edits first; filter by folder and date (`since`, `until`, e.g. `7d`). | No |
| `list_folders` | List folders with note counts. | No |
| `create_note` | Create a new note (plain text) in a folder. Args: `title`, `body`, `folder` | Creates only |
| `append_to_note` | Add text to the end of an existing note. Args: `id`, `text` | Appends only |

NotePorter never deletes or rewrites existing notes.

## Install (2 minutes)

1. Download NotePorter from https://tidyware.app/noteporter/ , open the DMG and drag **NotePorter** into **Applications**.
2. Open NotePorter and follow the three steps on screen:
   1. **Allow NotePorter to read your notes** — click *Open Settings* and turn on NotePorter under
      *System Settings → Privacy & Security → Full Disk Access*.
   2. *(optional)* **Allow creating notes** — lets your AI add new notes.
   3. **Connect your AI app** — click *Connect…* and pick **Claude Desktop** or **Cursor**. NotePorter adds itself to the app's MCP settings.
3. Quit and reopen Claude Desktop (or Cursor). Ask: *"Find my notes about the Lisbon trip and summarize them."*

### Manual setup (any MCP client)

Command (stdio):

```
/Applications/NotePorter.app/Contents/MacOS/noteporter mcp
```

Claude Desktop — add to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "noteporter": {
      "command": "/Applications/NotePorter.app/Contents/MacOS/noteporter",
      "args": ["mcp"]
    }
  }
}
```

Claude Code:

```
claude mcp add --scope user noteporter -- "/Applications/NotePorter.app/Contents/MacOS/noteporter" mcp
```

## Example prompts

- "Find my notes about the Lisbon trip and summarize them."
- "What did I write about the budget last month?"
- "Make a note called *Meeting 21 Nov* with the action items from this chat."
- "Add 'book Sintra tickets' to my Lisbon itinerary note."

## Privacy

- NotePorter runs on your Mac and does not upload your notes to Tidyware. Text your AI app requests (including search results) is passed to that app, which may send it to its AI provider under that app's privacy policy.
- NotePorter itself goes online only to check your license (license key and your Mac's name, sent to Polar) and, if you allow it, for updates. Details: https://tidyware.app/noteporter/privacy
- Read-only tools never modify notes. Write tools only create new notes or append text.

## Troubleshooting

- **"NotePorter cannot read your notes yet"** → turn on Full Disk Access for NotePorter (step 2.1), then try again.
- **Claude doesn't show NotePorter tools** → fully quit Claude Desktop (⌘Q) and reopen it.
- Still stuck? Email support@tidyware.app.

## License

The files in this repository (this README and the configuration files) are released under the [MIT License](LICENSE).

The NotePorter app itself is **not** in this repository and is **not** covered by that license. It is closed-source software by Tidyware (licenses were sold until 18 December 2026) and is covered by Tidyware's [terms](https://tidyware.app/terms). The MIT License here also grants no rights to the NotePorter or Tidyware names or logos.
