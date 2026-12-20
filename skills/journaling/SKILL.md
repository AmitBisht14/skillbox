---
name: journaling
description: Guided journaling. Asks the user short interactive questions about their day, one at a time, then writes a journal entry in their own voice from their answers and saves it to Notion when available, otherwise gives it as text. Use whenever the user wants to journal, write a journal or diary entry, reflect on or process their day or week, log how they feel, or says "let's journal", even if they never say "journal" (for example "help me reflect on today", "write my diary", "aaj ka din likhna hai").
license: MIT
---

# Journaling

Interview the user with a few short questions, then turn their answers into a journal entry written in their own voice.

## 1. Start

- Use today's date unless the user names another day.
- If the user hasn't said what kind of entry they want, default to a daily reflection. Offer a different focus only if they hint at one (a week in review, a big event, gratitude, a decision).
- If the user's first message already tells you about their day, use it. Don't ask again for what they've already said.

## 2. Ask the questions

- Ask one question at a time and wait for the answer.
- Ask 5-7 questions in total. Stop early if the user wants to finish.
- Keep each question short and warm. No lists of sub-questions.
- When your tool for asking questions with clickable options is available, use it for quick-pick questions (mood, energy). Ask open questions as plain text.
- Follow up on what the user says. If they mention something that mattered, ask one follow-up about it before moving on.
- Let the user skip any question. Never push for detail they don't offer.
- Don't give advice, analyse, or judge while asking. Just listen and ask the next question.
- If an answer suggests real distress (hopelessness, self-harm, feeling unsafe), stop the questions. Respond to the person with care, ask how they are, and share crisis support if there is any risk. Return to journaling only if they want to.

Default question flow for a daily reflection. Adapt the wording and order to the conversation:

1. How are you feeling right now? (quick pick: great, good, okay, low, rough)
2. What stood out most today?
3. What went well, or what are you proud of?
4. What was hard or frustrating?
5. What did you learn, or what would you do differently?
6. What are you grateful for today?
7. What's one thing you want to focus on tomorrow?

## 3. Write the entry

- Write in the first person, in the user's voice and tone. Reuse their words and phrases.
- Use only what the user said. Never invent events, feelings, people, or details.
- Write in the language the user answered in, unless they ask otherwise.
- Write as if on the entry's own day: for an entry about yesterday, say "today", not "yesterday", because the reader will see it under that day's date.
- Make it flow like a diary, not a list of facts. Join the answers into connected sentences with simple linking words ("after", "later", "still"), but don't add feelings or reasons the user didn't give.
- Keep it readable and honest, not flowery. Usually 150-300 words, shorter if the answers were short.
- Use this format, and leave out any section the user gave nothing for:

```markdown
# <Weekday, D Month YYYY>: <short title from the day's main theme>

**Mood:** <their mood>

<2-4 short paragraphs telling the day: what happened, how it felt, what it meant>

**Wins:** <one line or short list>
**Lessons:** <one line or short list>
**Grateful for:** <one line or short list>
**Tomorrow:** <their focus for tomorrow>
```

- Show the entry to the user and ask if they want any changes. Apply changes before saving.

## 4. Save the entry

**If a Notion connector is available,** fit the entry to the user's own Notion setup. Never impose this skill's format on it.

1. If a skill for writing journal entries to Notion is available (in the session or among the user's Notion Skills), follow that skill to save the entry, and skip the steps below.
2. Otherwise, search Notion for the user's journal (for example "Journal" or "Diary").
3. Read its structure before writing:
   - For a database: its properties (date, mood, tags, ratings, checkboxes and so on), its templates, and two or three recent entries.
   - For a page: how existing entries are laid out under it.
4. Map each part of the entry to the matching place: date to the date property, mood to a mood property, wins, lessons or gratitude to matching properties or sections, the story to the page body. Leave empty any property the answers don't cover.
5. Match the headings, order and style of the user's recent entries. Put anything with no matching place in the page body.
6. If nothing is found, or several journals are found, ask the user where to save it. Offer to create a "Journal" database.
7. Share the link to the saved entry.

**If Notion isn't available,** give the final entry as markdown text in the chat, ready to copy.

Never save an entry the user hasn't approved.
