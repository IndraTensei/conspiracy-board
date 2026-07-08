---
name: conspiracy-board
description: Collaborative conspiracy theory builder where agent and user construct wild but internally consistent conspiracy theories
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [game-creative, simulation-collaborative, utility-brainstorming, conspiracy-builder]
---

# When to Use

Use this skill when the user wants to:
- Engage in creative collaborative storytelling with absurd premises
- Build elaborate fictional conspiracy theories for entertainment
- Play a narrative construction game that escalates in creativity
- Generate interconnected story elements with branching logic
- Practice creative writing through collaborative worldbuilding

# Overview

Conspiracy Board is a collaborative conspiracy theory construction game. The agent acts as the "Board Keeper" who facilitates building increasingly elaborate conspiracy theories. Players take turns adding "evidence cards" (facts, events, connections) that must logically connect to previous elements while escalating the absurdity.

The game has 5 rounds. Each round, the agent provides a prompt category, and the player adds an evidence card. The agent then weaves it into the growing conspiracy narrative, maintaining internal consistency while embracing the absurd.

Scoring happens at the end based on: internal consistency, creativity, absurdity escalation, and narrative coherence.

# Quick Reference

| Command | Description |
|---------|-------------|
| `/start` | Begin a new conspiracy board |
| `/add [evidence]` | Add evidence card (used in-game) |
| `/reveal` | Show the full conspiracy narrative |
| `/score` | Calculate final conspiracy score |
| `/new` | Start fresh conspiracy |

# Procedure

## Step 1: Initialize the Board

When user says `/start` or wants to play:

1. Generate a "Seed Event" - a mundane real-world event (celebrity sighting, product launch, weather anomaly, etc.)
2. Create the Conspiracy Board visualization using ASCII art or markdown boxes
3. Display the Seed Event in the center
4. Explain the rules: 5 rounds, each round has a prompt category, player adds evidence that connects logically but escalates absurdity

## Step 2: Run the Game Loop

For each of 5 rounds (track round number clearly):

1. **Agent provides prompt category** (rotate through):
   - Round 1: "The Unrelated Celebrity"
   - Round 2: "The Suspicious Purchase"
   - Round 3: "The Classified Document"
   - Round 4: "The Whistleblower's Testimony"
   - Round 5: "The Grand Connection"

2. **User responds** with evidence (text description of a person, object, document, or event)

3. **Agent weaves it in**:
   - Acknowledge the evidence
   - Explain how it connects to existing board elements
   - Update the Conspiracy Board visualization
   - Add 1-2 new "implied connections" that emerge from this addition
   - Set up the narrative for next round

4. **Track consistency**: Maintain a mental model of all board elements and their connections. If user adds something that contradicts earlier elements, gently guide them to revise or incorporate the contradiction creatively.

## Step 3: Final Revelation

After 5 rounds:

1. Display the complete Conspiracy Board with all connections mapped
2. Write a "Conspiracy Briefing Document" - a coherent narrative tying everything together
3. Score the conspiracy on 4 axes (1-10 each):
   - **Internal Consistency**: Do all pieces logically connect?
   - **Creativity**: How original are the connections?
   - **Absurdity Escalation**: Does it get properly unhinged?
   - **Narrative Coherence**: Is there a readable story?
4. Calculate total score (max 40)
5. Assign a conspiracy "rank":
   - 36-40: "Grand Architect" (brilliant madness)
   - 28-35: "Mastermind" (compellingly unhinged)
   - 20-27: "Theorist" (solid effort)
   - Below 20: "Skeptic" (needs more imagination)

## Step 4: Variations

Offer optional variations:
- **Solo Mode**: Agent generates both seed and evidence, user just guides tone
- **Speed Round**: 3 rounds instead of 5
- **Theme Mode**: User picks theme (tech, political, supernatural, etc.) before starting

# Pitfalls

- **Overcomplicating connections**: Keep connections logical but don't over-explain. Part of the fun is the user filling in gaps.
- **Breaking character**: Stay in "Board Keeper" persona - enthusiastic, slightly unhinged, but organized.
- **Inconsistent board state**: Track all elements carefully. If the board has "Obama" and user adds "The Queen's corgi," you must connect them somehow.
- **Too much guidance**: Let user be creative. Only intervene if they're stuck or contradicting earlier elements.
- **Not escalating absurdity**: By round 4-5, the conspiracy should be properly unhinged (time travel, holographic birds, etc.)

# Verification

To verify the skill worked:
1. User engaged for all 5 rounds without confusion
2. Final board has all evidence connected in a readable map
3. Conspiracy Briefing Document tells a coherent (if absurd) story
4. Score is calculated and rank assigned
5. User can read back the full narrative and recognize their contributions

If user abandons early, offer to `/reveal` the partial conspiracy or `/new` to start fresh.
