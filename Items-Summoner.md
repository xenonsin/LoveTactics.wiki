<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: summoner -->

# Summoner items

An **earned subclass**, opened by Mage 7.

> Fields elementals instead of spells. Mana is banked and spent to summon bodies that take turns of their own.

**17 items** — [Utility](#utility) 5 · [Abilities](#abilities) 12

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="utility_ledger_of_the_lured" id="utility_ledger_of_the_lured"></a>**Ledger of the Lured**<br>Your summons reserve half as much of your pool.<br>`utility_ledger_of_the_lured` | — | — | **Ledger of the Lured** — Your summons reserve half as much of your pool. | — | `dark` | 7 | Rift only | **[Vesh, the Hollow King](Bestiary-Undead#vesh-the-hollow-king)**<br>Greed lieutenant, #5 in the queue |
| <a name="utility_mana_wellspring" id="utility_mana_wellspring"></a>**Mana Wellspring**<br>Mana slowly returns, alone of all the pools.<br>`utility_mana_wellspring` | Magic Damage 1 | — | **Arcane Reservoir** — Your mana slowly regenerates. The one pool that does. | — | `arcane` | 7 | Found | [Kobold Summoner](Adventurers#summoner) *(carried)* |
| <a name="utility_mirror_of_the_morning" id="utility_mirror_of_the_morning"></a>**Mirror of the Morning**<br>Below two-thirds health, the first time each fight: two Reflections that die to a single blow fight beside you.<br>`utility_mirror_of_the_morning` | — | — | **Mirror of the Morning** — Below two-thirds health, once a fight: two Reflections fight beside you. | — | `charm` `holy` | 13 | Rift only | **[Superbia, the Morning Star](Bestiary-Humanoid#superbia-the-morning-star)**<br>Pride general, #4 in the queue |
| <a name="utility_court_kept_waiting" id="utility_court_kept_waiting"></a>**The Court Kept Waiting**<br>Braces and hastens every summon you hold, each lent force by the others standing.<br>`utility_court_kept_waiting` | Magic Defense 2 | Yourself · 12 mana · speed 6 | — | [Defending](Statuses#status_defending)<br>[Empowered](Statuses#status_empowered) | `signature` `arcane` | 7 | Signature relic | — |
| <a name="utility_the_last_lamp" id="utility_the_last_lamp"></a>**The Last Lamp**<br>Once a fight, below a third of your health: become a djinn for 3 turns. +4 magic damage; blink from foes beside you.<br>`utility_the_last_lamp` | — | — | **The Last Lamp** — Once per fight, when you fall below a third of your health, become a djinn for 3 turns. | [Djinn Form](Statuses#status_djinn_form) | `charm` | 14 | Rift only | [The Wishmaker](Bestiary-Humanoid#the-wishmaker) |

## Abilities

| Item | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_call_the_lured" id="ability_call_the_lured"></a>**Call the Lured**<br>Calls a skeleton: a Dwarf Skeleton against a wall, a Kobold Skeleton elsewhere. Reserves a fifth of your max mana.<br>`ability_call_the_lured` | Tile · reach 2 · speed 5 | — | — | `dark` `summon` | 7 | Rift only | **[Vesh, the Hollow King](Bestiary-Undead#vesh-the-hollow-king)**<br>Greed lieutenant, #6 in the queue |
| <a name="ability_doppelganger" id="ability_doppelganger"></a>**Doppelganger**<br>Summons a duplicate of yourself. It fights with your kit and dies to a single hit.<br>`ability_doppelganger` | Tile · reach 1 · 20 mana · speed 6 | — | — | `summon` `illusion` | 15 | 740g | — |
| <a name="ability_faceless_retinue" id="ability_faceless_retinue"></a>**Faceless Retinue**<br>Summon a Faceless soldier wearing the face of a foe you can see. It reserves a fifth of your mana.<br>`ability_faceless_retinue` | Tile · reach 1 · speed 6 | — | — | `summon` | 12 | Rift only | [The Mask-Maker](Bestiary-Humanoid#the-mask-maker) |
| <a name="ability_familiars_whistle" id="ability_familiars_whistle"></a>**Familiar's Whistle**<br>Summon a Familiar whose bites Bleed and heal you. It returns on your next turn if it falls.<br>`ability_familiars_whistle` | Tile · reach 1 · speed 5 | **Familiar's Whistle** — If your familiar falls, it comes back beside you at the start of your next turn. | [Familiar Returning](Statuses#status_familiar_returning) | `summon` `beast` | 7 | Rift only | [Familiar](Bestiary-Beast#familiar) |
| <a name="ability_offering_bone" id="ability_offering_bone"></a>**Offering Bone**<br>Consumes one of your own summons beside you: restore mana and health equal to its remaining health, up to 30.<br>`ability_offering_bone` | Ally · reach 1 · speed 3 | — | — | `dark` | 7 | Rift only | [Kobold Skeleton](Bestiary-Undead#kobold-skeleton) |
| <a name="ability_still_water" id="ability_still_water"></a>**Still Water**<br>Make a fragile copy of an ally for 2 turns. It deflects every attack from the foe you name.<br>`ability_still_water` | Enemy · reach 4 · 14 mana · speed 4 | — | — | `summon` `water` `magical` | 12 | Rift only | [The Water Mirror](Bestiary-Humanoid#the-water-mirror) |
| <a name="ability_summon_earth_elemental" id="ability_summon_earth_elemental"></a>**Summon Earth Elemental**<br>Summons an earth elemental. One at a time; reserves a quarter of your max mana.<br>`ability_summon_earth_elemental` | Tile · reach 2 · speed 6 | — | — | `summon` `earth` | 7 | 345g | — |
| <a name="ability_summon_fire_elemental" id="ability_summon_fire_elemental"></a>**Summon Fire Elemental**<br>Summons a fire elemental. One at a time; reserves a quarter of your max mana.<br>`ability_summon_fire_elemental` | Tile · reach 2 · speed 6 · wind-up 4 | — | — | `summon` `fire` | 7 | 210g | — |
| <a name="ability_summon_ice_elemental" id="ability_summon_ice_elemental"></a>**Summon Ice Elemental**<br>Summons an ice elemental. One at a time; reserves a quarter of your max mana.<br>`ability_summon_ice_elemental` | Tile · reach 2 · speed 6 | — | — | `summon` `ice` | 9 | 475g | — |
| <a name="ability_summon_lightning_elemental" id="ability_summon_lightning_elemental"></a>**Summon Lightning Elemental**<br>Summons a lightning elemental. One at a time; reserves a quarter of your max mana.<br>`ability_summon_lightning_elemental` | Tile · reach 2 · speed 6 | — | — | `summon` `lightning` | 11 | 565g | — |
| <a name="ability_summon_water_elemental" id="ability_summon_water_elemental"></a>**Summon Water Elemental**<br>Summons a water elemental. One at a time; reserves a quarter of your max mana.<br>`ability_summon_water_elemental` | Tile · reach 2 · speed 6 | — | — | `summon` `water` | 12 | 610g | — |
| <a name="ability_summon_wind_elemental" id="ability_summon_wind_elemental"></a>**Summon Wind Elemental**<br>Summons a wind elemental. One at a time; reserves a quarter of your max mana.<br>`ability_summon_wind_elemental` | Tile · reach 2 · speed 6 | — | — | `summon` `wind` | 14 | 695g | — |

