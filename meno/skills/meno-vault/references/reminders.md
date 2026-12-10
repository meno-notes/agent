# Checklists and reminders

To add a checklist item, append `- [ ] item` at the end of that checklist,
keeping its formatting and adding no extra blank lines. Besides `[ ]` and
`[x]`, Meno draws `[/]` as in progress and `[-]` as cancelled; any other
character in the box is plain text.

A reminder is one token at the end of a line:

```
- [ ] Pay rent (@2026-10-01, every month)
- [ ] Call Sam about the offer (@2026-09-15 2:00 PM)
Standup notes (@2026-09-14 09:30, every weekday)
- [ ] Water the plants (@2026-11-02, every week, snoozed to 2026-11-04)
- [ ] Change the filter (@2025-03-01, every month, done 2026-10-01)
```

- Date is always `YYYY-MM-DD`; work out "tomorrow" etc. yourself and never
  write a relative word in the token. Time is optional local time with
  two-digit minutes, 24-hour or 12-hour with AM/PM — follow the note's other
  reminders, else 12-hour.
- A repeat is exactly one of: `every day`, `every weekday`, `every week`,
  `every month`, `every year`, `every N days|weeks|months|years`,
  `every week on Mon, Thu`, `every 2 weeks on Tue`, `every month on the 1st`,
  `every month on the first Monday` (first–fourth or last). Anything else
  silently won't alert; say which nearest form you used.
- For a repeat, the date is the first occurrence and must match the rule.
- Remind later (snooze): a one-off gets a new date. A repeat never has its
  date moved, since the repeat counts from it; end the token with
  `, snoozed to YYYY-MM-DD` (time optional, same clock) after the repeat.
  It stays quiet until then, alerts then, then repeats as before. One snooze
  per token; delete the clause to undo.
- Completing: tick `[ ]` or `[/]` → `[x]`. For a repeat don't tick it and
  never move its date: after the repeat write `, done YYYY-MM-DD` with the
  latest occurrence that has come due (today counts once its time passes, or
  all day without one), replacing any `done`, and delete any snooze. If
  nothing is due since the last `done`, use the next occurrence (done early).
  Plain repeating lines work the same way. Order: repeat, done, snooze.
- One token per line; to change or remove a reminder, edit only the token.

Reminders alert on the user's iPhone. Meno's Reminders list gathers every
dated line across the vault, so a reminder needs no other bookkeeping.
