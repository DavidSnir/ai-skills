# swipe-decisions

A Claude skill that turns decisions and approvals into Tinder-style swipe cards, kept in one shared artifact.

- One card at a time. Swipe right to approve, left to ask for a change. Buttons and arrow keys work on desktop. Back brings the last card back.
- All decks live in one artifact called **Decision Decks**. The home screen groups them by project and shows progress.
- Answers save to the artifact's database, so Claude can read them in any session without copy and paste. Answers also sync across your devices.
- Black, white and gray. Green means approve. Red marks what matters.

## Install

Needs Claude Code with Artifacts.

```sh
git clone https://github.com/DavidSnir/swipe-decisions ~/.claude/skills/swipe-decisions
```

Restart Claude Code, or run `/swipe-decisions`.

## Use

Ask Claude something like:

> Make a swipe deck for these decisions in project Acme: pick a launch date, approve the rollout steps, confirm the pricing change.

Claude builds the deck and adds it to your Decision Decks artifact (or creates the artifact the first time). Swipe through the cards. Then tell Claude you are done and it reads your answers from the artifact.

## Files

- `SKILL.md`: instructions Claude follows, plus the deck format.
- `template.html`: the page. Only the `DECKS` array near the top of the script changes between decks.

## Notes

- Answers show to anyone you share the artifact with. Keep it private if the decks are sensitive.
- Answers are also saved in each viewer's browser, per deck id.
