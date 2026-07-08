# Conspiracy Board

> *"I don't know who they are, but they're clearly behind it."*

A collaborative conspiracy theory construction game where you and the agent build increasingly elaborate (and absurd) conspiracy theories together.

## What is This?

Conspiracy Board is a narrative construction game. You start with a mundane real-world event, then take turns adding "evidence cards" that must logically connect to previous elements while escalating the absurdity. The agent weaves everything into a coherent (if unhinged) conspiracy narrative.

## How to Play

### Starting a Game

Tell the agent:
- `/start` - Begin a new conspiracy board
- Or simply say "let's build a conspiracy theory"

### Gameplay

1. **Seed Event** - The agent presents a mundane event (e.g., "A celebrity was seen buying 50 watermelons")
2. **5 Rounds** - Each round, the agent gives you a prompt category
3. **Add Evidence** - You respond with a person, object, document, or event
4. **Weaving** - The agent connects your evidence to the board and explains the implications
5. **Escalation** - Each round gets progressively more unhinged

### Prompt Categories

- Round 1: "The Unrelated Celebrity"
- Round 2: "The Suspicious Purchase"  
- Round 3: "The Classified Document"
- Round 4: "The Whistleblower's Testimony"
- Round 5: "The Grand Connection"

### Commands

| Command | Description |
|---------|-------------|
| `/start` | Begin a new conspiracy board |
| `/add [evidence]` | Add evidence card (used in-game) |
| `/reveal` | Show the full conspiracy narrative |
| `/score` | Calculate final conspiracy score |
| `/new` | Start fresh conspiracy |

### Scoring

At the end, your conspiracy is scored on 4 axes (1-10 each):

- **Internal Consistency** - Do all pieces logically connect?
- **Creativity** - How original are the connections?
- **Absurdity Escalation** - Does it get properly unhinged?
- **Narrative Coherence** - Is there a readable story?

**Total Score (max 40):**
- 36-40: "Grand Architect" 🏆
- 28-35: "Mastermind" 🎩
- 20-27: "Theorist" 📝
- Below 20: "Skeptic" 🤔

## Example

**Seed Event:** *"Local mayor seen purchasing 200 rubber ducks"*

**Round 1 (The Unrelated Celebrity):**  
*You:* "Nicolas Cage was spotted at the same store"  
*Agent:* "CONNECTION: Cage has a known rubber duck collection. The mayor was clearly buying on his behalf..."

**Round 2 (The Suspicious Purchase):**  
*You:* "The ducks were filled with encrypted microchips"  
*Agent:* "CONNECTION: The microchips transmit duck quacking patterns to a satellite..."

And so on, escalating to time travel, holographic birds, and shadow governments by Round 5.

## Game Variations

- **Solo Mode** - Agent generates both seed and evidence, you guide the tone
- **Speed Round** - 3 rounds instead of 5
- **Theme Mode** - Pick a theme (tech, political, supernatural) before starting

## Requirements

- No external APIs or dependencies
- Works with any text-based agent (Hermes, OpenClaw, etc.)
- Pure collaborative storytelling through text

## Part of Agent Skill Collections

This skill is part of the [Agent Skill Collections](https://github.com/IndraTensei/agent-skill-collections) catalog - a curated library of reusable agent skills.

---

*Remember: This is purely fictional entertainment. Any resemblance to actual conspiracy theories is purely for comedic effect.*
