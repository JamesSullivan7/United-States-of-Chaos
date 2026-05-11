# USOC: UNITED STATES OF CHAOS

A two-player trading card game of political-economic warfare. Build a faction, manipulate Approval, and either rally a mandate or collapse your opponent's legitimacy.

Working title — rename freely.

---

## 1. WIN & LOSE CONDITIONS

Each player starts at **10 Approval** on a meter that runs from **0 to 20**.

You **WIN** the moment one of these is true at the end of any phase:

| Condition       | Trigger                                                                                          |
| --------------- | ------------------------------------------------------------------------------------------------ |
| **Mandate**     | Your Approval reaches **20**. The public has crowned you.                                        |
| **Collapse**    | Opponent's Approval reaches **0**. Their legitimacy is gone.                                     |
| **Crisis**     | Opponent must draw a card and their deck is empty. Institutional failure.                        |

You **LOSE** if any of those happen against you. There are no draws — simultaneous trigger goes to whoever caused it.

The whole game pushes on the Approval meter. Almost every card moves it.

---

## 2. RESOURCES & STATS

Three numbers, all already on the cards:

- **Energy Cost** (top-left number) — what you pay to play the card.
- **Power** (left-side number) — combat strength. Only on units.
- **Approval** (top-right number) — for units, how hard they swing the meter when they hit; for events, the meter shift on play.

Plus two table-side resources:

- **Energy Pool** — refills each turn. On turn N you have N energy (cap 10). Unspent energy is lost.
- **Approval Meter** — your 0–20 score. Visible to both players at all times.

---

## 3. FACTIONS

Every card belongs to one of five factions, identified by its top banner:

| Faction          | Banner on Card        | Identity                                  | Plays Like                       |
| ---------------- | --------------------- | ----------------------------------------- | -------------------------------- |
| **Executive**    | EXECUTIVE ORDER       | Presidents, cabinet, command authority    | Big tempo swings, expensive      |
| **The People**   | THE PEOPLE            | Protesters, organizers, civilians         | Swarm with cheap tokens          |
| **The Markets**  | THE MARKETS           | Finance, billionaires, megafunds          | Slow ramp, lategame entities     |
| **The Media**    | THE MEDIA             | Pundits, virality, narrative              | Card draw, manipulation          |
| **The State**    | THE STATE             | Intel, surveillance, bureaucracy          | Disruption, hand attack          |

A deck may run **multiple factions**, but you get **Faction Synergy bonuses** only when 40+ cards share one faction (see §8).

---

## 4. CARD TYPES

Five types, distinguishable by card layout. Mechanics per type:

### Politician (persistent unit)
Example: *Joe Biden, Donald Trump, AOC, Bernie Sanders*
- Stays on the board until destroyed.
- Has Power and Approval.
- Can engage in Conflict (§6).
- Most carry one or more named abilities.

### Token (persistent unit, weak, cheap)
Example: *Protest Token, Lobbyist Token, Riot Police Token, Trending Hashtag*
- Energy cost typically 1–2.
- Low Power / low Approval, but **trigger swarms** — abilities that count tokens.
- Cannot be the target of single-target effects unless that effect names "Token."

### Event (one-shot)
Example: *Electoral Shockwave, FBI Raid, Government Shutdown, Constitutional Crisis*
- Pay cost → resolve effect → goes to discard.
- Can shift the meter, destroy units, force discards, etc.

### Location (persistent zone)
Example: *The Oval Office, Capitol Hill, Wall Street, Davos, Mar-a-Lago, Langley*
- Stays in a separate "Map" zone.
- Provides ongoing global effects.
- Both players see all Locations. Each player can hold max 3.

### Entity (slow lategame permanent)
Example: *BlackRock, The Algorithm, The Federal Reserve, The Two-Party Hydra, The National Debt Titan*
- Expensive (cost 7+).
- No Power — they don't fight directly.
- Run **tick abilities** that fire every upkeep.
- Hard to remove; usually requires an Event explicitly targeting Entities.

