<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: spellbreaker -->

# Spellbreaker items

An **earned crossing**, opened by Knight 13 and Mage 13.

> Shuts casters down. A melee blow interrupts a spell being channelled, inflicts Silence, and negates the next cast made nearby.

**16 items** — [Weapons](#weapons) 1 · [Armor](#armor) 2 · [Utility](#utility) 8 · [Abilities](#abilities) 5

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Weapons

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="weapon_silencing_blade" id="weapon_silencing_blade"></a>**Silencing Blade**<br>Inflicts Silence. Increase damage by 1 per 10 mana the target holds.<br>`weapon_silencing_blade` | Damage 16 → 26 | Enemy · reach 1 · 8 stamina · speed 4 | **Parry** — When struck by a foe your weapon can reach, spend a swing's stamina to turn the blow and cut back. | [Silenced](Statuses#status_silenced) | `sword` `slash` `physical` `melee` | 14 | Found | [Elf Spellbreaker](Adventurers#spellbreaker) *(carried)* |

## Armor

| Item | Stats | Traits | Statuses | Tags | Rank | Source |
| --- | --- | --- | --- | --- | :--: | --- |
| <a name="armor_mirrorsilk" id="armor_mirrorsilk"></a>**Mirrorsilk**<br>Deflects one spell aimed at you, for mana.<br>`armor_mirrorsilk` | Magic Defense 3 → 13<br>Movement -1<br>Resist magical 3 | **Counter Magic** — A single-target spell aimed at you is unravelled entirely, for mana. | — | `cloth` `arcane` | 13 | Found |
| <a name="armor_skeptics_harness" id="armor_skeptics_harness"></a>**Skeptic's Harness**<br>Applies Magic Denied. Magical afflictions land for a fraction of their duration, or not at all.<br>`armor_skeptics_harness` | Defense 6 → 16<br>Magic Defense 2 → 12<br>Status Resist 8 → 18<br>Movement -2<br>Resist magical 4 | **Magic Denial** — Magic isn't real. You cannot use it. | [Magic Denied](Statuses#status_magic_denied) | `heavy` | 13 | Found |

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="utility_dampening_oath" id="utility_dampening_oath"></a>**Dampening Oath**<br>Enemy spells cast within three tiles of you cost double mana.<br>`utility_dampening_oath` | Magic Defense 3 | — | **Dampening Oath** — Enemy spells cast within three tiles of you cost double mana. | — | `charm` | 13 | Found | [Elf Spellbreaker](Adventurers#spellbreaker) *(carried)* |
| <a name="utility_echoing_shell" id="utility_echoing_shell"></a>**Echoing Shell**<br>When a foe within 3 casts an ability, you become Idle.<br>`utility_echoing_shell` | — | — | **Echoing Shell** — When a foe within 3 casts an ability, you become Idle. | [Idle](Statuses#status_idle) | `charm` | 13 | Rift only | [Echo](Bestiary-Elemental#echo) |
| <a name="utility_empty_vessel" id="utility_empty_vessel"></a>**Empty Vessel**<br>Increase damage against enemies whose mana is spent.<br>`utility_empty_vessel` | Magic Defense 1 | — | **Empty Vessel** — Increase damage by 8 against a foe whose mana is 0. | — | `charm` | 13 | Found | — |
| <a name="utility_pinhole_mouth" id="utility_pinhole_mouth"></a>**Pinhole Mouth**<br>Heals that land on foes within 2 of you heal you instead.<br>`utility_pinhole_mouth` | — | — | **Pinhole Mouth** — Heals that land on foes within 2 of you heal you instead. | — | `charm` | 14 | Rift only | — |
| <a name="utility_spell_eater" id="utility_spell_eater"></a>**Spell Eater**<br>Magical blows land lighter on you, and refund you mana for the difference.<br>`utility_spell_eater` | Magic Defense 3 | — | **Spell Eater** — Magical blows land lighter on you, and the difference is refunded as mana. | — | `charm` `magical` | 13 | Found | — |
| <a name="utility_bared_nerve" id="utility_bared_nerve"></a>**The Bared Nerve**<br>Raises magic defense by 5. Lowers defense by 4.<br>`utility_bared_nerve` | Defense -4<br>Magic Defense 5 | — | — | — | `charm` | 13 | Found | — |
| <a name="utility_dry_word" id="utility_dry_word"></a>**The Dry Word**<br>Drains the mana of every silenced foe within 3, and hands it to you.<br>`utility_dry_word` | Magic Defense 2 | Centred on you · square 3 · 10 stamina · speed 5 | — | [Silenced](Statuses#status_silenced) | `signature` `arcane` | 13 | Signature relic | — |
| <a name="utility_counter_magic" id="utility_counter_magic"></a>**Unraveller's Sigil**<br>Deflects one spell aimed at you, for mana. Then it goes on cooldown.<br>`utility_counter_magic` | Magic Defense 2 | — | **Counter Magic** — A single-target spell aimed at you is unravelled entirely, for mana. | — | `arcane` | 13 | Found | — |

## Abilities

| Item | Stats | Use | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="ability_mana_sunder" id="ability_mana_sunder"></a>**Mana Sunder**<br>Strikes a foe, burns its mana away, and inflicts Silenced.<br>`ability_mana_sunder` | Damage 14 → 24<br>Restore 10 → 30 | Enemy · reach 1 · 9 stamina · speed 4 | [Silenced](Statuses#status_silenced) | `impact` `physical` | 13 | 610g | — |
| <a name="ability_null_field" id="ability_null_field"></a>**Null Field**<br>Inflicts Silence.<br>`ability_null_field` | — | Enemy · reach 3 · 10 mana · speed 4 | [Silenced](Statuses#status_silenced) | `utility` | 13 | 475g | — |
| <a name="ability_splinter_of_the_mirror" id="ability_splinter_of_the_mirror"></a>**Splinter of the Mirror**<br>Inflicts Cold-Hearted for 2 turns: it cannot heal, buff or aid its allies.<br>`ability_splinter_of_the_mirror` | Damage 12 → 22 | Enemy · reach 1 · 9 stamina · speed 4 | [Cold-Hearted](Statuses#status_cold_hearted) | `ice` `pierce` `physical` | 13 | Rift only | [The Snow Queen](Bestiary-Elemental#the-snow-queen) |
| <a name="ability_gagging_storm" id="ability_gagging_storm"></a>**The Gagging Storm**<br>Lays a screaming squall: nothing in it can spend mana, and channels in it shatter.<br>`ability_gagging_storm` | — | Tile · reach 5 · square 1 · 15 mana · speed 4 | — | `lightning` `magical` | 13 | 300g | — |
| <a name="ability_gaunt_vigil" id="ability_gaunt_vigil"></a>**The Gaunt Vigil**<br>Plants an iron figure that bites anyone working a spell near it.<br>`ability_gaunt_vigil` | — | Tile · reach 3 · 18 mana · speed 5 | — | `dark` | 14 | 695g | — |

