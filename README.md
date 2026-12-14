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
your vault folder connected, Claude Code, and ChatGPT's desktop agent.

**Your setup.** Meno keeps a short description of how you've set it up on
each Mac (your vaults, which is the default, where meetings, voice memos,
daily notes and Ask AI chats go) where the skill looks for it. Ask without
naming a vault and the agent works in your default, the way you would. A
Claude chat or Cowork task in the cloud asks, the first time, to reach
iCloud Drive › Meno (where the description is) and then your vault's folder;
allow both.

### From a terminal

```bash
claude plugin marketplace add meno-notes/agent && claude plugin install meno@meno
codex plugin marketplace add meno-notes/agent && codex plugin add meno@meno
```

## On your phone

Both need your Mac awake, with the Claude or ChatGPT app open on it:

- Claude: start a [Cowork task](https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile)
  from the Claude app on your phone. It reaches the vault folders connected
  on your Mac through the Claude desktop app.
- ChatGPT: [Remote Control](https://learn.chatgpt.com/codex/remote-connections)
  runs the conversation on your Mac.

## What's inside

- `meno/skills/meno-vault/`: how a Meno vault is laid out and how to edit it
  safely, for any agent that reads [Agent Skills](https://agentskills.io).
  It reads the context file Meno writes about your setup, and has the agent
  leave one small file, `.meno/agents/claude.json` or
  `chatgpt.json`, when it edits a vault, so Meno's Settings can show when
  Claude or ChatGPT last edited your notes.
- `meno/.claude-plugin/` and `meno/.codex-plugin/`: the plugin for each vendor,
  and `.claude-plugin/` and `.agents/plugins/` at the top, the marketplace
  each reads.

## License

[MIT](LICENSE).
