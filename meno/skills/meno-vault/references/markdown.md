# Markdown in Meno

Meno reads and writes the same Markdown as Obsidian, so a note written for
one reads the same in the other. Write standard Markdown plus these:

| Write | Meno draws it as |
| --- | --- |
| `[[Note]]`, `[[Note\|label]]`, `[[Note#Heading]]` | a link; a missing note is dimmed |
| `![](Attachments/photo.png)`, `![300](Attachments/photo.png)` | an image; the second 300 points wide |
| `![[report.pdf]]`, `![[talk.m4a]]` | a PDF, an audio card, a card for anything else |
| `> [!note] Title` and the other callout types | a callout |
| `==highlight==`, `==🔴red==` (also 🟠🟡🟢🔵🟣) | a highlight in that colour |
| `$x^2$`, `$$ … $$` | typeset math |
| `[^1]` with `[^1]: text`, or `^[inline]` | numbered footnotes |
| ` ```mermaid ` | a diagram |
| `- [ ] item`, `- [x] done`, `- [/] doing`, `- [-] dropped` | checkboxes: open, done, in progress, cancelled |
| tables | an editable grid |

Avoid these, which Meno does not support yet:

- block links and ids: `[[Note#^id]]`, `^id`;
- `![[Note]]` to show another note's text inside this one (Meno draws a card
  that opens it, not its text);
- `aliases:` as a way to make a note findable;
- foldable callouts `[!note]-` (they stay open);
- `.base` and `.canvas` files, which Meno lists but cannot open.

`%%comments%%` stay visible in Meno. Don't use them to hide anything from
the user.

Don't write ` ```richlink ` fences: their contents come from Meno's own
enrichment. Use a plain `[label](https://…)` link or a bare URL; the user can
turn it into a card in Meno.
