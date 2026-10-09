<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: duelist -->

# Duelist items

An **earned crossing**, opened by Fighter 10 and Rogue 10.

> Fights one foe at a time. A stance builds a bonus that grows for every turn you stay locked with the same opponent.

**14 items** — [Weapons](#weapons) 3 · [Armor](#armor) 2 · [Utility](#utility) 6 · [Abilities](#abilities) 3

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Traits | Statuses | Hands | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | :--: | --- | --- |
| <a name="weapon_instant_draw_katana" id="weapon_instant_draw_katana"></a>**Instant-Draw Katana**<br>Strikes an adjacent foe and answers an adjacent melee blow. Replaces Wait with Overwatch.<br>`weapon_instant_draw_katana` | Damage 10 → 22<br>Overwatch Stamina 4 | Enemy · reach 1 · 8 stamina · speed 3 | **Parry** — When struck by a foe your weapon can reach, spend a swing's stamina to turn the blow and cut back. | — | 1 | `sword` `slash` `physical` `melee` | 10 | Rift only | [Oni Swordmaster](Bestiary-Humanoid#oni-swordmaster) |
| <a name="weapon_main_gauche" id="weapon_main_gauche"></a>**Main-Gauche**<br>Parries as a left-hand dagger, inflicting Bleed on a hit and banking Tempo for every blow it turns aside.<br>`weapon_main_gauche` | Damage 13 → 23 | Enemy · reach 1 · 5 stamina · speed 2 | **Parry** — When struck by a foe your weapon can reach, spend a swing's stamina to turn the blow and cut back. | [Bleed](Statuses#status_bleed) | — | `dagger` `pierce` `physical` `melee` | 14 | Found | • [Elf Duelist](Adventurers#duelist) *(carried)*<br>• [Vampire Duelist](Bestiary-Undead#vampire-duelist) *(carried)* |
| <a name="weapon_long_bout" id="weapon_long_bout"></a>**The Long Bout**<br>Increase damage by 15% per consecutive strike on the same foe.<br>`weapon_long_bout` | Damage 14 → 28 | Enemy · reach 1 · 7 stamina · speed 5 | **Parry** — When struck by a foe your weapon can reach, spend a swing's stamina to turn the blow and cut back. | — | — | `signature` `sword` `slash` `physical` `melee` | 10 | Signature relic | — |

## Armor

| Item | Stats | Traits | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | --- |
| <a name="armor_dancers_veil" id="armor_dancers_veil"></a>**Dancer's Veil**<br>While at full health, evade the first attack each round that rolls to hit.<br>`armor_dancers_veil` | Defense 1 → 11<br>Movement -1 | **Dancer's Veil** — While at full health, evade the first attack each round that rolls to hit. | `cloth` | 13 | Rift only | [Elf Bladedancer](Bestiary-Humanoid#elf-bladedancer) |
| <a name="armor_mistcloak" id="armor_mistcloak"></a>**Mistcloak**<br>The first blow each fight does no damage: you turn to mist and re-form 2 tiles away from the attacker.<br>`armor_mistcloak` | Defense 1 → 11<br>Movement -1 | **Mistcloak** — The first blow each fight does no damage: you re-form 2 tiles away, as far from the attacker as you can. | `cloak` | 10 | Rift only | [Vampire Duelist](Bestiary-Undead#vampire-duelist) |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_duelists_poise" id="utility_duelists_poise"></a>**Duelist's Poise**<br>While exactly one foe stands adjacent to you, your blows deal extra damage.<br>`utility_duelists_poise` | Skill 2 | — | **Duelist's Poise** — When you face exactly one adjacent foe, your blows deal extra damage. | — | `charm` | 11 | Found | • [Elf Duelist](Adventurers#duelist) *(carried)*<br>• [The Blood Countess](Bestiary-Undead#the-blood-countess) *(carried)* | — |
| <a name="utility_duelists_spur" id="utility_duelists_spur"></a>**Duelist's Spur**<br>Start each battle Hasted.<br>`utility_duelists_spur` | — | — | — | [Hasted](Statuses#status_hasted) | `trinket` | 10 | Found | — | opens the fight with a boon |
| <a name="utility_mask_of_champions" id="utility_mask_of_champions"></a>**Mask of Champions**<br>Carry three champions' reflexes: Untouchable, the Challenge, Answers Every Blow. Swap which one you wear once a turn.<br>`utility_mask_of_champions` | — | Yourself · speed 0 | **Mask of Champions** — Carry three champions' reflexes and wear one at a time. | [Answers Every Blow](Statuses#status_answers_every_blow)<br>[The Challenge](Statuses#status_the_challenge)<br>[Untouchable](Statuses#status_untouchable) | `guile` | 12 | Rift only | [Faceless Champion](Bestiary-Humanoid#faceless-champion) | — |
| <a name="utility_perfect_form" id="utility_perfect_form"></a>**Perfect Form**<br>While Unblemished, your stance builds twice as fast.<br>`utility_perfect_form` | — | — | **Perfect Form** — While Unblemished, your stance builds twice as fast. | — | `charm` | 10 | Found | [Elf Duelist](Adventurers#duelist) *(carried)* | — |
| <a name="utility_reading_the_blade" id="utility_reading_the_blade"></a>**Reading the Blade**<br>Increase damage by 1 per Tempo held. Blows on the foe you struck last bank Tempo; strike anyone else and it is gone.<br>`utility_reading_the_blade` | Speed 1 | — | **Watching the Shoulder** — Increase damage by 1 per point of Tempo held. | — | `charm` | 11 | Found | [Elf Duelist](Adventurers#duelist) *(carried)* | — |
| <a name="utility_the_mark" id="utility_the_mark"></a>**The Mark**<br>A foe that lands a killing blow on you takes 7 times that blow back.<br>`utility_the_mark` | — | — | **The Mark** — A foe that lands a killing blow on it takes 7 times a blow back. | — | `charm` | 12 | Rift only | [The Kinslayer](Bestiary-Humanoid#the-kinslayer) | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_coup_droit" id="ability_coup_droit"></a>**Coup Droit**<br>Thrusts at a Duelbound foe. Increase damage by 40% per Tempo spent.<br>`ability_coup_droit` | Damage 11 → 21 | Enemy · reach 1 · 7 stamina · speed 4 | [Duelbound](Statuses#status_duelbound) | `pierce` `physical` | 10 | 390g | — |
| <a name="ability_en_garde" id="ability_en_garde"></a>**En Garde**<br>Strikes a foe. Increase damage for each consecutive strike on the same foe; switching targets resets it.<br>`ability_en_garde` | Damage 15 → 25 | Enemy · reach 1 · 6 stamina · speed 3 | — | `slash` `physical` | 13 | 650g | — |
| <a name="ability_the_waltz" id="ability_the_waltz"></a>**The Waltz**<br>Trade places with a foe within 3. A bleeding foe takes its Bleed for every tile of the swap.<br>`ability_the_waltz` | — | Enemy · reach 3 · 8 stamina · speed 3 | [Bleed](Statuses#status_bleed) | `utility` `blood` | 10 | Rift only | [The Blood Countess](Bestiary-Undead#the-blood-countess) |

