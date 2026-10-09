<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: poisoner -->

# Poisoner items

An **earned subclass**, opened by Alchemist 5.

> Coats the blade before the swing. A weapon infusion adds its own damage and status to every hit, and is used up as it goes.

**12 items** — [Armor](#armor) 1 · [Utility](#utility) 5 · [Abilities](#abilities) 1 · [Consumables](#consumables) 5

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Armor

| Item | Stats | Traits | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | :--: | --- | --- |
| <a name="armor_serpent_locks" id="armor_serpent_locks"></a>**Serpent Locks**<br>When a slashing blow strikes you, an adder springs up beside you.<br>`armor_serpent_locks` | Defense 4 → 14<br>Movement -1 | **Gorgon's Blood** — When a slashing blow strikes it, an adder springs up beside it. | `leather` | 11 | Rift only | [Medusa, the Gorgon](Bestiary-Humanoid#medusa-the-gorgon) |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by | Notes |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- | --- |
| <a name="utility_hydras_blood" id="utility_hydras_blood"></a>**Hydra's Blood**<br>Your blows Poison. When a Poisoned foe falls, its Poison spreads to every foe beside it.<br>`utility_hydras_blood` | — | — | **Hydra's Blood** — Your blows Poison. When a Poisoned foe falls, its Poison spreads to every foe beside it. | [Poison](Statuses#status_poison) | `charm` `poison` | 15 | Rift only | — | — |
| <a name="utility_spiteful_ichor" id="utility_spiteful_ichor"></a>**Spiteful Ichor**<br>Melee attackers are Poisoned by the blood they draw.<br>`utility_spiteful_ichor` | Defense 2 | — | **Spiteful Ichor** — Melee attackers are Poisoned by the blood they draw. | [Poison](Statuses#status_poison) | `charm` `poison` | 8 | Found | [Goblin Poisoner](Adventurers#poisoner) *(carried)* | — |
| <a name="utility_miasma_flask" id="utility_miasma_flask"></a>**The Miasma Flask**<br>Carries Choking Fumes with you, its wearer included.<br>`utility_miasma_flask` | Incense 4 → 14<br>Defense -1<br>Magic Damage 3 | — | — | — | `poison` | 7 | Found | — | — |
| <a name="utility_mother_vat" id="utility_mother_vat"></a>**The Mother Vat**<br>Every poisoned body on the field pays its whole remaining debt at once.<br>`utility_mother_vat` | Magic Damage 2 | Yourself · 10 stamina · speed 6 | — | [Poison](Statuses#status_poison) | `signature` `poison` | 5 | Signature relic | — | — |
| <a name="utility_open_wound" id="utility_open_wound"></a>**The Open Wound**<br>Statuses on you never expire, including Burn, Poison and curses.<br>`utility_open_wound` | — | — | — | — | `charm` | 14 | Found | — | rewrites a rule: statusesPersist |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| <a name="ability_wyrms_venom" id="ability_wyrms_venom"></a>**Wyrm's Venom**<br>Breathes a cone of venom: every foe caught is poisoned, and the ground chokes for 3 turns.<br>`ability_wyrms_venom` | Damage 16 → 26 | Tile · reach 1 · cone 3 · 8 mana · speed 5 | [Poison](Statuses#status_poison) | `poison` `magical` | 15 | Rift only |

## Consumables

| Item | Stats | Statuses | Stack | Tags | Rank | Source | Dropped by |
| --- | --- | --- | :--: | --- | :--: | --- | --- |
| <a name="consumable_crawler_mucus" id="consumable_crawler_mucus"></a>**Crawler Mucus**<br>Adjacent weapons and abilities inflict Root on a hit. Spent as they are used.<br>`consumable_crawler_mucus` | — | [Root](Statuses#status_root) | 9 | `poison` `coating` | 6 | 140g | — |
| <a name="consumable_envenom" id="consumable_envenom"></a>**Envenom**<br>Adjacent weapons and abilities inflict Poison on a hit. Spent as they are used.<br>`consumable_envenom` | Aura Effect 3 → 13 | [Poison](Statuses#status_poison) | 9 | `poison` `coating` | 11 | 225g | — |
| <a name="consumable_ghoul_nail_paste" id="consumable_ghoul_nail_paste"></a>**Ghoul-Nail Paste**<br>Coats adjacent weapons: their hits inflict a small Stun.<br>`consumable_ghoul_nail_paste` | Aura Effect 3 | [Stun](Statuses#status_stun) | 3 | `coating` | 5 | Rift only | [Ghoul](Bestiary-Undead#ghoul) |
| <a name="consumable_spiders_supper" id="consumable_spiders_supper"></a>**Spider's Supper**<br>Adjacent weapons inflict Digesting on a hit, healing you as it works. Spent as they are used.<br>`consumable_spiders_supper` | Aura Effect 2 → 12 | [Digesting](Statuses#status_digesting) | 4 | `poison` `coating` | 5 | 180g | — |
| <a name="consumable_thinblood_rime" id="consumable_thinblood_rime"></a>**Thinblood Rime**<br>Coats adjacent weapons: their hits slow the target and stop it being healed.<br>`consumable_thinblood_rime` | — | [Unclosing Wound](Statuses#status_unclosing_wound) | 4 | `coating` `ice` | 14 | 280g | — |

