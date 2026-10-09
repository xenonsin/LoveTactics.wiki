<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: thief -->

# Thief items

An **earned subclass**, opened by Rogue 3.

> Steals with the strike. A blow takes an item, a buff or a stat off the target and gives it to you.

**9 items** — [Weapons](#weapons) 1 · [Utility](#utility) 4 · [Abilities](#abilities) 4

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="weapon_flaying_knife" id="weapon_flaying_knife"></a>**Flaying Knife**<br>Inflicts Bleed. A hit Halts the target for 1 turn, and you may cast one of its abilities this turn.<br>`weapon_flaying_knife` | Damage 13 → 23 | Enemy · reach 1 · 4 stamina · speed 2 | **Flaying Knife** — A hit lets you cast one of the target's abilities this turn. | [Bleed](Statuses#status_bleed)<br>[Halted](Statuses#status_halted) | `dagger` `pierce` `physical` `guile` `melee` | 12 | Rift only | [Skin-Thief](Bestiary-Humanoid#skin-thief) |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="utility_cutpurse_tally" id="utility_cutpurse_tally"></a>**Cutpurse's Tally**<br>Blows deal extra damage for every debuff already on the target.<br>`utility_cutpurse_tally` | Luck 2 | — | **Cutpurse's Tally** — Your blows deal extra damage for every debuff already on the target. | [Acid](Statuses#status_acid)<br>[Bleed](Statuses#status_bleed)<br>[Blind](Statuses#status_blind)<br>[Burn](Statuses#status_burn)<br>[Cripple](Statuses#status_cripple)<br>[Frozen](Statuses#status_freeze)<br>[Mark](Statuses#status_mark)<br>[Mired](Statuses#status_mired)<br>[Poison](Statuses#status_poison)<br>[Root](Statuses#status_root)<br>[Stun](Statuses#status_stun)<br>[Sundered](Statuses#status_sundered)<br>[Vulnerable: Pierce](Statuses#status_vulnerable_pierce)<br>[Wet](Statuses#status_wet) | `charm` | 8 | Found | [Goblin Thief](Adventurers#thief) *(carried)* |
| <a name="utility_grudge_purse" id="utility_grudge_purse"></a>**Grudge Purse**<br>Your steals from the Feud cannot miss.<br>`utility_grudge_purse` | — | — | **Grudge Purse** — Your steals from the Feud cannot miss. | — | `trinket` | 3 | Found | [Goblin Thief](Adventurers#thief) *(carried)* |
| <a name="utility_bag_of_holding" id="utility_bag_of_holding"></a>**The Bag of Holding**<br>Holds what you steal. Empties into every foe near you, scaled by how much is in it.<br>`utility_bag_of_holding` | Luck 2 | Centred on you · square 2 · 9 stamina · speed 5 | — | — | `signature` `impact` | 3 | Signature relic | — |
| <a name="utility_the_congregation" id="utility_the_congregation"></a>**The Congregation**<br>Damage dealt to you is split among the foes you have Charmed.<br>`utility_the_congregation` | — | — | **The Congregation** — Damage dealt to you is split among the foes you have Charmed. | — | `charm` `dark` | 7 | Found | [Succubus Abbess](Bestiary-Demon#succubus-abbess) |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_charm" id="ability_charm"></a>**Charm**<br>Inflicts Charm, likelier the more wounded it is. Bosses are unmoved.<br>`ability_charm` | — | Enemy · reach 3 · 16 mana · speed 6 | [Charm](Statuses#status_charm) | `guile` `utility` | 13 | Rift only | • [Lesser Succubus](Bestiary-Demon#lesser-succubus)<br>• [Succubus](Bestiary-Demon#succubus)<br>• [Succubus Abbess](Bestiary-Demon#succubus-abbess) |
| <a name="ability_pickpocket" id="ability_pickpocket"></a>**Pickpocket**<br>Steals an item from an adjacent foe. If your grid is full, it goes to your stash.<br>`ability_pickpocket` | — | Enemy · reach 1 · 6 stamina · speed 4 | — | `thievery` `utility` | 6 | 345g | — |
| <a name="ability_sap" id="ability_sap"></a>**Sap**<br>Inflicts Sapped, moving the target's Damage to you as Stolen Strength.<br>`ability_sap` | Damage 16 → 26 | Enemy · reach 1 · 6 stamina · speed 4 | [Sapped](Statuses#status_sapped)<br>[Stolen Strength](Statuses#status_stolen_strength) | `guile` `physical` | 14 | 695g | — |
| <a name="ability_shakedown" id="ability_shakedown"></a>**Shakedown**<br>Increase damage by 1% per 1% of the target's remaining health. Gain gold on the same scale.<br>`ability_shakedown` | Damage 12 → 24 | Enemy · reach 1 · 10 stamina · speed 5 | — | `guile` `physical` | 11 | 565g | — |

