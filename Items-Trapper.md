<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: trapper -->

# Trapper items

An **earned subclass**, opened by Hunter 7.

> Prepares the ground before the fight reaches it. Traps are placed on tiles in advance and inflict Root or damage on whoever walks in.

**16 items** — [Utility](#utility) 7 · [Abilities](#abilities) 8 · [Consumables](#consumables) 1

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="utility_caltrop_greaves" id="utility_caltrop_greaves"></a>**Caltrop Greaves**<br>Scatters caltrops on every tile you leave: the ground behind you turns against the enemy.<br>`utility_caltrop_greaves` | Movement 1 | — | — | — | `boots` | 7 | Found | [Kobold Trapper](Adventurers#trapper) *(carried)* |
| <a name="utility_hawk_bells" id="utility_hawk_bells"></a>**Hawk Bells**<br>Invisible foes within 3 tiles of you can be targeted.<br>`utility_hawk_bells` | — | — | **Hawk Bells** — Invisible foes within 3 tiles of you can be targeted. | — | `charm` | 7 | Rift only | [Hawk](Bestiary-Beast#hawk-character_hawk) |
| <a name="utility_many_hands" id="utility_many_hands"></a>**Many Hands**<br>Each of your traps beside a target counts as a kobold for Underfoot.<br>`utility_many_hands` | — | — | **Many Hands** — Each of your traps beside a target counts as a kobold for Underfoot. | — | `trinket` | 7 | Found | [Kobold Trapper](Adventurers#trapper) *(carried)* |
| <a name="utility_the_bristling" id="utility_the_bristling"></a>**The Bristling**<br>Every 15 damage taken, sprays quills at every adjacent foe, inflicting Quilled.<br>`utility_the_bristling` | — | — | **Bristle** — Every 15 damage taken, sprays quills at every foe within 2, inflicting Quilled. | [Quilled](Statuses#status_quilled) | `pierce` | 7 | Rift only | [Manticore](Bestiary-Beast#manticore) |
| <a name="utility_patient_line" id="utility_patient_line"></a>**The Patient Line**<br>Every trap you have laid, and every trap you lay after, spreads a tile in each direction.<br>`utility_patient_line` | Skill 2 | Yourself · 10 stamina · speed 5 | — | — | `signature` `primal` | 7 | Signature relic | — |
| <a name="utility_trap_sense" id="utility_trap_sense"></a>**Trap Sense Charm**<br>Reveals hidden enemy traps near you.<br>`utility_trap_sense` | Luck 2 | — | — | — | `detect traps` | 7 | Found | • [Kobold Trapper](Adventurers#trapper) *(carried)*<br>• [Skeleton Archer](Bestiary-Undead#skeleton-archer) *(carried)* |
| <a name="utility_tremor_cord" id="utility_tremor_cord"></a>**Tremor Cord**<br>Abilities see a Rooted foe through cover.<br>`utility_tremor_cord` | — | — | **Tremor Cord** — Abilities see a Rooted foe through cover. | — | `charm` | 7 | Rift only | [The Larder Mother](Bestiary-Beast#the-larder-mother) |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="ability_bear_trap" id="ability_bear_trap"></a>**Bear Trap**<br>Sets jaws on a nearby tile: they wound and Root the first enemy to cross it.<br>`ability_bear_trap` | — | Tile · reach 3 · 10 stamina · speed 4 | — | `trap` `utility` | 7 | 300g | — | — |
| <a name="ability_deadfall" id="ability_deadfall"></a>**Deadfall**<br>Rigs a 3x3. The first foe to step in springs it: a turn later, rocks fall on the square and leave it rough.<br>`ability_deadfall` | Damage 8 → 22 | Tile · reach 3 · 6 stamina · speed 4 | — | `trap` `impact` `physical` | 7 | Rift only | [Kobold Trapwright](Bestiary-Humanoid#kobold-trapwright) | — |
| <a name="ability_fools_gold" id="ability_fools_gold"></a>**Fool's Gold**<br>Lays a false coin heap. The first foe to step on it catches Gold Fever toward the ally nearest the heap, not you.<br>`ability_fools_gold` | — | Tile · reach 3 · 4 stamina · speed 3 | — | `guile` | 7 | Rift only | [Dwarf Hornblower](Bestiary-Humanoid#dwarf-hornblower) | — |
| <a name="ability_hook_and_drag" id="ability_hook_and_drag"></a>**Hook and Drag**<br>Hook a foe within 3: pull it next to you and Root it for 1 turn.<br>`ability_hook_and_drag` | — | Enemy · reach 3 · 7 stamina · speed 3 | — | `physical` | 15 | Rift only | — | — |
| <a name="ability_sandmans_pouch" id="ability_sandmans_pouch"></a>**Sandman's Pouch**<br>Sow sand on a 3×3. Anything standing in it at the start of your next turn falls Asleep.<br>`ability_sandmans_pouch` | — | Tile · reach 4 · square 1 · 10 stamina · speed 5 · wind-up 5 | [Sleep](Statuses#status_sleep) | `earth` `magical` `relic` | 9 | Rift only | **[The Sandman](Bestiary-Elemental#the-sandman)**<br>Sloth lieutenant, #1 in the queue | cannot be stolen |
| <a name="ability_blightstake" id="ability_blightstake"></a>**The Blightstake**<br>Plants a stake that spits Poison at whatever comes nearest.<br>`ability_blightstake` | — | Tile · reach 4 · 12 stamina · speed 4 | — | `poison` | 14 | 695g | — | — |
| <a name="ability_kings_lever" id="ability_kings_lever"></a>**The King's Lever**<br>Marks a row of five for a turn; then it opens into fire, dealing damage and Burn to everyone on it.<br>`ability_kings_lever` | Damage 11 → 26 | Tile · reach 5 · front · 8 stamina · speed 4 · wind-up 5 | [Burn](Statuses#status_burn) | `trap` `fire` `magical` | 8 | Rift only | [Goblin King](Bestiary-Humanoid#goblin-king) | — |
| <a name="ability_snare_stake" id="ability_snare_stake"></a>**The Snare Stake**<br>Plants a trap that inflicts Root on the first enemy across it.<br>`ability_snare_stake` | — | Tile · reach 3 · 7 stamina · speed 3 | — | `physical` | 12 | 610g | — | — |

## Consumables

| Item | Use | Stack | Tags | Rank | Source |
| --- | --- | :--: | --- | :--: | --- |
| <a name="consumable_snare_stake" id="consumable_snare_stake"></a>**Snare Stake Kit**<br>Plants a trap that inflicts Root on the first enemy across it.<br>`consumable_snare_stake` | Tile · reach 2 · 4 stamina · speed 3 | 9 | `trap` | 9 | 190g |

