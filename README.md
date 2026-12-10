# Meno for Claude and ChatGPT

A skill that teaches Claude and ChatGPT how a [Meno](https://meno.md) vault
works: notes, links, tags, reminders, meetings and transcripts. With it, an
agent that can read your files finds, reads and edits your notes the way Meno
expects, without breaking links or overwriting what you wrote.

## Install

Claude Code:

```bash
claude plugin marketplace add meno-notes/agent && claude plugin install meno@meno
```

ChatGPT and Codex:

```bash
codex plugin marketplace add meno-notes/agent && codex plugin add meno@meno
```

Claude app: open **Customize ▸ Plugins**, choose **Add ▸ Add marketplace**, and
enter `meno-notes/agent`.

Meno's **Settings ▸ Intelligence** shows the same steps. Then ask, in any of
them: "What did I decide in my last meeting?" or "Add 'call Sam' to my to-do
list for Friday."

## On your phone

While your Mac is awake, you can use your vaults from the Claude or ChatGPT app
on your phone through Remote Control, which runs the conversation on your Mac:

- Claude: [Remote Control](https://code.claude.com/docs/en/remote-control)
- ChatGPT: [Remote Control](https://learn.chatgpt.com/codex/remote-connections)

## What's inside

- `meno/skills/meno-vault/`: how a Meno vault is laid out and how to edit it
  safely, for any agent that reads [Agent Skills](https://agentskills.io).
- `meno/.claude-plugin/` and `meno/.codex-plugin/`: the plugin for each vendor,
  and `.claude-plugin/` and `.agents/plugins/` at the top, the marketplace
  each reads.
