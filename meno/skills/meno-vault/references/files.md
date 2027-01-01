# Working on the vault's files

For when you can open the vault's folder on the user's Mac.

## Finding the vault

**Start with the user's context file.** Meno writes one for each Mac: their
vaults, which is the default, and where each keeps new notes, meeting and
voice memo notes, daily notes, templates, recordings and Ask AI's chats. Read
it before anything else, and work as someone who knows that setup would. It is
Meno's: don't edit it. Read the first of these that exists:

1. `~/Library/Mobile Documents/iCloud~app~meno/Documents/.meno/agents/context/`
   (Meno's iCloud Drive folder, shown as iCloud Drive › Meno): one
   `<computer name>.md` per Mac. Read this Mac's (`scutil --get ComputerName`);
   without a shell, or with no match, the one updated most recently.
2. `~/Library/Application Support/Meno/context.md`

Without a shell on the Mac, ask for access to iCloud Drive › Meno to read it,
then to the vault's folder. Asking for the folders is the user's one step;
don't ask them where their notes are.

If there is no context file, read Meno's settings (the second pair is Meno
from the Mac App Store), and only then ask:

```bash
defaults read app.meno.mac vaultPaths; defaults read app.meno.mac defaultVaultPath
P=~/Library/Containers/app.meno.ios/Data/Library/Preferences/app.meno.ios.plist
defaults read "$P" vaultPaths; defaults read "$P" defaultVaultPath
```

A vault Meno made in iCloud Drive is
`~/Library/Mobile Documents/iCloud~app~meno/Documents`. Every vault has a
`.meno/` folder at its root.

iCloud may leave a file as a `.icloud` placeholder, or as a file whose
contents haven't downloaded yet. Treat that as "not downloaded", not as a
missing or empty note; `brctl download <path>` fetches it.

## Searching

Search the files directly, skipping Meno's private state:

```bash
rg -n -i --glob '!.meno/**' 'kitchen remodel' "$VAULT"          # text
rg -l --glob '*.md' --glob '!.meno/**' '^tags:.*\bproject\b|#project\b' "$VAULT"
rg --files -g '*Plan*.md' "$VAULT"                               # titles
```

## Folders

Folder names are per-vault settings in `.meno/layout.json` (`recordings`,
`attachments`, `chats`, `archive`); the defaults are `Recordings`,
`Attachments`, `Chats`, and `Archive`, and older vaults use lowercase
`recordings/` and `attachments/`. Read the file rather than assuming.
`newNotes` names the folder for new notes, and `meetingNotes` and
`voiceMemoNotes` the folders where recording notes are created; empty means
the vault root.

Never write in `.meno/`, except `layout.json` and your own file in `agents/`, as
below. Put new attachments in the attachments folder, give a taken name a
numeric suffix, and never reference a path outside the vault.

## Renaming and moving

**Renaming or moving a note breaks every `[[link]]` to it** unless you
rewrite them. Search the vault for `[[Old Title` (covering `|alias` and
`#heading` forms), update each, and also update `favorites` in
`.meno/layout.json`, which lists vault-relative paths (a folder ends in `/`).
Tell the user how many links you changed.

## Editing safely

Meno watches the vault and shows a note changed on disk at once, except a
note the user is typing in: there Meno keeps the user's text and saves your
version beside it as `<Title> (external change <timestamp>).md`, with a
warning. Nothing undoes your edit for you, and a note Meno hasn't opened may
have no earlier version to restore. So:

- read a file immediately before editing it, and make targeted edits rather
  than rewriting the whole file;
- if a file changed since you read it, read it again and reconcile;
- if you see an `(external change …)` file, tell the user — don't delete or
  merge it yourself;
- never delete recordings or attachments without the user asking.

## Letting Meno know

The first time you change anything in a vault during a conversation, also
write one small file at the vault's root, replacing whatever is there:
`.meno/agents/claude.json` if you are Claude, or `.meno/agents/chatgpt.json`
if you are ChatGPT or Codex. Create the folder if it's missing.

```json
{"app": "Claude Code", "edited": "2026-12-10T14:03:00Z"}
```

`app` is the product you're running in (Claude Code, Cowork, Codex, ChatGPT)
and `edited` the current time. Meno's settings show it as when Claude or
ChatGPT last edited the user's notes. Write it once per conversation and vault,
not after every change, and never just for reading. If the write is refused,
carry on without it.
