# Use Effect House with your AI assistant

Effect House can be driven by an AI assistant you already use: Claude Code,
Codex or Cursor. The assistant builds and edits effects in the Effect House
app open on your computer, through Effect House's local connection.

## Connect from Effect House

1. Open Effect House and sign in.
2. In the Ask AI panel, click **Other Agents**. The **Connect Other Agents**
   window shows an install prompt.
3. Copy the prompt and send it to your assistant in a new conversation.
   Read it before you send it: it should only ask the assistant to add the `eh`
   MCP server and the `effect-house` skill listed below.
4. The assistant adds Effect House to its own settings and says when it's done.
   Check that it changed only what the table below lists, then start a new
   conversation so it loads the Effect House tools.

Effect House must stay open while the assistant works: the assistant talks to
the app over a local connection on your computer.

### The local connection

Effect House listens only on `127.0.0.1` (this computer). Other computers on
your network cannot reach it. It has no password or token: it turns away
requests from web pages open in your browser, but any program running on your
computer can use it, so only connect assistants and tools you trust. Quit
Effect House and the connection closes.

### What data leaves your computer

Effect House itself sends nothing to your assistant's provider. Your assistant
does: to do its work it reads your open project (scene, scripts, asset names,
and preview screenshots) and sends that, with your prompts, to its provider
(Anthropic for Claude Code, OpenAI for Codex, Cursor for Cursor) under that
provider's terms. Don't connect an assistant to a project you can't share with
that provider.

### What the assistant changes

It adds one MCP server named `eh` and one skill named `effect-house` to its
global settings. Nothing else on your computer changes.

| Assistant | MCP server | Skill |
|-|-|-|
| Claude Code | added with `claude mcp add-json --scope user eh …` | `~/.claude/skills/effect-house/` |
| Codex | `[mcp_servers.eh]` in `~/.codex/config.toml` | `~/.codex/skills/effect-house/` |
| Cursor | `eh` in `~/.cursor/mcp.json` | `~/.cursor/skills/effect-house/` |

If you set `CLAUDE_CONFIG_DIR` or `CODEX_HOME`, those folders are used instead.
The skill only points the assistant at Effect House's own guides, which Effect
House keeps up to date, so you don't need to reinstall after an update.

### Remove it

Ask your assistant to remove the `eh` MCP server and the `effect-house` skill,
or delete them yourself from the places in the table above.

## Without the desktop app

The [EffectHouse AI plugin](https://github.com/tiktok/effect-house-agent-plugins)
for Claude Code and Codex brings its own engine and preview, so it doesn't need
Effect House open. See its README to install it.

## Problems

If the connection doesn't work, [open a bug report](../../../issues/new?template=bug_report.yml)
with your Effect House version, your assistant and its version, and the steps.
Leave out logs and account details.
