# Meno for Claude and ChatGPT

A skill that teaches Claude and ChatGPT how a [Meno](https://meno.md) vault
works: notes, links, tags, reminders, meetings and transcripts. With it, an
agent that can read your files finds, reads and edits your notes the way Meno
expects, without breaking links or overwriting what you wrote.

That is all you need on your Mac. To ask about your notes from any device, your
phone included, you can also connect Claude or ChatGPT to Meno.

## On your Mac

This adds the skill. There's nothing to connect and no account to make.

**Claude app**

1. Open **Customize ▸ Plugins** and choose **Add ▸ Add marketplace ▸ Add from a
   repository**.
2. Enter `meno-notes/agent`.
3. In **Discover**, open Meno and add it.

It's saved to your Claude account, so Cowork, chat and Claude Code all get it.
Claude also lists Meno's connector. You can leave it unconnected.

**ChatGPT app for Mac**

1. Open **Plugins** and choose **Add ▸ Add a marketplace**.
2. Enter `meno-notes/agent` as the source and choose **Add marketplace**.
3. Under **Personal**, open Meno and choose **Connect**. This adds the skill.

**Terminal**

```bash
claude plugin marketplace add meno-notes/agent && claude plugin install meno@meno
codex plugin marketplace add meno-notes/agent && codex plugin add meno@meno
```

Then ask: "What did I decide in my last meeting?" or "Add 'call Sam' to my
to-do list for Friday." If it asks for your vault's folder, allow it.

The skill works wherever the agent can read files on your Mac: Cowork with
your vault folder connected, Claude Code, and ChatGPT's desktop agent.

**Your setup.** Meno keeps a short description of how you've set it up on
each Mac (your vaults, which is the default, where meetings, voice memos,
daily notes and Ask AI chats go) where the skill looks for it. Ask without
naming a vault and the agent works in your default, the way you would. A
Claude chat or Cowork task in the cloud asks, the first time, to reach
iCloud Drive › Meno (where the description is) and then your vault's folder;
allow both.

## With Remote Access: your phone or any other device

This needs a Meno for Mac with **Remote Access** in **Settings ▸ Agents**,
which the public version doesn't have yet. Your Mac needs to be on, awake and
online, with Meno running.

In Meno on your Mac, open **Settings ▸ Agents** and turn on **Remote Access**.
Then open the **Settings…** for Claude or ChatGPT there and choose **Connect…**
to see its code.

**Claude**

1. Add the plugin in the Claude app, as above.
2. In Plugins, open **Meno**, then **Connectors**, and choose **Connect**.
3. Enter the code from Meno.

**ChatGPT** (you don't need the plugin on your Mac for this)

1. On [ChatGPT's website](https://chatgpt.com/plugins), choose **Add ▸ Add
   custom MCP server**. Your ChatGPT plan decides whether you can.
2. Name it Meno, and enter `https://mcp.meno.md/mcp` under **Connection**.
3. Tick **I understand and want to continue**, then choose **Create as a
   plugin**. Install or connect it if ChatGPT asks.
4. Enter the code from Meno.
5. On your phone, type @ in a new chat and choose Meno. If it isn't there, close
   and reopen the ChatGPT app.

You choose which vaults each one can use and whether it can change notes. If it
can, it can also rename, move and delete them. Meno keeps earlier versions, and
deleted notes go to the Trash.

### Without Meno's connector

The vendors' own apps can also reach your Mac from your phone:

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
