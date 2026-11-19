<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: crusader -->

# Crusader items

An **earned crossing**, opened by Fighter 6 and Priest 6.

> Strikes with holy damage. Blows land for extra damage against demons and undead, and a killing blow heals the one who dealt it.

**14 items** — [Armor](#armor) 4 · [Utility](#utility) 5 · [Abilities](#abilities) 5

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Armor

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="armor_crusaders_tabard" id="armor_crusaders_tabard"></a>**Crusader's Tabard**<br>On kill: heal, more for the Zeal held. Banks Zeal on every kill and heal.<br>`armor_crusaders_tabard` | Defense 4 → 14<br>Movement -1 | — | **Zealot's Mercy** — When a foe falls within 3 tiles, heal 4 plus 1 per point of Zeal held. | — | `medium` `holy` | 6 | Found | [Human Crusader](Adventurers#crusader) *(carried)* |
| <a name="armor_halo_of_the_morning" id="armor_halo_of_the_morning"></a>**Halo of the Morning**<br>Foes that start their turn able to see you have reduced accuracy until it ends.<br>`armor_halo_of_the_morning` | Defense 3 → 13<br>Movement -1 | — | **Light-Bearer** — Foes that start their turn able to see you are Blinded until it ends. | — | `medium` `holy` | 13 | Rift only | **[Superbia, the Morning Star](Bestiary-Humanoid#superbia-the-morning-star)**<br>Pride general, #2 in the queue |
| <a name="armor_seraphs_wing" id="armor_seraphs_wing"></a>**Seraph's Wing**<br>Foes that start their turn next to you Burn.<br>`armor_seraphs_wing` | Defense 3 → 13<br>Movement -1 | — | **The Burning One** — Foes that start their turn next to you Burn. | [Burn](Statuses#status_burn) | `medium` `holy` `fire` | 8 | Rift only | [Seraph](Bestiary-Humanoid#seraph) |
| <a name="armor_marching_vow" id="armor_marching_vow"></a>**The Marching Vow**<br>Consume Zeal to leave Sacred Ground around you, healing your side and burning theirs.<br>`armor_marching_vow` | Defense 2 → 12<br>Movement -1 | Centred on you · square 2 · 10 stamina · speed 6 | — | — | `signature` `holy` | 6 | Signature relic | — |

## Utility

| Item | Stats | Traits | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_dawn_chrism" id="utility_dawn_chrism"></a>**Dawn Chrism**<br>Adjacent weapons and abilities gain holy.<br>`utility_dawn_chrism` | Magic Damage 2 | — | `holy` | 7 | Found | [Human Crusader](Adventurers#crusader) *(carried)* | — |
| <a name="utility_burning_halo" id="utility_burning_halo"></a>**The Burning Halo**<br>Enemies beside its bearer burn, and cannot see far enough to shoot.<br>`utility_burning_halo` | Incense 4 → 14<br>Magic Damage 2 | — | `fire` | 7 | Found | **[Furor, the Thousand-Armed](Bestiary-Humanoid#furor-the-thousand-armed)**<br>Wrath general, #3 in the queue | — |
| <a name="utility_saviors_watch" id="utility_saviors_watch"></a>**The Savior's Watch**<br>Increase damage by 2 and movement by 1 per wounded ally within 3 tiles, up to 3.<br>`utility_saviors_watch` | Magic Defense 1 → 11 | **Savior's Watch** — Increase damage by 2 and movement by 1 per wounded ally within 3 tiles, up to 3. | `charm` `holy` | 6 | Found | — | — |
| <a name="utility_whetted_vow" id="utility_whetted_vow"></a>**The Whetted Vow**<br>Deal double damage. Halves your maximum health.<br>`utility_whetted_vow` | — | — | `charm` | 15 | Found | [Fen Lancer](Bestiary-Humanoid#fen-lancer) | rewrites a rule: damageMultiplier, halveMaxHealth |
| <a name="utility_vow_of_the_march" id="utility_vow_of_the_march"></a>**Vow of the March**<br>Increase magic defense by 1 per 2 Zeal held. Zeal also banks when any enemy falls, or anyone on your side is healed.<br>`utility_vow_of_the_march` | Defense 2 | **Kept Faith** — Gains magic defense for every two points of Zeal held. | `charm` `holy` | 6 | Found | — | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| <a name="ability_cauterise" id="ability_cauterise"></a>**Cauterise**<br>Burn a foe: for 2 turns it can't be healed, regenerate, or stand back up.<br>`ability_cauterise` | — | Enemy · reach 3 · 12 mana · speed 4 | [Burn](Statuses#status_burn)<br>[Unclosing Wound](Statuses#status_unclosing_wound) | `fire` | 15 | Rift only |
| <a name="ability_judgement" id="ability_judgement"></a>**Judgement**<br>Consumes all Radiance. Deals that much raw holy damage, and half again.<br>`ability_judgement` | — | Enemy · reach 3 · 10 mana · speed 4 | — | `holy` `magical` | 8 | 420g |
| <a name="ability_reckoning" id="ability_reckoning"></a>**Reckoning**<br>Consume all Zeal: +3 damage per point, healing adjacent allies as much as it dealt.<br>`ability_reckoning` | Damage 10 → 20 | Enemy · reach 1 · 8 stamina · speed 5 | — | `holy` `impact` | 6 | 345g |
| <a name="ability_smite" id="ability_smite"></a>**Smite**<br>Leaves Sanctuary where it lands.<br>`ability_smite` | Damage 13 → 23 | Enemy · reach 1 · 10 mana · speed 4 | — | `holy` `impact` | 14 | 695g |
| <a name="ability_zealous_charge" id="ability_zealous_charge"></a>**Zealous Charge**<br>On damage dealt: heal, more for each adjacent enemy.<br>`ability_zealous_charge` | Damage 12 → 22<br>Healing 4 → 14 | Enemy · reach 1 · 9 stamina · speed 4 | — | `holy` `slash` | 11 | 565g |

