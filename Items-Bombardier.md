<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: bombardier -->

# Bombardier items

An **earned subclass**, opened by Alchemist 3.

> Throws bombs at range. Each one leaves a hazard on the ground where it lands, and a blast sets off any other bomb near it.

**16 items** — [Utility](#utility) 6 · [Abilities](#abilities) 5 · [Consumables](#consumables) 5

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_firewalkers_wraps" id="utility_firewalkers_wraps"></a>**Firewalker's Wraps**<br>Fire on the ground does not harm you, and the tile you step off catches fire. Increase damage by 3 while in fire.<br>`utility_firewalkers_wraps` | — | — | **Emberwalk** — Fire and molten gold on the ground do not harm you.<br>**Fire-Fed** — Increase damage by 3 while standing in fire. | — | `boots` `fire` | 7 | Rift only | [Goblin Firebrand](Bestiary-Humanoid#goblin-firebrand) | — |
| <a name="utility_last_breath" id="utility_last_breath"></a>**Last Breath**<br>When you fall, you burst in flame: fire damage to every body within 2.<br>`utility_last_breath` | — | — | **Death Throes** — When it dies, it explodes: fire damage to every body within 3, its own side included. | — | `charm` `fire` | 15 | Rift only | — | — |
| <a name="utility_reactive_salts" id="utility_reactive_salts"></a>**Reactive Salts**<br>Your bombs leave reaction ground: ice leaves Chilled, lightning leaves Wet, acid and oil leave Oiled.<br>`utility_reactive_salts` | Skill 1 | — | **Reactive Blasts** — Your bombs leave reaction ground: ice leaves Chilled, lightning leaves Wet, acid and oil leave Oiled. | [Chilled](Statuses#status_chilled)<br>[Oiled](Statuses#status_oiled)<br>[Wet](Statuses#status_wet) | `charm` | 5 | Found | — | — |
| <a name="utility_the_climbing_flame" id="utility_the_climbing_flame"></a>**The Climbing Flame**<br>A burning foe you hit without standing beside it is dragged a tile toward you.<br>`utility_the_climbing_flame` | — | — | **Climbing Flame** — A burning foe you hit at range is dragged a tile toward you. | [Burn](Statuses#status_burn) | `charm` `fire` | 4 | Found | • [Goblin Bombardier](Adventurers#bombardier) *(carried)*<br>• [Whirl Elemental](Bestiary-Elemental#whirl-elemental) | — |
| <a name="utility_far_mark" id="utility_far_mark"></a>**The Far Mark**<br>Every ability reaches 1 tile further. Lowers damage by 3 against adjacent foes.<br>`utility_far_mark` | — | — | — | — | `trinket` | 12 | Found | — | rewrites a rule: abilityRange, contactPenalty |
| <a name="utility_short_fuse" id="utility_short_fuse"></a>**The Short Fuse**<br>Sets off every charge you have planted, at once.<br>`utility_short_fuse` | Damage 2 | Yourself · 9 stamina · speed 5 | — | — | `signature` `impact` | 3 | Signature relic | — | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| <a name="ability_bile_sac" id="ability_bile_sac"></a>**Bile Sac**<br>Spews bile over a widening cone, dealing damage and inflicting Acid.<br>`ability_bile_sac` | Damage 8 → 18 | Tile · reach 1 · cone 3 · 10 stamina · speed 5 | [Acid](Statuses#status_acid) | `acid` `physical` | 3 | Rift only |
| <a name="ability_blast_charge" id="ability_blast_charge"></a>**Blast Charge**<br>Buries powder on a tile. The first foe across it sets off damage in area.<br>`ability_blast_charge` | — | Tile · reach 3 · 12 mana · speed 4 | — | `trap` `fire` | 7 | 390g |
| <a name="ability_powder_keg" id="ability_powder_keg"></a>**Powder Keg**<br>Sets down an explosive barrel. Anything that hits it sets off a blast around it.<br>`ability_powder_keg` | — | Tile · reach 3 · 12 mana · speed 5 | — | `fire` `explosive` | 4 | 255g |
| <a name="ability_the_floor_gives_way" id="ability_the_floor_gives_way"></a>**The Floor Gives Way**<br>Hide a mine on a tile. The first foe to step on it falls through: heavy damage, and Rooted.<br>`ability_the_floor_gives_way` | — | Tile · reach 3 · 14 mana · speed 4 | — | `trap` `impact` | 15 | Rift only |
| <a name="ability_held_reaction" id="ability_held_reaction"></a>**The Held Reaction**<br>Channeled: increase damage the longer it is held; past the safe window it bursts on you.<br>`ability_held_reaction` | Damage 12 → 22 | Tile · reach 4 · square 1 · 12 mana · speed 4 · wind-up 2–6 | — | `fire` `explosive` | 10 | 520g |

## Consumables

| Item | Stats | Use | Statuses | Stack | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | :--: | --- | --- |
| <a name="consumable_acid_bomb" id="consumable_acid_bomb"></a>**Acid Bomb**<br>Inflicts Acid in area.<br>`consumable_acid_bomb` | Damage 6 → 16 | Tile · reach 3 · square 1 · 5 stamina · speed 4 | [Acid](Statuses#status_acid) | 9 | `acid` | 13 | 260g | — |
| <a name="consumable_ice_bomb" id="consumable_ice_bomb"></a>**Ice Bomb**<br>Inflicts Frozen in area.<br>`consumable_ice_bomb` | — | Tile · reach 3 · square 1 · 5 stamina · speed 4 | [Frozen](Statuses#status_freeze) | 9 | `ice` | 15 | 295g | — |
| <a name="consumable_lightning_bomb" id="consumable_lightning_bomb"></a>**Lightning Bomb**<br>Inflicts Stun in area.<br>`consumable_lightning_bomb` | — | Tile · reach 3 · square 1 · 5 stamina · speed 4 | [Stun](Statuses#status_stun) | 9 | `lightning` | 11 | 225g | — |
| <a name="consumable_puffball" id="consumable_puffball"></a>**Puffball**<br>Inflicts Swoon in area.<br>`consumable_puffball` | — | Tile · reach 3 · square 1 · 4 stamina · speed 4 | [Swoon](Statuses#status_swoon) | 9 | `poison` | 3 | Rift only | • [Swooncap Puffer](Bestiary-Demon#swooncap-puffer)<br>• [Swooncap Thurifer](Bestiary-Demon#swooncap-thurifer)<br>• [Swooncap Verger](Bestiary-Demon#swooncap-verger) |
| <a name="consumable_unmasking_powder" id="consumable_unmasking_powder"></a>**Unmasking Powder**<br>Throw: every foe in a 3×3 is stripped of any shape it wears and Halted for a turn.<br>`consumable_unmasking_powder` | — | Tile · reach 3 · square 1 · 5 stamina · speed 4 | [Halted](Statuses#status_halted) | 9 | — | 12 | Rift only | **[The Many Faced One](Bestiary-Humanoid#the-many-faced-one)**<br>Envy general, #3 in the queue |

