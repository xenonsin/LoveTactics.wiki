<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: apothecary -->

# Apothecary items

An **earned crossing**, opened by Alchemist 8 and Priest 8.

> Treats the party with doses. Elixirs heal an ally and lend them your own stats, so what you are carrying decides what a dose is worth.

**13 items** — [Utility](#utility) 7 · [Abilities](#abilities) 2 · [Consumables](#consumables) 4

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_coveted_blood" id="utility_coveted_blood"></a>**Coveted Blood**<br>Inflicts Vulnerable: Pierce on adjacent foes.<br>`utility_coveted_blood` | Incense 8 → 18<br>Damage 2 | — | — | — | `charm` `poison` | 8 | Found | — | — |
| <a name="utility_poppy_censer" id="utility_poppy_censer"></a>**Poppy Censer**<br>When you are struck, foes beside you fall Asleep. Then it rests for 3 turns.<br>`utility_poppy_censer` | — | — | **Poppy Censer** — When you are struck, foes beside you fall Asleep. Then it rests for 3 turns. | — | `charm` | 10 | Rift only | [Poppy-Moth](Bestiary-Beast#poppy-moth) | — |
| <a name="utility_shed_skin" id="utility_shed_skin"></a>**Shed Skin**<br>Once a fight, when you fall below half health, shed every status on you and heal a fifth of your health.<br>`utility_shed_skin` | — | — | **Shed Skin** — Once a fight, when you fall below half health, shed every status on you and heal a fifth of your health. | — | `natural` | 8 | Found | [Naga Apothecary](Adventurers#apothecary) *(carried)* | — |
| <a name="utility_stone_heart" id="utility_stone_heart"></a>**Stone Heart**<br>Each kill stores a Red Stone, to 3. A blow that would kill you consumes one and leaves you at 1 health.<br>`utility_stone_heart` | — | — | **Stone Heart** — Each kill stores a Red Stone, to 3. A blow that would kill you consumes one and leaves you at 1. | [Red Stone](Statuses#status_red_stone) | `charm` | 12 | Rift only | [Homunculus](Bestiary-Construct#homunculus-character_red_homunculus) | — |
| <a name="utility_deep_larder" id="utility_deep_larder"></a>**The Deep Larder**<br>Recover 6 health after every fight you clear on an expedition.<br>`utility_deep_larder` | — | — | — | — | `pack` | 9 | Found | — | acts between fights |
| <a name="utility_open_ward" id="utility_open_ward"></a>**The Open Ward**<br>Every heal you cast also lends its number back as a ward this battle.<br>`utility_open_ward` | Magic Defense 2 | Yourself · 10 mana · speed 5 | — | [Lent Guard](Statuses#status_lent_guard) | `signature` `holy` | 8 | Signature relic | — | — |
| <a name="utility_shared_ledger" id="utility_shared_ledger"></a>**The Shared Ledger**<br>Anyone you heal also borrows a share of your own guard.<br>`utility_shared_ledger` | Magic Defense 2 | — | **The Shared Ledger** — Anyone you heal also borrows a share of your own guard. | — | `charm` | 8 | Found | [Naga Apothecary](Adventurers#apothecary) *(carried)* | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_surgeons_thread" id="ability_surgeons_thread"></a>**Surgeon's Thread**<br>Stitch two foes within 3 together: each is Conjoined to the other for 2 turns.<br>`ability_surgeons_thread` | — | Enemy · reach 3 · 10 mana · speed 4 | [Conjoined](Statuses#status_conjoined) | `magical` | 11 | Rift only | [The Patchwork](Bestiary-Undead#the-patchwork) |
| <a name="ability_transfusion" id="ability_transfusion"></a>**Transfusion**<br>Heals an ally, draining the same amount from your own health.<br>`ability_transfusion` | Healing 18 → 38 | Ally · reach 2 · speed 3 | — | `restorative` | 14 | 695g | — |

## Consumables

| Item | Use | Statuses | Stack | Tags | Rank | Source | Dropped by |
| --- | --- | --- | :--: | --- | :--: | --- | --- |
| <a name="consumable_borrowed_hands" id="consumable_borrowed_hands"></a>**Borrowed Hands**<br>Raises your Magic Damage to the highest in your party this battle.<br>`consumable_borrowed_hands` | Yourself · speed 2 | — | 3 | `elixir` | 8 | 140g | — |
| <a name="consumable_mandragora" id="consumable_mandragora"></a>**Mandragora**<br>Restores all health, and puts the drinker to sleep.<br>`consumable_mandragora` | Ally · reach 1 · speed 2 | [Sleep](Statuses#status_sleep) | 9 | `potion` `restorative` | 15 | Rift only | • [Alraune](Bestiary-Demon#alraune)<br>• [Alraune Anchoress](Bestiary-Demon#alraune-anchoress) |
| <a name="consumable_the_tithe" id="consumable_the_tithe"></a>**The Tithe**<br>Copies every blessing your allies carry onto yourself, at half its remaining life.<br>`consumable_the_tithe` | Yourself · speed 2 | — | 3 | `elixir` | 11 | 225g | — |
| <a name="consumable_troll_blood" id="consumable_troll_blood"></a>**Troll Blood**<br>For the rest of the fight, regrow a fifth of your health each turn, unless fire or acid hit you since.<br>`consumable_troll_blood` | Yourself · speed 2 | [Troll Blood](Statuses#status_troll_blood) | 9 | `draught` `restorative` | 9 | Rift only | [Troll](Bestiary-Humanoid#troll) |

