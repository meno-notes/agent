# Meno for Claude and ChatGPT

A skill that teaches Claude and ChatGPT how a [Meno](https://meno.md) vault
works: notes, links, tags, reminders, meetings and transcripts. With it, an
agent that can read your files finds, reads and edits your notes the way Meno
expects, without breaking links or overwriting what you wrote.

Meno also has a connector, so you can ask about your notes from any device,
your phone included, while your Mac is on with Meno running. It needs a Meno for
Mac with **Use from Anywhere** in its settings, which the public version doesn't
have yet.

## Install

**Claude app:** open **Customize ▸ Plugins**, choose **Add ▸ Add marketplace**,
and enter `meno-notes/agent`. Then install Meno from **Discover**. It's saved to
your Claude account, so Cowork, chat and Claude Code all get it.

**ChatGPT app:** open **Plugins**, choose **Add a marketplace**, and enter
`meno-notes/agent`. Then install Meno.

Meno's **Settings ▸ Agents** (**Intelligence** in older versions) opens each app
and shows the same steps.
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

Your Mac needs to be on, awake and online.

- **With Meno's connector:** in Meno on your Mac, open **Settings ▸ Agents** and
  turn on **Use from Anywhere**. If you don't see it, your Meno doesn't have it
  yet. Meno shows a code for connecting each app:
  - **Claude:** open Meno's **Connectors** tab under Plugins, choose
    **Connect** and enter the code.
  - **ChatGPT:** on [ChatGPT's website](https://chatgpt.com/plugins), choose
    **Add ▸ Add custom MCP server**, enter `https://mcp.meno.md/mcp`, then the
    code. Your ChatGPT plan decides whether you can add one. On your phone, type
    @ in a chat and choose Meno.

  You choose which vaults they can use and whether they can change notes. If
  they can, they can also rename, move and delete them. Meno keeps earlier
  versions, and deleted notes go to the Trash.
- **Claude, with your vault's folder:** start a [Cowork task](https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile)
  from the Claude app on your phone. It reaches the vault folders connected
  on your Mac while the Claude app is open there.
- **ChatGPT, with your vault's folder:** [Remote Control](https://learn.chatgpt.com/codex/remote-connections)
  runs the conversation on your Mac while the ChatGPT app is open there.

## What is sent where

The skill sends nothing anywhere. With the connector, what Claude or ChatGPT searches
for, reads and writes passes through Meno's server (`mcp.meno.md`) on its way
between it and your Mac. The server doesn't keep it.

## What's inside

- `meno/skills/meno-vault/`: how a Meno vault is laid out and how to edit it
  safely, for any agent that reads [Agent Skills](https://agentskills.io).
  It reads the context file Meno writes about your setup, and has the agent
  leave one small file, `.meno/agents/claude.json` or
  `chatgpt.json`, when it edits a vault, so Meno's Settings can show when
  Claude or ChatGPT last edited your notes.
- `meno/.mcp.json`: the address of the connector, for Claude. ChatGPT's is added
  on its website, as above.
- `meno/.claude-plugin/` and `meno/.codex-plugin/`: the plugin for each vendor,
  and `.claude-plugin/` and `.agents/plugins/` at the top, the marketplace
  each reads.

## License

[MIT](LICENSE).