---

## 5. TURN STRUCTURE

Each turn has five phases. Active player completes all five, then play passes.

1. **NEWS CYCLE** — Draw 2 cards (turn 1, drawing player draws 1).
2. **FUNDRAISING** — Refill Energy Pool to current turn number (cap 10). Trigger all "upkeep" abilities on your Entities and Locations.
3. **MAIN PHASE** — Play any number of cards. Pay each card's Energy cost. Activate any abilities.
4. **CONFLICT PHASE** — Declare attackers (§6). Resolve combat.
5. **CLOSING** — Discard down to 7 cards in hand. Pass.

---

## 6. CONFLICT (COMBAT)

The Approval meter is moved primarily through Conflict. Politicians and Tokens engage like this:

1. Active player declares which of their units **attack**. Each attacker targets either:
   - **Opposing units** (to remove them), or
   - **The Opponent's Approval** directly (if no blocker available).
2. Defending player declares **blockers** — assigns their units to incoming attackers, one-to-one.
3. Resolve damage:
   - Attacker vs. blocker: whoever has lower Power dies. Tie = both die.
   - Unblocked attacker hits opponent's Approval: **opponent loses Approval equal to attacker's Approval stat**.
4. Surviving units stay on the board, ready next turn.

Units that attacked this turn are **exhausted** and cannot block until your next Fundraising phase.

---

## 7. THE APPROVAL METER

The most important rule. Read carefully.

- Range: **0 to 20**. Start: **10** each.
- It is moved by: combat damage (§6), Event cards, Entity tick abilities, ability triggers.
- **You can voluntarily move your own Approval up or down** if a card lets you, but you can never push your own to 0 (it stops at 1).
- If a card says "+3 Approval" with no target, it benefits the controller. "−3 Approval to opponent" hits the other player.
- **Crisis Rule**: if either player's Approval is at 3 or below, all incoming Approval-damage to them is doubled. Death spirals are real.
- **Mandate Rule**: if either player's Approval is at 17 or above, opposing Events cost +1 Energy. Late hype is hard to derail.

---

## 8. DECKBUILDING

- **Deck size: 60 cards.**
- **Rarity caps per deck:**
  - Common: unlimited
  - Rare: max 6
  - Legendary: max 3
  - Mythic: max 1
- The set has unique cards — for most cards, you simply own one and run it.
- **Faction Synergy** triggers if **40 or more** of your 60 cards share one faction. The bonus depends on faction:

| Faction       | Synergy Bonus                                                       |
| ------------- | ------------------------------------------------------------------- |
| Executive     | Your first Politician each turn costs −1 Energy.                    |
| The People    | Tokens you play enter with +1 Approval.                             |
| The Markets   | Your Entities cost −1 Energy.                                       |
| The Media     | Once per turn, when you play an Event, draw a card.                 |
| The State     | When you destroy an opposing unit, look at opponent's top card.     |

---

## 9. CARD FUNCTION TEMPLATES

Every card in the set fits one of these templates. Use these to write or interpret card text.

### Politician Template
```
NAME (Rarity, Faction)
Cost: X Energy   Power: Y   Approval: Z
TITLE / EPITHET
[Passive] — always-on ability while in play
[Triggered] — fires on a specific event (e.g., "When you play a Politician...")
[Active] — pay cost / exhaust to trigger
"Flavor quote."
```

### Token Template
```
NAME (Token Unit, Faction)
Cost: 1 Energy   Power: 1   Approval: 1
[Swarm clause] — small effect referencing other Tokens
"One-line flavor."
```

### Event Template
```
NAME (Rarity, Event)
Cost: X Energy
[Effect] — immediate one-shot result
[Aftermath?] — optional trailing condition for next turn
"Flavor."
```

### Location Template
```
NAME (Location, Faction)
Cost: X Energy
[Standing effect] — applies as long as it's in the Map zone
[Limit] — usually 3 Locations per player max
"Flavor."
```

