---
name: questions-to-do-list
description: Keeps a per-chat checklist of open questions from both sides, updated every turn, struck out only after the user confirms. Use when questions are pending, a list exists, or the user asks what is open.
---

# Questions to-do list

Keep one living checklist of the open questions in this conversation: questions Claude asked the user, questions the user asked Claude, and anything waiting on a reply. The point is that nothing raised in a long chat gets quietly lost, so the check has to happen on every turn, not only when the user asks.

## When to start the list

Start it when the first question appears that is not settled in the same exchange, or when the user asks for the list. Do not start one for a single question that is answered straight away, because a list for one settled fact is noise.

When you create it, say so in one short line at the end of the reply and say where it is, so the user knows it exists. After that, stay quiet about it except as described under "In the reply".

Once a list exists, run the check below on every turn until the conversation ends, even when the new message seems unrelated. Unrelated messages often answer an old item in passing.

## Check on every turn

Before finishing each reply:

1. **Read the current list.** Work from the list itself, not from memory, because memory drifts over a long chat.
2. **Compare the latest exchange with every open item.** Check both the user's message and your own reply. One message can answer several items, or an item from much earlier.
3. **Judge each item:**
   - *Answered*: the exchange settles what was asked. Ask the user to confirm it, unless the user's own words already confirm it (see below). If the only answer so far is your own recommendation on something the user has to decide, wait for them to react before asking.
   - *Partly answered*: keep it open and reword the line to say what is still missing.
   - *Not answered*: leave it alone. Touching on the topic, or "maybe" and "let me think", is not an answer.
4. **Apply confirmations.** Strike out items the user has just confirmed.
5. **Add new questions** from this exchange, from either side. If one is already listed in other words, update that line instead. Skip a question you answer fully in the same reply, as you would before a list exists. Add it only if your answer leaves something unknown or something for the user to decide.
6. **Save the list** if anything changed. Do not ask permission to add or reword items.

## Never strike out without confirmation

The user decides when a question is closed. Your own recommendation or answer does not close a question the user has to decide, however good it is.

When an item looks answered, ask first, naming the question and the answer you understood:

> "Where should the file live?" looks answered: one doc per chat. Shall I strike it out?

- Group several into one short confirmation at the end of the reply.
- Strike out only on a clear yes that refers to that item. Silence or a change of topic is not a yes.
- If the user clearly states a decision on an item in their own words, such as "let's go with South Goa", "March works for me" or "March is final", that is the confirmation. Strike it out without asking, because asking again would make them say the same thing twice. Hedged words such as "maybe March" or "probably South Goa" still get the question.
- If the user directly says to close or drop an item, that is the confirmation too.
- If the user says no, keep it open and reword it to show what is missing.
- If the user ignores the confirmation, keep it open and do not ask again every turn. Ask again when the topic returns or the user reviews the list.
- The confirmation itself never becomes an item on the list.

## Where the list lives

One list per conversation, never shared between conversations. Create it once and update the same one in place:

1. In a normal chat, use a document or artifact beside the conversation.
2. If only files are available, use one Markdown file in a `docs` folder, named `questions-to-do-list-<short-topic>.md`.
3. If neither is available, show the list in the reply when it changes.

## Format

One checkbox and one plain line per item. No tags, owners, dates or priorities. Keep items in the order they were raised, and keep struck-out items as history, with the agreed answer in a few words after the struck line.

```markdown
# Questions to-do list: <topic>

- [ ] Should the list update every turn or only on request?
- [x] ~~Should it be one file per conversation?~~ Yes, one per chat.
```

Each line should make sense on its own to someone who has not read the chat.

## In the reply

Answer the user first. Do not repeat the whole list or narrate the check, because the list is there to support the conversation, not to take it over. Mention the list only to announce it once, to ask for a confirmation, or when the user asks what is open.

If the user asks to go through the open questions one by one, take them in list order and raise the next open item once the current one is confirmed.
