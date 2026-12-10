# Meno for Claude and ChatGPT

A skill that teaches Claude and ChatGPT how a [Meno](https://meno.md) vault
works: notes, links, tags, reminders, meetings and transcripts. With it, an
agent that can read your files finds, reads and edits your notes the way Meno
expects, without breaking links or overwriting what you wrote.

## Install

**Claude app:** open **Customize ▸ Plugins**, choose **Add ▸ Add marketplace**,
and enter `meno-notes/agent`. Then install Meno from **Discover**. It's saved to
your Claude account, so Cowork, chat and Claude Code all get it.

**ChatGPT app:** open **Plugins**, choose **Add a marketplace**, and enter
`meno-notes/agent`. Then install Meno.

Meno's **Settings ▸ Intelligence** opens each app and shows the same steps.
Then ask: "What did I decide in my last meeting?" or "Add 'call Sam' to my
to-do list for Friday."

The skill works wherever the agent can read files on your Mac: Cowork with
your vault folder allowed, Claude Code, and ChatGPT's desktop agent. Chat on
the web or a phone can't see your vault.

### From a terminal

```bash
claude plugin marketplace add meno-notes/agent && claude plugin install meno@meno
codex plugin marketplace add meno-notes/agent && codex plugin add meno@meno
```

## On your phone

While your Mac is awake, you can use your vaults from the Claude or ChatGPT app
on your phone through Remote Control, which runs the conversation on your Mac:

- Claude: [Remote Control](https://code.claude.com/docs/en/remote-control)
- ChatGPT: [Remote Control](https://learn.chatgpt.com/codex/remote-connections)

## What's inside

- `meno/skills/meno-vault/`: how a Meno vault is laid out and how to edit it
  safely, for any agent that reads [Agent Skills](https://agentskills.io).
  It has the agent leave one small file, `.meno/agents/claude.json` or
  `chatgpt.json`, when it edits a vault, so Meno's Settings can show when
  Claude or ChatGPT last edited your notes.
- `meno/.claude-plugin/` and `meno/.codex-plugin/`: the plugin for each vendor,
  and `.claude-plugin/` and `.agents/plugins/` at the top, the marketplace
  each reads.
