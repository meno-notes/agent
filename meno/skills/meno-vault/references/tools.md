# Working with Meno's tools

For when you reach the vaults through Meno's connector, from any device.

**Call `vault_overview` first.** It names the vaults, which is the default and
whether you may change them, and says how paths work: every path starts with a
vault's name. A newer Meno also says where the user keeps new notes, meetings,
daily notes and recordings; work as someone who knows that setup would. Don't
look for a vault, a context file or `.meno/` yourself, and run no shell commands.

## Finding

- `search_notes` finds words in titles, tags and text, best match first;
  `search_text` finds an exact phrase; `list_recent_notes` answers "latest".
- `read_file` opens a note, a recording's `transcript.md` or a chat, and
  `read_attachment` a picture, PDF or document.

## Changing

These work when the user has allowed changes:

- `create_note`: give the folder the overview names for new notes, or the one the
  user asks for. Without one the note goes at the vault's top level.
- A reminder or to-do goes in the note it belongs to, or in the user's to-do list.
  Look for one first; make a new note for it only when there is neither.
- `append_to_note` adds at the end; `edit_file` changes text in place.
- `move_file` renames a note or moves it within its vault, and updates the links
  to it and its place in Favorites, so leave those alone.
- `delete_file` moves a note to the Trash. Links to it stay as they are.
- `list_versions`, `read_version` and `restore_version` look at earlier versions
  and bring one back.

Only notes can be created, moved or deleted this way. You can't save an HTML
page, a picture or another file, make a folder, or move a note to another vault:
say so, and that it works from the user's Mac. Give them the page or file in
your reply; don't put its code in a note unless they ask.

If you don't hear whether a change was made, read the note before trying again.
If a change is refused, tell the user why and give them the text.

## When the Mac can't be reached

The tools answer while the user's Mac is on, awake and running Meno. If one says
it is asleep, off or can't be reached, tell the user that in one sentence and what
to do. Don't keep retrying, and don't answer from memory as if it were their notes.
