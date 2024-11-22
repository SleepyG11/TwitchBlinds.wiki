When enabled in settings, Chat Booster ticker can be applied on Booster packs.
Effect depends on Booster Pack type.

## Standard Pack
Chan can select 1 out of 4 playing cards to add to deck.

Command usage: `target <card position>`, once per chatter.

- Skipping Booster Pack cannot prevent card adding
- Cards guaranteed to have enhancements
- Editions are 3 times more common
- Seals are 3 times more rare, only vanilla can appear _(will be fixed in future)_

## Arcana/Spectral Packs
One of the following modes will be selected:
1. ### Target for consumable
    Chat will get one consumable card. 85% for Tarot card, 15% for Spectral card. Consumables that requires targets can only be selected.
    For example, `Hermit`, `Emperor`, `Incantation`, `Immolate` cannot appear, but `Hanged Man`, `Sun`, `Dejavu`, `Medium` can.

    Then, chat can vote for cards in hand. Max possible amount of cards will be selected as targets for consumable, prioritizing most-voted.

    Command usage: `target <card position>`, once per chatter.

    - Skipping Booster Pack cannot prevent interaction

2. ### Consumable to use
    Chat can vote for 1 out of 4 consumables to use. Each consumable are 85% Tarot card, 15% Spectral card. In ante 3+, `Hex` and `Ankh` cannot appear.
    If selected consumable required targets, max possible amount of cards will be selected randomly.

    Command usage: `target <card position>`, once per chatter.

    - Skipping Booster Pack cannot prevent interaction
    - Consumable will be used even if in normal circumstances it can't. For example, `Judgement` or `Wraith` will be used even when no available Joker slots.
