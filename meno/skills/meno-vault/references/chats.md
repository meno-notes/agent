# Ask AI's chats

Each conversation is one file in the chats folder, named by its UTC start time,
so the newest is the last name in sorted order. Every line is one JSON record
whose `record` field says what it is:

- `header`: the chat's `title` and settings; if there are several, the last wins.
- `shown`: a message as the person saw it, with `role` (`user`, `assistant`,
  or `failure`), `text`, and `writtenAt`. Read these to answer what was asked
  or said.
- `retracted`: the `id` of a `shown` message taken back; skip that message.
- `transcript` and `timing`: the model's own copy, with tool calls, and how
  long turns took. Skip them.

Read only: never edit or delete a chat file.
