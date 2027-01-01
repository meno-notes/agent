# Pages (artifacts)

Saving a page needs the vault's files. Meno's tools can't create one: with only
those, say so, and give the user the page to save from their Mac.

An `.html` file in the vault can open in Meno as a working page: its scripts
run and its buttons work, like an artifact in Claude or a canvas in ChatGPT.
The user turns this on in **Settings ▸ Labs ▸ Artifacts**; with it off, Meno
shows the file as a static preview. Use a page for something the user will
use rather than read: a progress tracker, a checklist with state, a chart, a
calculator.

## Where it goes

A page is a file like a note and lives wherever a note would. Put it in the
folder it belongs to: a standalone tracker goes among the notes in that
folder, and a page that belongs to one note goes beside that note. It is not
an attachment, so don't put it in the attachments folder unless the user
asks for that: Meno lists pages there as attachments, not as artifacts.

- Name it as a title: `Kitchen Remodel Tracker.html`. Check the name isn't
  taken, and on a clash add a numeric suffix rather than overwriting.
- Put a one-line `<meta name="description" content="…">` in its `<head>`,
  saying what the page is ("Odds and guests for each episode"). Meno shows it
  under the page's name in the note list, as a note's first line shows there.
- Give a page its own folder only when it comes with files of its own
  (`data.json`, a script, pictures).
- Meno lists the page among the notes in All Notes, in its folder's files,
  and under **Artifacts** in the note list's filter. Tell the user the folder
  and file name, and mention the Labs setting if they may
  not have it on. Don't embed it in a note with `![[…]]`; Meno doesn't draw
  pages inside notes yet.

## What works

Write a page as you would write an artifact: one self-contained HTML file.

- Inline `<script>` and `<style>`, and libraries from these hosts only:
  `cdnjs.cloudflare.com`, `cdn.jsdelivr.net/npm/`, `unpkg.com`,
  `cdn.tailwindcss.com`, `code.jquery.com`, `cdn.plot.ly`, and Google Fonts
  (`fonts.googleapis.com`, `fonts.gstatic.com`). Pin versions in the URL.
- Files beside the page or in folders below it, by relative path: scripts,
  styles, `json`, `csv`, pictures, fonts. Nothing above the page's folder.
- `localStorage` and IndexedDB, kept between openings on that device (not
  synced). Use them to remember what was ticked or typed. Renaming or moving
  the page starts its storage afresh.
- `alert`, `confirm`, `prompt`, and download links (`<a download>` with a
  `blob:` or `data:` URL) for exporting.
- Links to websites open in the browser; links to another page in the same
  folder open in place.

## What doesn't

- **No model calls.** `window.claude.complete`, `claude.use(…)` and
  `window.openai` don't exist. When saving an artifact that uses them, take
  those parts out or replace them with something the page can do itself, and
  tell the user what changed.
- No other network: no `fetch` to APIs, no remote images (inline them as
  `data:` URLs or save them beside the page), no iframes of other sites, no
  form posts.
- No reading notes or recordings, even from the same folder. If the page
  needs the note's data, write that data into the page or into a `json`
  file beside it.
- No camera, microphone, pop-up windows, or `window.print`.

## Moving an artifact into the vault

When the user asks to save an artifact or canvas from a conversation, write
its full HTML (with `<!DOCTYPE html>`, `<meta charset="utf-8">`, and a
`<title>`) to a file as above. A React artifact needs to become plain HTML
first: load React, ReactDOM and Babel from cdnjs or unpkg, put the
component in a `<script type="text/babel">`, and turn its `import` lines into
the libraries' browser builds (`React.useState`, `Recharts.LineChart`).
Replace a library from any other host with the same library from cdnjs or
jsDelivr, and an icon package with inline SVG.

Editing a page follows the same rules as a note: read it right before
changing it, and make targeted edits.
