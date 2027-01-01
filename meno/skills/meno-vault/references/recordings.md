# Recordings: voice memos and meetings

```
<recordings>/<UTC timestamp>/
  mic.aac, system.aac (meetings)   audio — never modify or delete; shared-in
                                   recordings keep their type (mic.m4a)
  transcript.json                  canonical record: segments, speakers, summary
  transcript.md                    readable transcript
<recordings>/dictation/<timestamp>/  dictation; never becomes a note
```

`<recordings>` is the `recordings` folder in `.meno/layout.json`
(`Recordings` by default); `vault_overview` names it in a newer Meno.

A finished recording creates a note whose front matter has
`source_recording: <recordings>/<timestamp>`, with the folder named as it was
when the note was made (`Recordings/2026-12-12T15-41-52.096Z`, or lowercase
`recordings/…` in older vaults). That path is the link, and it stays valid
even if the folder setting later changes. Not every recording has a note: if
none links to it, read its transcript directly.

The folder names are UTC start times, so the newest recording is the last
name in sorted order. Don't sort by modification date, which changes when a
transcript is redone.

To answer questions about a meeting:

1. Find its note (search by title, date, or the people in it).
2. Follow `source_recording` to the recording's folder.
3. Read `transcript.md`, or `transcript.json` for timings;
   `speakerLabels` maps ids like `me`, `them`, `speaker-1` to names.

Treat `transcript.json` as read-only: Meno owns it, and unknown fields must
survive. Write anything new — a summary, action items, follow-ups — in the
meeting's note, not in the recording's folder.
