<!-- GENERATED from data/ by `. wiki-gen` (tools/wiki_gen.lua). Edit the blueprint, not this page. Class: artificer -->

# Artificer items

An **earned crossing**, opened by Alchemist 10 and Mage 10.

> Builds machines that fight for you. Sentries and turrets are placed on the board and take a turn of their own each round without orders.

**8 items** — [Utility](#utility) 4 · [Abilities](#abilities) 4

Rank is the 0–15 ladder a piece sits on: how deep in the rift it falls, or how far up the class it is sold. Stats read *forge 0 → fully forged*. **Dropped by** names the body you can go and take one off — follow it to that body's own entry for the rest of what it carries; blank means no body is known for it and it comes out of the rift's depth-banded draw instead. **Statuses** names every status the piece applies, ends, wards or plays off — follow one to [Statuses](Statuses) for what it does and everything else that touches it. See [Items](Items) for the whole catalogue and [Bestiary](Bestiary) for the bodies.

## Utility

| Item | Stats | Use | Traits | Statuses | Tags | Rank | Source | Dropped by |
| --- | --- | --- | --- | --- | --- | :--: | --- | --- |
| <a name="utility_hand_mirror" id="utility_hand_mirror"></a>**Hand-Mirror**<br>While you hold more blessings than any ally, single-target attacks on you rebound onto the attacker.<br>`utility_hand_mirror` | — | — | **Hand-Mirror** — While it holds more blessings than any ally, single-target attacks on it rebound onto the attacker. | — | `charm` | 11 | Rift only | [Medusa, the Gorgon](Bestiary-Humanoid#medusa-the-gorgon) |
| <a name="utility_salvage_rig" id="utility_salvage_rig"></a>**Salvage Rig**<br>On a construct's death: it bursts, damaging neighbours and refunding mana.<br>`utility_salvage_rig` | Magic Damage 1 | — | **Salvage Rig** — A construct of yours that is destroyed bursts, and the wreck is refunded to you as mana. | — | `charm` | 10 | Found | — |
| <a name="utility_standing_order" id="utility_standing_order"></a>**The Standing Order**<br>Grants Giant's Vigour and Empowered to every construct you field, and heals them. Stacks.<br>`utility_standing_order` | Magic Damage 1 | Yourself · 12 mana · speed 5 | — | [Empowered](Statuses#status_empowered)<br>[Giant's Vigour](Statuses#status_giants_vigour) | `signature` `artifice` | 10 | Signature relic | — |
| <a name="utility_time_is_past" id="utility_time_is_past"></a>**Time Is Past**<br>When you fall, every foe within 3 is Stunned.<br>`utility_time_is_past` | — | — | **Time Is Past** — When you fall, every foe within 3 is Stunned. | [Stun](Statuses#status_stun) | `charm` | 12 | Rift only | [Brazen Head](Bestiary-Construct#brazen-head) |

## Abilities

| Item | Use | Statuses | Tags | Rank | Source |
| --- | --- | --- | --- | :--: | --- |
| <a name="ability_emplace_sentry" id="ability_emplace_sentry"></a>**Emplace Sentry**<br>Summons a crossbow sentry that cannot move and fires four tiles. Reserves a fifth of your max mana.<br>`ability_emplace_sentry` | Tile · reach 2 · speed 6 | — | `summon` | 12 | 610g |
| <a name="ability_field_assembly" id="ability_field_assembly"></a>**Field Assembly**<br>Consumes a draught from your grid to summon a sentry, scaled by what it cost.<br>`ability_field_assembly` | Tile · reach 2 · 10 mana · speed 5 | — | `summon` | 10 | 210g |
| <a name="ability_overcharge" id="ability_overcharge"></a>**Overcharge**<br>Grants Haste to a friendly construct or ally.<br>`ability_overcharge` | Ally · reach 2 · 5 stamina · speed 3 | [Hasted](Statuses#status_hasted) | `utility` | 10 | 475g |
| <a name="ability_recall_construct" id="ability_recall_construct"></a>**Recall Construct**<br>Dismisses one of your constructs, refunds half its mana, and lets you rebuild it in range.<br>`ability_recall_construct` | Tile · reach 3 · 4 mana · speed 3 | — | `utility` | 10 | 300g |

