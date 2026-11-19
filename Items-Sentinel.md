<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: sentinel -->

# Sentinel items

An **earned subclass**, opened by Knight 5.

> Takes the hits meant for someone else. Attacks aimed at an adjacent ally are redirected onto you instead.

**16 items** — [Weapons](#weapons) 1 · [Armor](#armor) 4 · [Utility](#utility) 7 · [Abilities](#abilities) 4

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Traits | Hands | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | :--: | --- | --- |
| <a name="weapon_peat_black_spear" id="weapon_peat_black_spear"></a>**Peat-Black Spear**<br>Skewers the two tiles directly in front of you. A foe that ends its turn in your reach is struck.<br>`weapon_peat_black_spear` | Damage 12 → 22 | Tile · reach 1 · line 2 · 8 stamina · speed 3 | **Peat-Black Spear** — A foe that ends its turn in your reach is struck. | 2 | `spear` `pierce` `physical` `melee` | 9 | Rift only | [Bog Body](Bestiary-Undead#bog-body) |

## Armor

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="armor_oathbound_plate" id="armor_oathbound_plate"></a>**Oathbound Plate**<br>When an ally within 3 falls, gain a Physical Barrier of a quarter of their max health.<br>`armor_oathbound_plate` | Defense 6 → 16<br>Movement -1 | — | **Bulwark of the Fallen** — When an ally within 3 falls, gain a Physical Barrier of half its max health. | — | `plate` | 15 | Rift only | — |
| <a name="armor_polished_shield" id="armor_polished_shield"></a>**Polished Shield**<br>A foe that strikes you in melee is Rattled.<br>`armor_polished_shield` | Defense 3 → 13<br>Brace 6 → 16<br>Movement -1 | — | **Polished Shield** — A foe that strikes you in melee is Rattled. | [Rattled](Statuses#status_rattled) | `shield` | 12 | Rift only | [Mirror-Knight](Bestiary-Humanoid#mirror-knight) |
| <a name="armor_standing_debt" id="armor_standing_debt"></a>**The Standing Debt**<br>Grants bonus defense, and replaces Wait with Defend.<br>`armor_standing_debt` | Defense 3 → 13<br>Brace 5 → 15<br>Movement -1 | Yourself · 12 stamina · speed 5 | — | [Defending](Statuses#status_defending)<br>[Taunt](Statuses#status_taunt) | `signature` `shield` | 5 | Signature relic | — |
| <a name="armor_wardens_oath" id="armor_wardens_oath"></a>**Warden's Oath**<br>Takes the first hit each turn on an adjacent ally in their place, and adds what it took to your barrier.<br>`armor_wardens_oath` | Defense 6 → 16<br>Movement -1<br>Resist physical 2 | — | **Oathward** — The first hit each turn on an adjacent ally is taken by you instead.<br>**Guard Barrier** — A hit you take for an ally adds that much to your barrier. | — | `plate` | 5 | Found | • [Dwarf Sentinel](Adventurers#sentinel) *(carried)*<br>• [Blooded Knight](Bestiary-Humanoid#blooded-knight) *(carried)*<br>• [Dwarf Hearthguard](Bestiary-Humanoid#dwarf-hearthguard)<br>• [Kobold Broodkeeper](Bestiary-Humanoid#kobold-broodkeeper) *(carried)* |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="utility_the_answered_wish" id="utility_the_answered_wish"></a>**The Answered Wish**<br>Whoever damages you catches fire.<br>`utility_the_answered_wish` | — | — | **Wanting Costs** — Whoever damages it catches fire. | [Burn](Statuses#status_burn) | `charm` `fire` | 8 | Found | • [Fire Elemental](Bestiary-Elemental#fire-elemental)<br>• [Whirl Elemental](Bestiary-Elemental#whirl-elemental) |
| <a name="utility_the_close_herd" id="utility_the_close_herd"></a>**The Close Herd**<br>Recovers health each tick while at least one ally stands beside you.<br>`utility_the_close_herd` | — | — | **Herd Warmth** — Recovers health each tick while at least one ally stands beside you. | — | `charm` `nature` | 5 | Rift only | [Ancient Stag](Bestiary-Beast#ancient-stag) |
| <a name="utility_held_line" id="utility_held_line"></a>**The Held Line**<br>Raises defense by 3 while an ally is adjacent. Lowers it by 3 while none is.<br>`utility_held_line` | — | — | **Formation Fighter** — Gains defense for each ally standing beside it, as the line forms and as it breaks.<br>**Standing Order** — Fights with less defense while no ally stands beside it. | — | `trinket` | 12 | Found | • [Dwarf Sentinel](Adventurers#sentinel) *(carried)*<br>• [Blooded Knight](Bestiary-Humanoid#blooded-knight)<br>• [Skeleton Knight](Bestiary-Undead#skeleton-knight) |
| <a name="utility_lent_aegis" id="utility_lent_aegis"></a>**The Lent Aegis**<br>Braces an ally by stripping the bearer's own guard for as long as it holds.<br>`utility_lent_aegis` | Defense -1<br>Magic Defense 2 | Ally · reach 4 · 8 stamina · speed 3 | — | [Given Guard](Statuses#status_given_guard)<br>[Lent Guard](Statuses#status_lent_guard) | `structure` | 5 | Found | — |
| <a name="utility_the_slow_circle" id="utility_the_slow_circle"></a>**The Slow Circle**<br>Your melee blows tether a foe to you. It pays to end its turn away from you.<br>`utility_the_slow_circle` | — | — | **The Slow Circle** — Your melee blows tether a foe to you. It pays to end its turn away from you. | [Coiled](Statuses#status_coiled) | `charm` `dark` | 7 | Found | • [Elder Lamia](Bestiary-Demon#elder-lamia)<br>• [Lamia](Bestiary-Demon#lamia) |
| <a name="utility_unyielding_seal" id="utility_unyielding_seal"></a>**Unyielding Seal**<br>Spend mana to shrug off any debuff the moment it lands.<br>`utility_unyielding_seal` | Magic Defense 2 | — | **Unyielding** — Spend mana to shrug off any debuff the moment it lands. No cooldown. Only the pool. | — | `charm` | 5 | Found | — |
| <a name="utility_wardens_post" id="utility_wardens_post"></a>**Warden's Post**<br>On a turn you didn't move, allies within 2 take half damage from foes farther than 2 tiles.<br>`utility_wardens_post` | — | — | **Hold the Gate** — On a turn you did not move, allies within 2 take half damage from foes farther than 2 tiles. | — | `charm` | 15 | Rift only | — |

## Abilities

| Item | Use | Statuses | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| <a name="ability_safeguard" id="ability_safeguard"></a>**Safeguard**<br>Trade places with an ally. Both of you brace, by a share of your own defense.<br>`ability_safeguard` | Ally · reach 2 · 7 stamina · speed 5 | [Defending](Statuses#status_defending) | `impact` | 5 | 300g |
| <a name="ability_shared_burden" id="ability_shared_burden"></a>**Shared Burden**<br>Bonds an ally: half of every wound they take is borne by you instead, wherever you stand.<br>`ability_shared_burden` | unit · reach 3 · 10 stamina · speed 4 | [Shared Burden](Statuses#status_shared_burden) | `impact` | 5 | 210g |
| <a name="ability_single_combat" id="ability_single_combat"></a>**Single Combat**<br>Inflicts Duelbound on the caster and a foe.<br>`ability_single_combat` | Enemy · reach 3 · 10 stamina · speed 3 | [Duelbound](Statuses#status_duelbound) | `physical` | 9 | 475g |
| <a name="ability_straw_sentry" id="ability_straw_sentry"></a>**Straw Sentry**<br>Plants a lifeless dummy and inflicts Taunt on nearby foes, onto it instead of you.<br>`ability_straw_sentry` | Tile · reach 3 · 10 stamina · speed 5 | [Taunt](Statuses#status_taunt) | `decoy` `taunt` | 12 | 610g |

