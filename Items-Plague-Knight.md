<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: plague_knight -->

# Plague Knight items

An **earned crossing**, opened by Alchemist 9 and Knight 9.

> Carries the plague into melee. Blows inflict Poison, and standing next to you poisons whoever is standing there.

**12 items** — [Weapons](#weapons) 2 · [Utility](#utility) 8 · [Abilities](#abilities) 1 · [Consumables](#consumables) 1

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Statuses | Hands | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | :--: | --- | --- |
| <a name="weapon_pestilent_flail" id="weapon_pestilent_flail"></a>**Pestilent Flail**<br>Knockback 2 and inflicts Poison in area.<br>`weapon_pestilent_flail` | Damage 16 → 26 | Enemy · reach 1 · 8 stamina · speed 4 | [Poison](Statuses#status_poison) | — | `mace` `impact` `physical` `melee` `poison` | 11 | Found | [Naga Plague Knight](Adventurers#plague-knight) *(carried)* |
| <a name="weapon_unclosing_spear" id="weapon_unclosing_spear"></a>**Unclosing Spear**<br>Skewers a two-tile line. The far tile cannot be healed.<br>`weapon_unclosing_spear` | Damage 15 → 25 | Tile · reach 1 · line 2 · 8 stamina · speed 3 | [Unclosing Wound](Statuses#status_unclosing_wound) | 2 | `spear` `pierce` `physical` `melee` | 15 | Rift only | [Wild Boar](Bestiary-Beast#wild-boar) |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="utility_constrict" id="utility_constrict"></a>**Constrict**<br>Your blows Root a foe that is Poisoned.<br>`utility_constrict` | — | — | **Constrict** — Your blows Root a foe that is Poisoned. | [Poison](Statuses#status_poison)<br>[Root](Statuses#status_root) | `charm` | 9 | Found | [Naga Plague Knight](Adventurers#plague-knight) *(carried)* |
| <a name="utility_contagion" id="utility_contagion"></a>**Contagion**<br>At the start of your turn, every poisoned body infects your foes standing beside it.<br>`utility_contagion` | Magic Damage 2 | — | **Contagion** — At the top of your turn, poison spreads from every poisoned body to your foes beside it. | — | `charm` `poison` | 9 | Found | [Naga Plague Knight](Adventurers#plague-knight) *(carried)* |
| <a name="utility_grafted_troll_arm" id="utility_grafted_troll_arm"></a>**Grafted Troll Arm**<br>Regrow a tenth of your health each turn. Heals from allies do nothing to you.<br>`utility_grafted_troll_arm` | — | — | **Grafted Troll Arm** — Regrow a tenth of your health each turn. Heals from allies do nothing to you. | — | `charm` | 9 | Rift only | [Troll](Bestiary-Humanoid#troll) |
| <a name="utility_miasmal_plate" id="utility_miasmal_plate"></a>**Miasmal Plate**<br>Inflicts Poison on adjacent foes.<br>`utility_miasmal_plate` | Incense 3 → 13<br>Defense 2 | — | — | — | `charm` `poison` | 9 | Found | [Naga Plague Knight](Adventurers#plague-knight) *(carried)* |
| <a name="utility_rot_fume_gauntlet" id="utility_rot_fume_gauntlet"></a>**Rot-Fume Gauntlet**<br>Increase damage for each Poisoned body on the field, your own included.<br>`utility_rot_fume_gauntlet` | Defense 2 | — | **Rot-Fume** — Increase damage by 3 per poisoned body on the field. | [Poison](Statuses#status_poison) | `charm` `poison` | 11 | Found | — |
| <a name="utility_sealed_bell" id="utility_sealed_bell"></a>**The Sealed Bell**<br>Copies every affliction on the target onto every other foe within 2 tiles.<br>`utility_sealed_bell` | Magic Damage 2 | Yourself · 11 stamina · speed 6 | — | — | `signature` `poison` | 9 | Signature relic | — |
| <a name="utility_the_thin_smile" id="utility_the_thin_smile"></a>**The Thin Smile**<br>Heal 2 whenever a foe you can see takes a wound.<br>`utility_the_thin_smile` | — | — | **The Thin Smile** — Heals 2 whenever a foe it can see takes a wound. | — | `charm` `dark` | 11 | Rift only | [Wasting One](Bestiary-Demon#wasting-one) |
| <a name="utility_the_wake" id="utility_the_wake"></a>**The Wake**<br>The tile you step off is cursed: it eats at whoever stands there, and they cannot be healed.<br>`utility_the_wake` | Movement 1 | — | — | — | `boots` `dark` | 9 | Rift only | [The Unseeing](Bestiary-Beast#the-unseeing) |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| <a name="ability_torment" id="ability_torment"></a>**Torment**<br>Strike a foe: it can't drop below 1 health from this, and gains Torment (-3 damage, -1 movement).<br>`ability_torment` | Damage 14 → 26 | Enemy · reach 1 · 8 stamina · speed 4 | [Torment](Statuses#status_torment) | `pierce` `physical` `dark` | 15 | Rift only |

## Consumables

| Item | Use | Statuses | Stack | Tags | Rank | Source |
| --- | --- | --- | :--: | --- | :--: | --- |
| <a name="consumable_plaguebearers_draught" id="consumable_plaguebearers_draught"></a>**Plaguebearer's Draught**<br>Inflicts Poison on you and every adjacent enemy; you become the source.<br>`consumable_plaguebearers_draught` | Yourself · speed 2 | [Poison](Statuses#status_poison) | 3 | `draught` `poison` | 11 | 225g |

