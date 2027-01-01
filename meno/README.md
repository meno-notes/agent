# Meno

Use your [Meno](https://meno.md) notes with Claude and ChatGPT. Ask about your
notes, meetings and transcripts, add to them, or set a reminder, without
breaking links or overwriting what you wrote.

## Use it

Ask in your own words:

- "What did I decide in my last meeting?"
- "Find my notes about the kitchen renovation."
- "Add 'call Sam' to my to-do list for Friday."

There are two ways to reach your notes:

- **On your Mac, with your vault's folder.** When Claude or ChatGPT can read
  files on your Mac, the plugin's skill teaches it how a Meno vault works. You
  don't need to connect anything.
- **From anywhere, with Meno's connector.** This is optional. Ask from any device, your phone included, while your Mac
  is on, awake and online with Meno running. In Meno on your Mac, open
  **Settings ▸ Agents** and turn on **Use from Anywhere**. If you don't see it,
  your Meno doesn't have it yet. In Claude, open this plugin's **Connectors**
  tab, choose **Connect** and enter the code Meno shows. In ChatGPT, the
  connector is added on its website instead; Meno shows the steps. You choose which vaults they can use and
  whether they can change notes. If they can, they can also rename, move and
  delete them. Meno keeps earlier versions, and deleted notes go to the Trash.

## Data

The skill sends nothing anywhere itself. With your vault's folder, it reads a
short description of your Meno setup, and after a change to a vault it leaves
one small file there, `.meno/agents/claude.json` or `chatgpt.json`, so Meno can
show when your notes were last edited.

With the connector, what Claude or ChatGPT searches for, reads and writes passes
through Meno's server (`mcp.meno.md`) on its way between it and your Mac. The
server doesn't keep it.

[Privacy policy](https://meno.md/privacy/)

## License

[MIT](https://github.com/meno-notes/agent/blob/main/LICENSE).
