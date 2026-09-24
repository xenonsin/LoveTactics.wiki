<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: bulwark -->

# Bulwark items

An **earned subclass**, opened by Knight 3.

> Moves foes and holds ground. Knockback pushes a foe back and inflicts Halt where it lands, and your own stance makes you immovable.

**13 items** — [Armor](#armor) 4 · [Utility](#utility) 4 · [Abilities](#abilities) 5

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Armor

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="armor_distended_girth" id="armor_distended_girth"></a>**Distended Girth**<br>Open with 3 meals (+2 defense, -1 movement each). Each quarter of health lost sheds one and a debuff.<br>`armor_distended_girth` | Defense 2<br>Movement -1 | — | **Distended Girth** — Open with 3 meals (+2 defense, -1 movement each). Each quarter of health lost sheds one and a debuff. | [Full](Statuses#status_full) | `hide` | 4 | Rift only | — |
| <a name="armor_braced_stance" id="armor_braced_stance"></a>**The Braced Stance**<br>Raises defense by 4. Lowers movement by 1.<br>`armor_braced_stance` | Defense 4<br>Movement -1 | — | — | — | `plate` | 12 | Found | [Knight](Bestiary-Humanoid#knight) |
| <a name="armor_halting_rank" id="armor_halting_rank"></a>**The Halting Rank**<br>Inflicts Halt on adjacent foes.<br>`armor_halting_rank` | Defense 3 → 13<br>Movement -2<br>Resist impact 2<br>Resist physical 3 | Tile · reach 1 · square 1 · 8 stamina · 6 mana · speed 5 | — | [Halted](Statuses#status_halted) | `heavy` `plate` | 3 | Found | — |
| <a name="armor_unyielding_harness" id="armor_unyielding_harness"></a>**Unyielding Harness**<br>Consume mana to shrug off any debuff the moment it lands. No cooldown.<br>`armor_unyielding_harness` | Defense 7 → 17<br>Magic Defense 3 → 13<br>Movement -2<br>Resist physical 3 | — | **Unyielding** — Spend mana to shrug off any debuff the moment it lands. No cooldown. Only the pool. | — | `heavy` `plate` | 6 | Found | — |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_doorstone" id="utility_doorstone"></a>**Doorstone**<br>Raises a wall across three tiles, and inflicts Halt on whoever it displaces.<br>`utility_doorstone` | Defense 3 | Tile · reach 1 · 14 stamina · speed 6 | — | [Halted](Statuses#status_halted) | `signature` `impact` | 3 | Signature relic | — | — |
| <a name="utility_held_ground" id="utility_held_ground"></a>**Held Ground**<br>Replaces Wait with Overwatch, and the ground beside you costs 2 more to enter.<br>`utility_held_ground` | Defense 1 → 11<br>Overwatch Stamina 4 | — | — | — | `charm` | 10 | Found | — | — |
| <a name="utility_rooted_stance" id="utility_rooted_stance"></a>**Rooted Stance**<br>Immune to Stun.<br>`utility_rooted_stance` | Defense 1 → 11 | — | — | [Stun](Statuses#status_stun) | `charm` | 4 | Found | — | immune to [Stun](Statuses#status_stun) |
| <a name="utility_the_unheld" id="utility_the_unheld"></a>**The Unheld**<br>You cannot be moved: no shove, drag, throw or charge shifts you.<br>`utility_the_unheld` | — | — | **Nothing to Hold** — Cannot be moved: no shove, drag, throw or charge shifts it. | [Unheld](Statuses#status_unheld) | `charm` `wind` | 5 | Found | [Wind Elemental](Bestiary-Elemental#wind-elemental) | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| <a name="ability_pull" id="ability_pull"></a>**Pull**<br>Hauls a body, barrel or trap you can see to an adjacent tile; a dragged body triggers all it crosses.<br>`ability_pull` | — | Tile · reach 4 · 6 stamina · speed 3 | — | `impact` `physical` | 4 | 255g |
| <a name="ability_push" id="ability_push"></a>**Push**<br>Knockback 3 on an adjacent body, barrel or trap; a collision hurts both sides.<br>`ability_push` | Damage 15 → 25 | Tile · reach 1 · 5 stamina · speed 3 | — | `impact` `physical` | 13 | 650g |
| <a name="ability_shout" id="ability_shout"></a>**Shout**<br>Inflicts Taunt on nearby foes.<br>`ability_shout` | — | Tile · reach 1 · diamond 1 · 8 stamina · speed 3 | [Taunt](Statuses#status_taunt) | `impact` | 15 | 740g |
| <a name="ability_stand_down" id="ability_stand_down"></a>**Stand Down**<br>Inflicts Halt.<br>`ability_stand_down` | — | unit · reach 2 · 6 stamina · 6 mana · speed 4 | [Halted](Statuses#status_halted) | `impact` | 8 | 430g |
| <a name="ability_closed_ring" id="ability_closed_ring"></a>**The Closed Ring**<br>Raises a wall on all eight tiles around one tile, boxing in whatever stands there.<br>`ability_closed_ring` | — | Tile · reach 4 · 18 mana · 6 stamina · speed 5 · wind-up 3 | — | `earth` | 11 | 565g |

