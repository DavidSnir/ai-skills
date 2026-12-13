# swipe-decisions

One card at a time. Swipe right to approve, left to ask for a change. Buttons and arrow keys on desktop, Back to undo.

All decks live in one artifact called **Decision Decks**, grouped by project. Answers save to the artifact's database, so Claude can read them in any session. Black, white and gray; green is approve; red marks what matters.

Ask Claude: "Make a swipe deck for these decisions in project Acme: ..." Then tell Claude when you are done and it reads your answers.

Answers are visible to anyone you share the artifact with. Only the `DECKS` array in `template.html` changes between decks. See `SKILL.md` for the deck format.
