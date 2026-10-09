<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: herbalist -->

# Herbalist items

An **earned crossing**, opened by Alchemist 12 and Hunter 12.

> Brews from the ground it stands on. Harvests hazards and growth on the board into consumables mid-fight, and the same stem makes a poison or a cure.

**8 items** — [Utility](#utility) 3 · [Abilities](#abilities) 2 · [Consumables](#consumables) 3

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_cullers_kit" id="utility_cullers_kit"></a>**Culler's Kit**<br>Every enemy you fell leaves a field reagent in your satchel.<br>`utility_cullers_kit` | Skill 2 | — | **Culler's Kit** — A foe you fell leaves a reagent in your satchel. | — | `charm` | 12 | Found | [Naga Herbalist](Adventurers#herbalist) *(carried)* | — |
| <a name="utility_cullers_basket" id="utility_cullers_basket"></a>**The Culler's Basket**<br>Consumes every hazard on the field. Each one heals your side and lifts one affliction.<br>`utility_cullers_basket` | Magic Defense 2 | Yourself · 9 stamina · speed 6 | — | — | `signature` `alchemy` | 12 | Signature relic | — | — |
| <a name="utility_long_watch" id="utility_long_watch"></a>**The Long Watch**<br>Start each battle with Regen.<br>`utility_long_watch` | — | — | — | [Regeneration](Statuses#status_regen) | `charm` | 12 | Found | — | opens the fight with a boon |

## Abilities

| Item | Use | Tags | Rank | Source |
| --- | --- | --- | :--: | --- |
| <a name="ability_distil" id="ability_distil"></a>**Distil**<br>Consumes a hazard on a nearby tile and brews it into a reagent in your grid.<br>`ability_distil` | Tile · reach 2 · 8 mana · speed 4 | `utility` | 12 | 255g |
| <a name="ability_field_brew" id="ability_field_brew"></a>**Field Brew**<br>Brews a 3x3 of restorative ground from the field: allies standing on it recover.<br>`ability_field_brew` | Tile · reach 3 · square 1 · 8 stamina · speed 4 | `restorative` | 12 | 475g |

## Consumables

| Item | Stats | Use | Statuses | Stack | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- | :--: | --- |
| <a name="consumable_bitterroot_draught" id="consumable_bitterroot_draught"></a>**Bitterroot Draught**<br>Cleanses your afflictions and proofs you against hazards.<br>`consumable_bitterroot_draught` | — | Yourself · speed 2 | [Regeneration](Statuses#status_regen) | 3 | `draught` `restorative` | 12 | 245g |
| <a name="consumable_wildcraft_poultice" id="consumable_wildcraft_poultice"></a>**Wildcraft Poultice**<br>Restores health and clears Poison.<br>`consumable_wildcraft_poultice` | Healing 20 → 40 | Ally · reach 1 · speed 2 | [Poison](Statuses#status_poison) | 9 | `restorative` | 12 | 120g |
| <a name="consumable_wildcraft_reagent" id="consumable_wildcraft_reagent"></a>**Wildcraft Reagent**<br>Heals an ally and cleanses their afflictions.<br>`consumable_wildcraft_reagent` | Healing 18 → 28 | Ally · reach 1 · speed 2 | — | 5 | `draught` `restorative` | 12 | Found |