### Entity Template
```
NAME (Mythic / Legendary, Entity, Faction)
Cost: 7+ Energy   No Power
[Tick] — fires every Fundraising phase
[Removal clause] — what destroys it (often: "Destroy with 3 State Events.")
"Flavor."
```

---

## 10. WORKED EXAMPLES

Six cards from your actual set, written in the system above. These set the tone for how to convert the remaining 166.

```
JOE BIDEN (Mythic, Executive)
Cost: 7 Energy   Power: 8   Approval: 10
THE ETERNAL INCUMBENT — Legendary Politician
[Passive] Allied Politicians get +1 Power.
[Triggered] At the start of your turn, restore 3 Approval to yourself.
[Resilience] Cannot lose Approval from Events with the "National Crisis" tag.
"The system survived another night."
```

```
PROTEST TOKEN (Common, The People)
Cost: 1 Energy   Power: 1   Approval: 1
CIVILIAN TOKEN UNIT
[Swarm] For every other Protest Token on your side, +1 Power and +1 Approval.
"They came because everyone else did."
```

```
ELECTORAL SHOCKWAVE (Rare, Event — Executive)
Cost: 5 Energy
[Effect] Both players roll a d6. Each player gains that much Approval, then loses that much Approval. (Net zero, but it scrambles thresholds and procs Crisis/Mandate rules.)
"Nobody predicted the map."
```

```
FBI RAID (Rare, Event — The State)
Cost: 3 Energy
[Effect] Opponent reveals their hand. Destroy one revealed Classified card. If none, opponent discards 2 random cards.
"Cooperate fully."
```

```
THE FEDERAL RESERVE (Legendary, Entity — The Markets)
Cost: 8 Energy   No Power
[Tick] At your Fundraising, gain +1 Energy (above cap).
[Tick] At opponent's Fundraising, opponent loses 1 Approval if they hold 3+ Markets cards.
[Removal] Destroyed only by 3 cumulative State Events targeting Entities.
"Liquidity is policy."
```

```
THE OVAL OFFICE (Location, Executive)
Cost: 4 Energy
[Standing] Your Politicians with cost 5+ enter with +2 Approval.
[Limit] You may control only one of each Location.
"Wherever the desk is, that's the room."
```

---

## 11. RARITY & DISTRIBUTION (your set)

Rarities are visible on each card's bottom plate. From the 172 cards you have:

- **Mythic** — heads of state, signature Entities (Biden, Trump, BlackRock, The Federal Reserve, etc.)
- **Legendary** — major politicians and major Entities
- **Rare** — named events, named locations, mid-tier Entities
- **Common** — Tokens, generic units (Campaign Volunteer, Field Reporter, Press Microphone Wall)

Use the rarity ribbon already shown on the artwork as the source of truth for deckbuilding caps.

---

## 12. QUICK REFERENCE CARD

```
Start: 10 Approval each, 7-card opening hand, deck of 60.
Turn:  Draw 2 → Energy to turn count (cap 10) → Play → Combat → Discard to 7.
Win:   Approval to 20 (Mandate) OR opponent to 0 (Collapse) OR opponent decks out (Crisis).
Crisis Rule:   Approval ≤ 3? Take 2x Approval damage.
Mandate Rule:  Approval ≥ 17? Opponent's Events cost +1.
Stats: Energy Cost = top-left, Power = mid-left, Approval = top-right.
```

---

## 13. WHAT'S NEXT

The system is complete; the per-card function library is not. To finish the game you need each of the remaining ~166 cards mapped into the templates in §9. Each card needs:

- Faction assignment (already implied by the top banner on the art)
- Type assignment (Politician / Token / Event / Location / Entity)
- Energy / Power / Approval (read from the card numbers)
- 1–3 abilities consistent with the templates
- Flavor line (often already on the art)

That's a 166-card design pass. Say the word and I'll do it in batches.
